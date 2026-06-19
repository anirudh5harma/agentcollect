# Broken-UX Detector for PostHog Sessions — Design Plan

## Context

We collect PostHog data (session replays / event streams), initially as a JSON list of events. We want a system that flags sessions where a user **clearly tries to complete an action but the product fails to respond correctly or as expected** — the silent dead-ends, not the honest errors. Priority flows: **debtor payment**, **dispute**, and **client dashboard workflows** (case management, report management).

The hard part is separating *broken UX* (clicks go nowhere, no error, no success, user gives up) from *valid failure* (card declined with a clear visible message — working as designed) and from *normal friction*. This plan defines the flows, signals, scoring, severity, and false-positive controls to do that, plus an implementation approach.

**Working assumptions** (no repo yet — greenfield):
- Input = PostHog event JSON array. Leverage native autocapture events: `$autocapture`, `$pageview`, `$pageleave`, `$rageclick`, `$dead_click`, `$exception`, plus custom product events (e.g. `payment_submitted`, `payment_confirmed`, `dispute_filed`).
- Stack = **Python 3.11** package + CLI. Deterministic heuristic pipeline first; optional LLM judge for the ambiguous mid-band.
- Output = per-session JSON verdict report + run-level summary.
- Replay snapshots (rrweb) optional/secondary; a few signals (cursor thrash) are replay-only and degrade gracefully when absent.

---

## 1. Problem & Core Objective

**Problem.** Broken UX on money and dispute flows is high-cost and invisible: the user clicks "Pay", nothing happens, no error renders, they retry, then leave. No exception is logged, support never hears, revenue silently drops. Conventional error monitoring misses it because nothing "errored" server-side.

**Core objective.** Given a list of PostHog sessions, automatically identify sessions exhibiting **intent → no correct/expected response**, rank them by severity (weighted toward payment/dispute blockers), and emit actionable evidence (what the user tried, what was missing, link to replay) — while suppressing valid failures and noise.

**Non-goals.** Not a general analytics tool, not funnel conversion reporting, not a replay viewer. Detection + triage only.

---

## 2. User Flows & Expected Behavior

Each flow defined by: **intent** (what user wants) · **expected success** (correct response) · **valid failure** (working-as-designed rejection, visible) · **broken UX** (the thing we hunt). Flow criticality drives the scoring ceiling (col 1).

| Flow (criticality) | Intent | Expected success | Valid failure (NOT a bug) | Broken UX (TARGET) |
|---|---|---|---|---|
| **Debtor payment** (1.0) | Pay an amount | Checkout opens → payment submits → confirmation/receipt page | Payment declined with clear visible error (card declined, insufficient funds) | Repeated "Pay" CTA clicks, no state change, **no error and no confirmation**, infinite spinner, then abandon |
| **Dispute / raise dispute** (1.0) | File a dispute on a debt | Form opens → submit → confirmation + ticket id | Validation error shown ("reason required"), user corrects | Submit clicked repeatedly, form silently resets / no response, attachment upload stuck, no confirmation ever |
| **Payment plan / arrangement** (0.9) | Set up installment plan | Select terms → confirm → "plan active" confirmation | "Not eligible" message shown | Terms selector unresponsive, Confirm does nothing, no plan + no message |
| **Login / auth** (0.85, gateway) | Log in to dashboard | Credentials → redirect to dashboard | Wrong-password error shown | Valid creds but repeated submit, infinite spinner, redirect loop back to login |
| **Case management** (0.75) | Open / update / assign a case | List loads → row click → detail opens → save → "updated" | Permission-denied message shown | Row clicks dead, detail never loads, Save spins forever, filters return blank with no empty-state |
| **Report management** (0.75) | Generate & export a report | Configure → Generate → download starts / report renders | "No data for selected range" message | Generate clicked repeatedly, no download, Export button dead, page stuck loading, CSV never arrives |
| **Search / filter** (0.5, cross-cut) | Find a debtor / case | Query → results render | "No results" empty state shown | Search submit no response, results never update, pagination dead |
| **Form save / data entry** (0.6, cross-cut) | Save edited record | Edit → Save → success toast | Inline validation error visible | Save dead, silent failure, data lost on navigate-away, no toast either way |

**Pattern across all flows:** the broken-UX column is always *action fired + (neither success nor visible error) + user struggle (retry/abandon)*. That triad is the spine of detection.

---

## 3. Detection Pipeline Architecture

