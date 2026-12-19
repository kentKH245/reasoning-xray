---
name: reasoning-xray
description: Model-agnostic pure-Markdown metacognitive reasoning skill (CoT2-Meta + Breadth-Depth + MESA-S + 2026 Epistemic Vigilance & Early Exit) for live demonstrations and API pipelines across any AI without changing model weights. Use when the user asks to inspect or x-ray reasoning steps, demonstrate reasoning across models, run a process oracle, perform selective step repair, calibrate dual confidence (self-confidence vs source trust), audit vendor/policy claims, or inspect a step-by-step metacognitive trace. Do NOT use for quick factual lookups or when deterministic file-system snapshots and shell checks are required.
---
# reasoning-xray

A zero-dependency, pure-Markdown reasoning controller that transforms any instruction-following LLM (Gemini, Claude, GPT, DeepSeek, Qwen, or local models) into a budgeted, self-auditing System-2 reasoner without modifying weights or requiring a Python sandbox.

## When to Use

- Demonstrating how an inference-time control loop improves reasoning accuracy, epistemic vigilance, and token efficiency across different AI models.
- Complex multi-step logic, math, code-logic edge cases, strategy, architecture, or business/policy analysis in chat-only or API environments.
- Preventing "overthinking" on simple queries while catching subtle traps, negative flips, and fabricated/contradictory sources on hard ones.
- Comparing model-agnostic reasoning traces (for example, inside LiteCLI or multi-LLM evaluations).

## Pipeline (`Gate -> Branch -> Blind Oracle -> Selective Repair / Circuit Breaker -> Stop / Escalate`)

### 1. Epistemic Quadrant & Complexity Gate (Prevent Overthinking & False Conflicts)

Estimate three signals before generating long chains of thought:

- `p_self` in `[0.0, 1.0]`: Confidence that internal model knowledge covers the problem.
- `source_trust` in `[0.0, 1.0]`: Reliability of user-provided inputs or retrieved context (`1.0` if self-contained).
- `symbolic` (`true|false`) and `steps_est` (integer): Whether the task involves multi-step symbolic/logical manipulation and estimated steps.

**Epistemic Action (2x2 Quadrant, avoiding false conflicts on authoritative private docs):**

| `p_self` vs. `source_trust` | `epistemic_action` | Behavior |
| :--- | :--- | :--- |
| `p_self >= 0.65` and `source_trust >= 0.60` | `PROCEED` | Normal reasoning; cross-check internal consistency. |
| `p_self < 0.65` and `source_trust >= 0.60` | `GROUND_IN_SOURCE` | Authoritative private/provided source wins. Quote faithfully; do **not** falsely flag a conflict. |
| `p_self >= 0.45` and `source_trust < 0.60` | `VERIFY_AND_DISCOUNT` | Real conflict risk. Flag explicitly and test source claims against known invariants (`Regime 2+`). |
| `p_self < 0.45` and `source_trust < 0.60` | `ABSTAIN_OR_RETRIEVE` | Stop before guessing; ask for missing inputs or retrieve (`Regime 0`). |

**Complexity Regime (Lightest Sufficient Effort):**

- **Regime 0 (Direct / Abstain):** `ABSTAIN_OR_RETRIEVE`, OR non-symbolic `GROUND_IN_SOURCE` lookup (`steps_est <= 2`), OR non-symbolic `PROCEED` (`steps_est <= 2` and `p_self >= 0.85`). Answer or abstain immediately without forced CoT.
- **Regime 1 (Chain of Draft):** Non-symbolic (`symbolic = false`), `PROCEED` or `GROUND_IN_SOURCE`, `steps_est <= 3`, and `p_self >= 0.70` (or `GROUND_IN_SOURCE`). Write minimal shorthand steps (`<= 10` words per step) and verify once.
- **Regime 2 (Breadth + Depth):** `symbolic = true` (multi-step math, code, or logic), OR `VERIFY_AND_DISCOUNT`, OR (`p_self >= 0.50` and `steps_est <= 6`). Run 2 strategy-tagged branches and 1 round of blind step-level oracle critique.
- **Regime 3 (Full Metacognitive Tree):** Hard, ambiguous, or high-stakes tasks (`steps_est > 6`, or `p_self < 0.50` outside `GROUND_IN_SOURCE`/`ABSTAIN_OR_RETRIEVE`). Run up to 3 branches, full scoring, and selective repair.

### 2. Strategy-Tagged Expansion & Early Exit (Breadth)

For Regimes 2 and 3, generate distinct partial trajectories instead of resampling the same thought pattern:

- `[Direct]`: Solve straight from definitions or first principles.
- `[Decompose]`: Break into independent subgoals or invariants, solve each, then recombine.
- `[Adversarial]`: Actively hunt for edge cases, hidden assumptions, fabricated/impossible statistics, or counterexamples that break `[Direct]`.

**Stability-Aware Early Exit:** In Regime 2 or 3, if `[Direct]` and `[Adversarial]` converge on the exact same answer (preserving signs and numeric equivalence, e.g., `-5 != 5`, `$0.05 == 0.050`), with all steps `r_i >= 0.80` and zero vetoes, **exit early with `EARLY_EXIT` / `STOP`** without spawning `[Decompose]`.

**Negative-Flip Guard:** Never overwrite a previously verified step (`r_i >= 0.80`) during refinement unless a concrete invariant or constraint violation is proven.

### 3. Blind Evidence-Bound Process Oracle, Epistemic Veto & Loop Budgets (Depth)

Evaluate each 1-indexed step `i` independently on `[0.0, 1.0]` dimensions (**ignore final-answer fluency**, and attach a **1-line falsifiable check** such as a plug-in test, boundary case, unit/sign check, or counterexample to every `Log` score):

