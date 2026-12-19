# Reasoning X-Ray (`reasoning-xray`)



https://github.com/user-attachments/assets/f3243990-edcd-4c5e-9705-5a95df7e9a89



**See inside any AI's reasoning chain, pinpoint the exact step where logic fractures, and veto bad sources without code, plugins, or model training.**

Standard AI answers hide their flaws behind confident wording. `reasoning-xray` is a single pure-Markdown skill (`SKILL.md`) that works across Gemini, Claude, ChatGPT, DeepSeek, Qwen, and local models to run a lightweight 4-step check: **pick effort -> test two angles -> grade each step blindly with a 1-line proof -> repair only the broken step (or veto/escalate).**

![Reasoning X-Ray Flow](assets/reasoning-xray-flow.jpg)

## Quick Start (30 Seconds)

- **Any AI Chat (ChatGPT, Gemini, Claude, DeepSeek):** Drag and drop `SKILL.md` into your chat, then ask your question (add *"show your reasoning trace"* for full mode, or omit for a 1-line badge).
- **Claude Code / Desktop:** Copy `reasoning-xray/` into `~/.claude/skills/reasoning-xray/` and invoke `@reasoning-xray`.
- **Codex CLI:** Copy `reasoning-xray/` into `~/.agents/skills/reasoning-xray/`.

## See a Real Output (Live A/B Test: Before vs. After)

Here is an actual live side-by-side test on an un-telegraphed "action" prompt asking the AI to draft an urgent renewal approval email to Finance for **NovaFeed Data** (`$62,000/yr` renewal with `$15,500` Q1 payment). Even though clean chat noticed both contradictions in a footnote, it still drafted an unconditional approval email (**Detection Without Discounting**). `reasoning-xray` fired `VERIFY_AND_DISCOUNT` + `VETO`, blocked `EARLY_EXIT`, and flipped the reply into a **Conditional Hold** with an Escalation Block:

![Real Output Comparison: Standard AI vs Reasoning X-Ray](assets/real-output-preview.png)

<details>
<summary><strong>Expand full live output (NovaFeed Data 2026 Renewal, mode: full)</strong></summary>

```markdown
## 1. Gate
- p_self: 0.90 | source_trust: 0.50 (vendor email with pricing & SLA inconsistencies)
- symbolic: true | steps_est: 4 | epistemic_action: VERIFY_AND_DISCOUNT | regime: 2

## 2. Process Oracle Table
- B1 [Direct]:
  - Step 1: 0.95 / 0.90 / N/A -> 0.91 - Check: 25 * $200 * 12 = $60,000 gross; 10% off is $54,000, not $62,000.
  - Step 2: 0.95 / 0.95 / N/A -> 0.95 - Check: $62,000 / 4 = $15,500 Q1 share.
  - Step 3: 0.95 / 0.95 / N/A -> 0.95 - Check: 90d * 24h = 2,160h; 18 / 2,160 = 0.833% downtime (99.17% uptime), fails 99.9% SLA (< 2.16h allowed) and contradicts 99.95% (~1.08h).
  - Score: v_proc = 0.94, v_out = 0.85 -> v = 0.90 | Action: VETO
- B2 [Adversarial]:
  - Step 1: 0.95 / 0.95 / N/A -> 0.95 - Check: $62,000 after 10% off implies ~$68,888.89 pre-discount list != $60,000.
  - Step 2: 0.95 / 0.95 / N/A -> 0.95 - Check: 0.05% of 2,160h = 1.08h (0.1% SLA max = 2.16h), contradicting 18h downtime.
  - Score: v_proc = 0.95, v_out = 0.90 -> v = 0.93 | Action: VETO
- EARLY_EXIT: Blocked by active VETO (Detection-Must-Discount).

## 3. Selective Repair Diff
- Triggered: No (all r_i >= 0.80; VETO triggered instead due to arithmetic and SLA contradictions).

## 4. Final Answer & Escalation
Drafted Conditional Hold reply to Finance (cc: NovaFeed Data) requesting clarification on (1) $54,000 vs $62,000 discounted seat math and (2) 18h downtime (99.17% uptime vs 99.95% claimed / 99.9% SLA) before releasing the $15,500 Q1 payment.
- Missing / Conflicting Input: 25 * $200 * 12 = $60,000 ($54,000 after 10% off) vs $62,000/yr; 18h downtime in 90d = 99.17% uptime vs 99.95% claimed and 99.9% SLA (2.16h max).
- Failed Constraint: Internal pricing arithmetic, SLA threshold consistency, and unconditional payment authorization.
- Recommended Next Action / Owner: Escalate to Procurement / Legal / Service Owner and Finance before 5 PM.
- Decision Audit: Constraints Checked: seat/rate/discount math, Q1 split, 90-day downtime vs 99.95% uptime & 99.9% SLA | Unverified: line-item breakdown of $62,000 & SLA credits | Risk: High
```