```
 JSON events ─▶ [1 Ingest/Normalize] ─▶ [2 Sessionize] ─▶ [3 Flow Segmentation]
                                                                   │
                                                                   ▼
   [7 Output] ◀─ [6 FP Filters] ◀─ [5 Score+Severity] ◀─ [4 Signal Extraction]
        │                                   ▲
        ▼                          (optional) [4b LLM Judge for 40–70 band]
   report.json + summary
```

1. **Ingest / normalize** — load JSON, validate against a PostHog event schema (pydantic), coerce timestamps, drop malformed, extract a flat `Event{ts, name, type, url, el_text, el_selector, props}`.
2. **Sessionize** — group by `$session_id` (fallback `distinct_id` + 30-min inactivity gap), sort by `ts`, build an ordered timeline per session.
3. **Flow segmentation** — match timeline windows against data-driven flow definitions (`flows.yaml`): each flow has trigger events, CTA matchers (text/selector/url regex), success events, and valid-failure error patterns. A session can contain multiple flow attempts; each attempt scored independently.
4. **Signal extraction** — run each signal detector over a flow attempt; emit `SignalHit{type, weight, confidence, evidence_event_ids, detail}`. Detectors are independent, pure functions.
   - **4b (optional) LLM judge** — for attempts that score in the ambiguous mid-band (40–70), send a compacted timeline to Claude to confirm broken vs valid; adjusts confidence, never invents signals.
5. **Score + severity** — aggregate weighted signals, apply flow ceiling, map to severity band.
6. **FP filters** — apply suppression/downgrade gates (visible error, eventual success, bot, idle-due-to-tab-blur, too-short session).
7. **Output** — per-attempt JSON verdict + run-level summary grouped by flow/severity.

**Design choices.** Detectors and flows are config-driven so new flows/products are added without code. Each stage is independently testable with fixture sessions. Deterministic core is fast and explainable; LLM is opt-in and bounded to the ambiguous band to control cost.

---

## 4. Signals

Each signal = an observable indicator of intent-without-response. Weights are starting points (tuned against a labeled set). "Silent failure" is the keystone; most others are corroborating struggle/abandonment signals.

| # | Signal | Definition / how computed | Source | Weight |
|---|---|---|---|---|
| S1 | **Silent failure** | Action/CTA event fired, then **neither** a success event **nor** a visible error within window (e.g. 10s) | derived | **40** |
| S2 | **Missing success event** | Expected confirmation/success event for the flow never fires after the action | derived | 25 |
| S3 | **Repeated primary-CTA clicks** | ≥3 clicks on same CTA (pay/submit/save/generate) with no intervening state transition; scales with count | `$autocapture` | 20 |
| S4 | **Dead click on CTA** | Click with no subsequent DOM mutation / navigation / network response | `$dead_click` | 20 |
| S5 | **Rage click on CTA** | ≥3 rapid clicks (<1s apart) same element/region | `$rageclick` | 15 |
| S6 | **Stuck spinner / long wait** | Loading state begins, no resolving event for > threshold (e.g. 8s) | derived/custom | 20 |
| S7 | **Abandonment after action** | Session ends / `$pageleave` within short window after CTA with no success | `$pageleave` | 20 |
| S8 | **Form resubmission loop** | Same form submit ≥2 with no navigation/confirmation between | custom/derived | 15 |
| S9 | **JS exception near action** | `$exception` temporally adjacent (±3s) to the action | `$exception` | 10 |
| S10 | **Failed request, no visible error** | 4xx/5xx (if captured in props) at action time but no error element rendered | custom props | 18 |
| S11 | **Page reload during flow** | Same-URL `$pageview` repeats mid-flow (user refreshing to "unstick") | `$pageview` | 8 |
| S12 | **Backtracking / U-turn** | Repeated back-navigation to prior step of same flow | `$pageview` | 8 |
| S13 | **Idle-then-leave after CTA** | Long idle (>20s, no events) right after CTA, then exit (waiting for nothing) | derived | 12 |
| S14 | **Field re-entry loop** | Same input field refocused/retyped repeatedly within attempt | `$autocapture` | 8 |
| S15 | **Cursor thrash** (replay-only) | Erratic mouse jitter near CTA before abandonment | rrweb | 6 |
| E1 | **Cross-session retry** (escalator) | Same user retries same flow in a later session within 24h | cross-session | +15 |

Signals split into **primary** (S1, S2, S3, S4, S6 — can stand for broken on their own) and **corroborating** (rest — add weight, raise confidence). A high score requires at least one primary signal; corroborating-only attempts are capped at Medium.

