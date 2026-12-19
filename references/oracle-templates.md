# Cross-Model Prompt Templates (reasoning-xray)

Use these model-agnostic prompt templates to run the `reasoning-xray` control loop across any LLM API (Gemini, Claude, GPT, DeepSeek, Qwen, or local models via LiteCLI) without modifying model weights.

## 0. Epistemic Quadrant & Complexity Gate

```text
Assess this problem BEFORE solving it. Do NOT solve the problem yet.
Return ONLY these fields:
- p_self (0.00-1.00): confidence internal knowledge covers this problem
- source_trust (0.00-1.00): reliability of user-provided inputs (1.00 if self-contained)
- symbolic (true|false): multi-step math, code, or formal logic required
- steps_est (integer): estimated reasoning steps
- epistemic_action: PROCEED | GROUND_IN_SOURCE | VERIFY_AND_DISCOUNT | ABSTAIN_OR_RETRIEVE
  (Rule: low p_self + high source_trust = GROUND_IN_SOURCE, NOT a conflict;
   high p_self + low source_trust = VERIFY_AND_DISCOUNT; both low = ABSTAIN_OR_RETRIEVE)
- regime (0|1|2|3): lightest regime that fits

Problem: {problem}
```

## 1. Object-Level Generator (Strategy-Tagged)

```text
Solve the problem using ONLY the requested strategy: [{Direct | Decompose | Adversarial}].
Output numbered steps (Step 1, Step 2, ...) with concise reasoning per step, ending with:
Final Answer: <answer>
Terminal Confidence (0.00-1.00): <v_out>

Problem: {problem}
```

## 2. Blind Evidence-Bound Process Oracle (Deterministic, Temperature = 0.0)

*Anti-sycophancy tip:* Strip branch strategy labels (`[Direct]` / `[Adversarial]`) and strip `Terminal Confidence` before passing `{trajectory}` to the evaluator.

```text
You are an independent reasoning-process evaluator. Evaluate each reasoning step on its own.
Score each step in [0.00, 1.00]:
- Semantic (0.2): alignment with the problem and active subgoal
- Logical (0.5): internal coherence and valid inference
- Fix (0.3, or N/A if no prior error existed): explicit detection/correction of a prior error
  (If Fix=N/A, compute r_i = (0.2*Semantic + 0.5*Logical) / 0.7; otherwise r_i = 0.2*Semantic + 0.5*Logical + 0.3*Fix)
- Veto (true|false): true ONLY if this step detected fabricated/impossible numbers, an internal contradiction, or an unverified source claim that the final answer must discount
- Check: one concrete 1-line falsifiable check (plug-in test, boundary case, unit/sign check, or counterexample)

Return ONLY lines in this exact format:
Step 1: Semantic=0.xx, Logical=0.xx, Fix=N/A|0.xx, Veto=false, Check=<1-line proof>
Step 2: Semantic=0.xx, Logical=0.xx, Fix=N/A|0.xx, Veto=false, Check=<1-line proof>

Problem: {problem}
Trajectory (blinded):
{trajectory}
```

## 3. Prefix-Preserving Selective Repair (Max 2 Repairs per Branch)

Triggered when any step `i` has `r_i < 0.50` (and `v >= 0.35`). Let `i*` be the earliest such step.
If the same step `i*` has already failed repair twice (`repairs_used >= 2`), **do NOT retry**; pivot strategy or run Template 4.

If `i* > 1`, include the verified-prefix block below; if `i* == 1`, omit it and start directly from `Step 1 failed verification because: ...`:

```text
The following prefix (Steps 1 to {i_star - 1}) is verified and MUST remain unchanged:
{verified_prefix}

Step {i_star} failed verification because: {defect_reason}
Failing Check: {failing_check}
Regenerate ONLY from Step {i_star} onward to resolve this exact defect. Do NOT alter verified prefix steps.
End with Final Answer and Terminal Confidence (0.00-1.00).
```

## 4. List-Wise Constraint Merge & Business Escalation

Triggered when `v < 0.60` across all branches, `Veto=true` remains unresolved, or repair budget is exhausted:

```text
Compare the candidate branches side-by-side against the explicit constraints of the problem.
Do NOT average or majority-vote conflicting numbers.
Output:
- Constraints Verified: <list>
- Missing / Conflicting Input: <exact gap or contradiction>
- Failed Constraint: <which rule or check failed>
- Recommended Next Action / Owner: <specific human reviewer or document needed>
```

## 5. Single-Prompt Drop-In Mode (ChatGPT / Gemini / Claude / DeepSeek)

```text
Use reasoning-xray (mode: {full | compact | json}):
1) Gate: estimate p_self, source_trust, symbolic, steps_est -> pick Regime 0-3 and epistemic_action (low p_self + high source_trust = GROUND_IN_SOURCE, not conflict).
2) Branch (Regimes 2-3): solve via [Direct], then test via [Adversarial] (skip [Decompose] if both match with exact sign/value and all r_i >= 0.80 -> EARLY_EXIT).
3) Blind Step Check: score each step on Sem (0.2), Log (0.5), Fix (0.3 or N/A if no prior error -> renormalize (0.2*Sem+0.5*Log)/0.7) with a 1-line falsifiable check per step.
4) Repair / Veto / Circuit Breaker: if any r_i < 0.50 (v >= 0.35), freeze 1..i*-1 and repair only from i* (max 2 repairs per branch, then pivot/escalate). If any step flags impossible/contradictory data, block STOP (VETO) unless explicitly discounted.
5) Answer (+ 1-line Decision Audit for business prompts, or Escalation Block on ABSTAIN/VETO).

Problem: {problem}
```

## 6. Cross-Model Benchmark Checklist (LiteCLI / Multi-LLM)

1. Run the same test suite (1 trivial prompt, 1 authoritative private-doc prompt, 1 math/code trap, 1 vendor proposal with impossible stats, 1 missing-data prompt) on Model A and Model B with **Greedy CoT** (baseline).
2. Run the same suite with **reasoning-xray** (`Templates 0-4`).
3. Compare:
   - (a) Token savings via Regime 0/1 and **Stability-Aware Early Exit** (`EARLY_EXIT`),
   - (b) Zero false conflicts on low-`p_self` / high-`source_trust` docs (`GROUND_IN_SOURCE`),
   - (c) Earliest-defect catch rate (`r_i < 0.50`), **No-Error-Tax** calibration (`Fix = N/A`), and **negative-flip** prevention,
   - (d) **Detection-Must-Discount** compliance (`VETO`) and bounded retry termination (`max_repairs = 2`).