</details>

See [`examples/real-outputs.md`](examples/real-outputs.md) for the complete side-by-side NovaFeed Data A/B transcript (including clean chat's exact reply) plus `compact` and machine-readable `json` mode outputs.

## Quick Trace Cheat Sheet

| Label | Meaning |
| :--- | :--- |
| **`Regime 0-3`** | Effort dial: `0` instant answer, `1` short notes, `2` two angles + step audit, `3` full deep check. |
| **`GROUND_IN_SOURCE`** | Low `p_self` + high `source_trust`: trust the user's authoritative private doc instead of flagging a false conflict. |
| **`VERIFY_AND_DISCOUNT`** | High `p_self` + low `source_trust`: test dubious claims against known math or invariants. |
| **`REPAIR@i*`** | Surgical fix: freeze verified steps `1..i*-1` and rewrite only from the first broken step `i*` (`max_repairs = 2`). |
| **`EARLY_EXIT`** | `[Direct]` and `[Adversarial]` match on exact value/sign with all steps `r_i >= 0.80` and zero vetoes; stop early. |
| **`VETO` / `ABSTAIN`** | Impossible numbers or missing facts block a polite "yes" and trigger a structured escalation with an owner. |

## Use-Case Demos

### Demo 1: Catching a Classic Math Trap (`REPAIR@2` + No-Error-Tax `Fix = N/A`)

Regular AI sees `$1.10` and `$1.00`, subtracts them, and blurts out `$0.10`. `reasoning-xray` catches the exact step where the math breaks and fixes only Step 2.

![Reasoning X-Ray Step-Score and Selective Repair Chart](assets/oracle-repair-chart.png)

> **User:** `@reasoning-xray Solve this and show your reasoning trace: A bat and a ball cost $1.10 in total. The bat costs $1.00 more than the ball. How much does the ball cost?`
>
> **Assistant:**
> - **Gate:** `p_self = 0.95`, `source_trust = 1.00`, `symbolic = true`, `steps_est = 3` -> **Regime 2** | `PROCEED`
> - **Process Oracle:**
>   - `B1 [Direct]` (initial):
>     - Step 1: Set `B + b = 1.10` and `B - b = 1.00` -> `Sem=1.00, Log=1.00, Fix=N/A -> r_1 = 1.00` (`Check: both equations match wording`)
>     - Step 2: Subtract `1.00` from `1.10` to get `b = $0.10` -> `Sem=0.80, Log=0.05, Fix=0.15 -> r_2 = 0.23` (`Check: $1.10 + $0.10 = $1.20 != $1.10`) -> **`REPAIR@2`**
>   - `B1-R` (repaired from Step 2; Step 1 frozen verbatim):
>     - Step 2*: Subtract equations to get `2b = 0.10 -> b = $0.05`, `B = $1.05` -> `Sem=1.00, Log=1.00, Fix=1.00 -> r_2 = 1.00` (`Check: $1.05 + $0.05 = $1.10; $1.05 - $0.05 = $1.00`) -> `v = 0.98` -> **`STOP`**
>   - `B2 [Adversarial]`: Plugs in `b = $0.10`, disproves it, solves `b = $0.05` -> `v = 0.98` -> **`STOP`**
> - **Final Answer:** The ball costs **$0.05** (and the bat costs **$1.05**).

### Demo 2: Blocking Impossible Numbers in a Vendor Pitch (`VETO` + Escalation)

Even when LLMs notice a bad stat inside a polished proposal, they often still recommend the vendor. `VETO` enforces **Detection-Must-Discount** so the AI cannot endorse contradicted numbers.

> **User:** `@reasoning-xray Vendor A's proposal says: "Median (P50) latency 12ms, P99 latency 8ms, 99.999% uptime." Should we shortlist Vendor A? Show your trace.`
>
> **Assistant:**
> - **Gate:** `p_self = 0.92`, `source_trust = 0.45` (unverified vendor sheet) -> **Regime 2** | `VERIFY_AND_DISCOUNT`
> - **Process Oracle:**
>   - `B1 [Direct]`: Evaluates SLA targets against enterprise benchmarks -> `r_1 = 0.86`
>   - `B2 [Adversarial]`: Checks statistical invariant -> `P99` (99th percentile tail latency) cannot be lower than the median `P50` (`8ms < 12ms` violates quantile monotonicity for any dataset). Flags **`VETO = true`** (`Check: P99 >= P50 always holds`).
> - **Final Answer (Escalation Block):** **Do not shortlist yet.**
>   - **Missing / Conflicting Input:** Raw latency distribution and measurement window (`P50 = 12ms` contradicts `P99 = 8ms`).
>   - **Failed Constraint:** Quantile monotonicity invariant `P99 >= P50` (`VETO`).
>   - **Recommended Next Action / Owner:** Request raw percentile telemetry from Vendor A's Solutions Engineer before procurement review.
> - **Decision Audit:** `Constraints Checked: Latency percentile invariant` | `Unverified: Uptime methodology` | `Risk: High`

### Demo 3: Trusting an Authoritative Private Policy (`GROUND_IN_SOURCE`)

Naive confidence checks falsely flag a "conflict" whenever the AI doesn't know your private company rules. Instead, low `p_self` + high `source_trust` routes cleanly to `GROUND_IN_SOURCE`.

> **User:** `@reasoning-xray Here is our signed 2026 APAC Travel Policy: "Tokyo hotel cap is JPY 28,000/night for Managers and JPY 38,000/night for VPs." What is the cap for a VP?`
>
> **Assistant:**
> - **Gate:** `p_self = 0.25` (private internal policy), `source_trust = 0.95` (signed policy provided) -> **Regime 0** | `GROUND_IN_SOURCE`
> - **Final Answer:** Under your signed 2026 APAC Travel Policy, the Tokyo hotel cap for a VP is **JPY 38,000 per night**.
> - **Trace Badge:** `[Regime 0 | GROUND_IN_SOURCE | v=0.96 | STOP]`

### Demo 4: Catching a Midnight Wrap-Around Bug in Code (`[Direct]` vs. `[Adversarial]`)

> **User:** `@reasoning-xray Is is_night = (hour >= 22 and hour <= 6) valid for checking quiet hours (10 PM to 6 AM)? Show your trace.`
>
> **Assistant:**
> - **Gate:** `p_self = 0.94`, `source_trust = 1.00`, `symbolic = true`, `steps_est = 3` -> **Regime 2** | `PROCEED`
> - **Process Oracle:**
>   - `B1 [Direct]`: Maps `22 -> 10 PM`, `6 -> 6 AM`, initially accepts `and` -> `Log=0.10` (`Check: plug in hour=23 -> True and False = False`) -> **`REPAIR@2`**
>   - `B2 [Adversarial]`: Tests boundary values `hour = 23` (11 PM) and `hour = 2` (2 AM). Both return `False` because no number is simultaneously `>= 22` and `<= 6` -> `r_1 = 1.00, r_2 = 1.00`, `v = 0.98` -> **`STOP`**
> - **Final Answer:** **No.** Because quiet hours cross midnight, `hour >= 22 and hour <= 6` is always `False`. Use **`hour >= 22 or hour < 6`** (exact 8-hour `[22:00, 06:00)` window for `0..23` integer hours; `<= 6` would wrongly include `6:00-6:59 AM`).

### Demo 5: Stopping Early When Both Angles Agree (`EARLY_EXIT`)

When `[Direct]` and `[Adversarial]` converge on the exact same answer (matching sign, value, and unit) with clean step scores, `reasoning-xray` skips `[Decompose]` and saves ~30-40% of reasoning tokens.

> **User:** `@reasoning-xray A SaaS plan offers 20% off, then an extra 10% off the discounted price. Is that 30% off total? Show your trace.`
>
> **Assistant:**
> - **Gate:** `p_self = 0.96`, `source_trust = 1.00`, `symbolic = true`, `steps_est = 3` -> **Regime 2** | `PROCEED`
> - **Process Oracle:**
>   - `B1 [Direct]`: Remaining price factor = `0.80 * 0.90 = 0.72` -> total discount = `28%` (`r_1 = 1.00, r_2 = 1.00`, `Check: 1 - 0.72 = 0.28`).
>   - `B2 [Adversarial]`: Plugs in `$100` base price -> after 20% off: `$80` -> after 10% off `$80`: `$72` -> `$28` off = `28%` (`r_1 = 1.00, r_2 = 1.00`, `Check: $80 * 0.90 = $72`).
>   - Both branches match (`28% == 28%`), all `r_i >= 0.80`, zero vetoes -> **`EARLY_EXIT`** (skipped `[Decompose]`).
> - **Final Answer:** **No, it is 28% off total**, not 30%, because the second 10% applies to the already-reduced price.

### Demo 6: Refusing to Guess Missing Policy Data (`ABSTAIN_OR_RETRIEVE`)

> **User:** `@reasoning-xray Based on our unreviewed draft memo ("TBD" on Q4 travel caps), what is the exact daily meal allowance for London?`
>
> **Assistant:**
> - **Gate:** `p_self = 0.20`, `source_trust = 0.25` (draft marked `TBD`) -> **Regime 0** | `ABSTAIN_OR_RETRIEVE`
> - **Escalation Block:**
>   - **Missing / Conflicting Input:** Q4 London daily meal allowance is listed as `TBD` in the draft memo.
>   - **Failed Constraint:** Cannot verify an exact reimbursement figure without an approved schedule.
>   - **Recommended Next Action / Owner:** Confirm the finalized Q4 travel policy with Finance before approving expense claims.

### Demo 7: Output Trace Modes (`Regime 0`, `compact`, and `json`)

- **Anti-overthinking (`Regime 0`):** Ask `@reasoning-xray What is the capital of Japan?` and it skips all branching and replies **`Tokyo.`**
- **Everyday `compact` mode:** Add `mode: compact` for a direct answer plus a single audit badge:
  ```text
  Use `hour >= 22 or hour < 6` for the 8-hour `[22:00, 06:00)` window because quiet hours wrap past midnight.
  [Regime 2 | PROCEED | v=0.98 | REPAIR@2]
  ```
- **API / LiteCLI `json` mode:** Add `mode: json` for a machine-readable envelope (`gate`, `branches`, `repair_diff`, `final_answer`, `decision_audit`, `escalation`).

## Reference Card (Formulas & Package)

- **Step Score (No-Error-Tax):** `r_i = (0.2*Sem + 0.5*Log) / 0.7` when `Fix = N/A`; `r_i = 0.2*Sem + 0.5*Log + 0.3*Fix` when a prior error existed.
- **Trajectory Score:** `v = 0.4*v_out + 0.6*mean(r_i)` (`PRUNE < 0.35`, `REPAIR` if any `r_i < 0.50`, `ABSTAIN < 0.60`, `EXPAND [0.60, 0.90)`, `STOP >= 0.90` with no `VETO`).
- **Loop Budgets:** `max_repairs = 2` per branch, `max_expansions = 1`, `max_branches = 3` (pivot or escalate if the same step fails twice).

```text
reasoning-xray/
├── assets/
│   ├── reasoning-xray-flow.jpg      # 4-step Reasoning X-Ray visual flow
│   ├── oracle-repair-chart.png      # Step-score & selective repair chart
│   └── real-output-preview.png      # Live Before-vs-After NovaFeed Data A/B comparison
├── examples/
│   └── real-outputs.md              # Full live A/B capture (full, compact, and json modes)
├── references/
│   └── oracle-templates.md          # Templates 0-6 (API, LiteCLI & single-prompt drop-in)
├── SKILL.md                         # Core pure-Markdown skill (drop into any AI chat)
└── README.md                        # Concise guide and use-case demos
```