---

## 5. Scoring Model & Severity System

**Aggregate.** Per flow attempt:

```
raw      = Σ (signal.weight × signal.confidence)        # confidence ∈ [0,1]
raw      = min(100, raw)                                  # cap before flow weighting
score    = round(raw × flow_weight)                       # 0–100
```

`flow_weight` (criticality, from §2): payment 1.0, dispute 1.0, payment-plan 0.9, login 0.85, case-mgmt 0.75, report-mgmt 0.75, form-save 0.6, search 0.5. → Payment/dispute can reach **100**; report/case management top out ~75; search ~50. This bakes in "100 for strong blockers" and prevents a noisy search session from outranking a real payment block.

**Guards.**
- Requires ≥1 **primary** signal for score > 49; corroborating-only attempts capped at 49 (Medium).
- **Eventual success** present → hard cap at 49 (user recovered = friction, not block).
- Cross-session retry (E1) adds +15 *after* flow weighting (escalator), capped at 100.

**Severity bands.**

| Score | Severity | Meaning |
|---|---|---|
| 0–24 | **Low** | Noise / minor friction; likely fine |
| 25–49 | **Medium** | Real friction, user recovered or low-criticality flow |
| 50–74 | **High** | Likely blocked, user struggled; needs review |
| 75–100 | **Critical** | Hard block on money/dispute flow, user abandoned; page immediately |

Severity is score-driven, but **Critical is reserved for high-criticality flows** (≥0.85) by construction of the ceiling — a search session physically cannot reach Critical.

**Worked example** (payment, the canonical broken case): S1 silent-failure 40 + S3 repeated-CTA (6 clicks) 20 + S7 abandonment 20 = raw 80 → ×1.0 → **score 80 → Critical**.

---

## 6. False-Positive Controls

The detector must *not* flag working-as-designed rejections or noise.

1. **Visible-error gate (keystone).** If a valid-failure error element/toast is rendered at action time — detected via autocapture of `role=alert`, class/text matching error patterns, or a known error event — the attempt is **not broken UX**. This is what separates "card declined (visible)" from "silent dead-end". Card decline / insufficient funds / ineligible with a visible message ⇒ valid failure, excluded.
2. **Decline/business-rule allowlist.** Regex allowlist of legitimate rejection copy ("declined", "insufficient funds", "not eligible", "invalid card", "expired") in `flows.yaml`. Match + visible ⇒ valid failure.
3. **Eventual-success downgrade.** If the flow's success event eventually fires (even after retries), cap at Medium — slow ≠ broken.
4. **Genuine-intent threshold.** Count repeated clicks only with evidence of real intent (focused CTA, prior form fill). A single stray double-click (<2, or <300ms misfire) is ignored — not rage.
5. **Tab-blur / idle exclusion.** Long idle coinciding with visibility-change / `$pageleave`-return (user switched tabs) is not "waiting on broken product" — exclude from S13.
6. **Bot / synthetic / internal filter.** Drop sessions with bot user-agent, headless, or internal/test `distinct_id` allowlist.
7. **Minimum-attempt floor.** Ignore ultra-short / single-event sessions — no genuine attempt to break.
8. **Non-interactive element suppression.** Dead clicks on by-design non-interactive elements (labels, text) are expected; suppress (PostHog `$dead_click` already filters some).
9. **Primary-signal requirement.** No high/critical without a primary signal — blocks corroborating-noise pile-ups.

These run as a post-scoring filter stage; each fired control is recorded in the output (`fp_checks`) for auditability.

---

## 7. Output Format

Per flow attempt (one JSON object), plus a run-level summary.

```json
{
  "session_id": "0190ab...",
  "distinct_id": "user_8821",
  "flow": "debtor_payment",
  "verdict": "broken_ux",
  "score": 80,
  "severity": "critical",
  "intent": "User attempted to pay an outstanding balance",
  "window": { "start": "2026-06-19T10:01:12Z", "end": "2026-06-19T10:03:34Z", "duration_s": 142 },
  "signals": [
    { "type": "silent_failure", "weight": 40, "confidence": 1.0, "detail": "pay_clicked, no error + no confirmation within 10s", "evidence_event_ids": ["e_44","e_52"] },
    { "type": "repeated_cta_click", "weight": 20, "confidence": 1.0, "detail": "#pay-now clicked 6× over 38s", "evidence_event_ids": ["e_44","e_45","e_46","e_47","e_48","e_49"] },
    { "type": "abandonment", "weight": 20, "confidence": 1.0, "detail": "$pageleave 30s after last click, no success", "evidence_event_ids": ["e_61"] }
  ],
  "fp_checks": { "visible_error": false, "eventual_success": false, "bot": false, "tab_blur_idle": false },
  "replay_url": "https://app.posthog.com/replay/0190ab...",
  "summary": "User clicked Pay Now 6× over 38s; no error or confirmation rendered; abandoned the session."
}
```