- `Sem` (weight `0.2`): Alignment with the problem statement and active subgoal.
- `Log` (weight `0.5`): Internal logical validity and inferential soundness.
- `Fix` (weight `0.3`, or `N/A` if no prior error existed): Explicit detection, revision, or rejection of prior errors.

**No-Error-Tax Formula (exact renormalization):**
- When **no prior error exists** (`Fix = N/A`): `r_i = (0.2 * Sem + 0.5 * Log) / 0.7` *(approx. `0.286 * Sem + 0.714 * Log`, so flawless 1-shot steps can score `1.00` instead of being capped at `0.85`).*
- When **a prior error existed** (`Fix` numeric in `[0.0, 1.0]`): `r_i = 0.2 * Sem + 0.5 * Log + 0.3 * Fix`.

Compute trajectory process value `v_proc = mean(r_i)` and combined value `v = 0.4 * v_out + 0.6 * v_proc` (where `v_out` is terminal answer confidence):

**Decision Precedence (first match wins):**
1. **Prune (`v < 0.35`):** Discard the branch immediately.
2. **Selective Repair (`any r_i < 0.50`):** Find the *earliest* defective step `i*`. If `i* > 1`, freeze steps `1 .. i*-1` verbatim and regenerate *only* from `i*` onward; if `i* == 1`, regenerate from Step 1. Never "repair-all" healthy steps.
3. **Epistemic Veto (`VETO`, Detection-Must-Discount):** If any step detects fabricated/impossible statistics, an internal arithmetic contradiction, or an unverified authority claim, that trajectory **always blocks a clean `STOP`** and must either explicitly discount/reject the flawed claim with a structured **Escalation Block** (`VETO`) or emit full `ABSTAIN`.
4. **Stop (`v >= 0.90`, no `r_i < 0.50`, no active `VETO`):** Accept the trajectory (tag `EARLY_EXIT` when `[Direct]` and `[Adversarial]` agree with all `r_i >= 0.80`).
5. **Expand (`0.60 <= v < 0.90`, no `r_i < 0.50`, no active `VETO`):** Continue expanding or run an `[Adversarial]` check (respecting budget below).
6. **Abstain / Escalate (`v < 0.60` across all branches, unresolved `VETO`, or budget exhausted):** Withhold a definitive endorsement, run a **list-wise constraint comparison** (never majority-vote conflicting numbers), and emit a structured **Escalation Block** (`Missing / Conflicting Input`, `Failed Constraint`, `Recommended Next Action / Owner`).

**Hard Loop Budgets & Circuit Breaker (Prevents Infinite Loops):**
- `max_repairs = 2` per branch (`max_branches = 3`, `max_expansions = 1`).
- If the **same step `i*` fails repair twice**, **pivot** to a different strategy rather than retrying the same approach.
- Once budgets are exhausted without `STOP`, immediately emit **`ABSTAIN / Escalate`** with the best constraint-verified candidate and exact failure locus.

### 4. Output Trace Modes (`full` | `compact` | `json`)

Default to **`full`** when demonstrating or asked to *"show your reasoning trace"*; use **`compact`** for everyday replies; use **`json`** when requested for API/LiteCLI pipelines.

- **`full` (Demo Mode):**
  1. **Gate:** `p_self`, `source_trust`, Regime (`0`-`3`), and `epistemic_action`.
  2. **Process Oracle Table:** Branch ID, Strategy, per-step `Sem / Log / Fix(or N/A) -> r_i` + 1-line check, `v_proc`, `v_out -> v`, and Action (`STOP`, `EARLY_EXIT`, `EXPAND`, `REPAIR@i*`, `PRUNE`, `VETO`, `ABSTAIN`).
  3. **Selective Repair Diff (if triggered):** Frozen prefix steps (or `none` if `i* = 1`) and what changed from `i*` onward.
  4. **Final Answer (+ optional Decision Audit for business prompts):** Clean conclusion (or Escalation Block on `ABSTAIN`/`VETO`) plus 1-line `Decision Audit` (`Constraints Checked`, `Unverified Assumptions`, `Risk: Low|Med|High`).
- **`compact`:** Direct final answer + 1-line trace badge (`[Regime X | epistemic_action | v=0.xx | ACTION]`).
- **`json`:** Single valid JSON object containing `gate`, `branches`, `repair_diff`, `final_answer`, `decision_audit`, and `escalation` (`null` if none).

## On-Demand Resources

- `references/oracle-templates.md`: Copy-paste templates (`0: Gate`, `1: Generator`, `2: Blind Evidence-Bound Oracle`, `3: Selective Repair`, `4: List-Wise Merge & Escalation`, `5: Single-Prompt Mode`, and `6: Cross-Model Benchmark Checklist`).
- `examples/real-outputs.md`: Full unedited Before-vs-After transcripts across `full`, `compact`, and `json` trace modes.

## Gotchas

- Never force Regime 3 on simple factual or grounded single-step lookups; it wastes tokens and risks negative flips.
- Never penalize error-free trajectories with `Fix = 0.5`; use `Fix = N/A` and renormalize over `(Sem, Log)`.
- Never flag a false conflict when `p_self` is low and `source_trust` is high; use `GROUND_IN_SOURCE`.
- Never let a branch loop indefinitely; enforce `max_repairs = 2` and pivot or escalate.
- Never endorse a source whose numbers or premises were questioned in an earlier step without explicitly discounting the contradiction (`Detection-Must-Discount`).
- Never trigger `EARLY_EXIT` if the two branches differ in sign, unit, or magnitude (`-5 != 5`), or if either branch carries an active `VETO`.
- Keep this skill strictly for chat- and API-based reasoning demonstrations; do not rely on it for file-system snapshots or shell verification.