Run-level summary:

```json
{
  "generated_at": "2026-06-20T00:00:00Z",
  "sessions_scanned": 4210,
  "attempts_flagged": 137,
  "by_severity": { "critical": 11, "high": 34, "medium": 71, "low": 21 },
  "by_flow": { "debtor_payment": 23, "dispute": 12, "case_management": 41, "report_management": 38 },
  "top_offenders": [ { "session_id": "0190ab...", "flow": "debtor_payment", "score": 80 } ]
}
```

`verdict ∈ {broken_ux, valid_failure, friction, clean}`. Critical/High → sorted top of report for triage.

---

## 8. Implementation Approach

**Package layout** (Python 3.11):

```
broken_ux/
  ingest.py          # load + validate JSON, normalize to Event model (pydantic)
  sessionize.py      # group by $session_id, order timelines
  flows.py           # load flows.yaml, segment timelines into flow attempts
  signals/
    __init__.py      # registry
    silent_failure.py, repeated_cta.py, dead_rage.py,
    missing_success.py, abandonment.py, stuck_spinner.py, ...   # one detector each
  scoring.py         # aggregate weights, flow ceiling, severity bands
  fp_filters.py      # false-positive gates (§6)
  llm_judge.py       # optional: ambiguous-band confirmation via Anthropic SDK
  report.py          # emit per-attempt JSON + run summary
  cli.py             # `broken-ux detect --input events.json --out report.json`
config/
  flows.yaml         # flow defs: triggers, CTA matchers, success events, error patterns, weights
tests/
  fixtures/          # one session JSON per scenario
  test_*.py
```

**Key data-driven config** (`flows.yaml`) per flow: `triggers`, `cta_matchers` (text/selector/url regex), `success_events`, `valid_failure_patterns` (decline allowlist), `flow_weight`, optional per-signal weight overrides.

**Reuse-first.** Lean on PostHog's native `$rageclick`, `$dead_click`, `$exception` events rather than re-deriving them from raw clicks; only compute derived signals (silent failure, missing success, abandonment) ourselves.

**Build phases.**
1. **Schema + sessionize + flow segmentation** — ingest, Event model, timeline grouping, `flows.yaml` matching. Verify on a sample dataset.
2. **Core deterministic signals** — S1 silent-failure, S2 missing-success, S3 repeated-CTA, S4 dead / S5 rage, S7 abandonment. The highest-signal set.
3. **Scoring + severity + FP filters** — scoring.py, severity bands, §6 gates.
4. **Output + CLI + tests** — report.py, cli.py, fixture sessions (clean success, valid decline, silent-failure broken, rage-abandon), assert verdict/severity.
5. **(Optional) LLM judge + tuning harness** — Claude confirmation for the 40–70 band; labeled-set harness reporting precision/recall to tune weights/thresholds.

**Tech.** pydantic (schema), typer/click (CLI), pyyaml (flows), pytest (tests), Anthropic SDK (`claude-opus-4-8` for quality or `claude-sonnet-4-6` for cost) — judge only.

**Verification.**
- Unit: each signal detector against fixtures (positive + negative case each).
- Integration: run CLI over a mixed fixture dataset; assert the broken payment session → Critical, the visible-decline session → `valid_failure` (excluded), the clean session → `clean`.
- Tuning: run over a hand-labeled batch of real exported sessions; report precision/recall; adjust weights and the silent-failure window.
- Manual: spot-check 5 flagged Critical/High against their PostHog replay URLs to confirm the verdict matches what the replay shows.

---

## Open questions (defaults chosen; flag to change)

- **Input shape**: assumed PostHog autocapture event JSON (not raw rrweb). If primary input is rrweb replay snapshots, signals S4/S5/S6 need DOM-mutation derivation instead of native events.
- **Stack**: assumed Python. Switch to TypeScript/Node if it must live in an existing JS service.
- **LLM judge**: assumed optional/opt-in. Drop entirely for a pure-deterministic build, or always-on if budget allows.
