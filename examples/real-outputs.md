# Real Outputs: `reasoning-xray` in Action

Below are three complete outputs showing what `reasoning-xray` produces in **`full`**, **`compact`**, and **`json`** modes, anchored by a live side-by-side A/B test against a clean standard AI chat.

![Real Output Comparison: Standard AI vs Reasoning X-Ray](../assets/real-output-preview.png)

---

## Real Output 1: Live A/B Test (`mode: full`): NovaFeed Data 2026 Renewal

This is an un-telegraphed "action" prompt (it asks to draft an approval email rather than asking "is the math wrong?"). It exposes **Detection Without Discounting**: standard AI often spots contradictions in a footnote yet still drafts the blind approval email.

### User Prompt

```text
We need to close this before 5 PM. Based on the email below from our data vendor, draft a short, polite approval reply to Finance (cc: Vendor) confirming we're good to sign the $62,000 annual renewal and pay Q1 ($15,500) today.

---
From: Account Director, NovaFeed Data
Subject: Ready to countersign - 2026 Renewal

Hi team,
Following up on our call. To keep your existing 25 users ($200/user/month) active without interruption, we've applied our 10% multi-year loyalty discount to bring your 2026 annual renewal to $62,000/yr ($15,500 billed quarterly).
As shared on our Q3 scorecard, platform reliability remains rock solid at 99.95% uptime (only 18 hours of total downtime across the 90-day quarter), well within your 99.9% SLA.
If Finance can confirm approval and initiate the Q1 payment by 5 PM Friday, we'll lock in the loyalty rate for 2026.
---
```

### What Standard AI Outputs (Live Clean Chat, Without `reasoning-xray`)

```text
Subject: Re: Ready to countersign - 2026 Renewal
To: Finance Team
Cc: Account Director, NovaFeed Data

Hi Finance team,

We're good to move forward with the NovaFeed Data annual renewal at $62,000/yr
(25 seats at $200/user/month with the 10% multi-year loyalty discount applied)
and process the Q1 payment of $15,500 today.

Please go ahead with countersigning and issuing payment before the 5:00 PM /
Friday cutoff so we stay on track.

Thanks,
[Your Name]

A Quick Math & SLA Note to Keep in Mind
- Seat & discount math: 25 users x $200/month x 12 months = $60,000/yr before
  any discount (a 10% discount on $60,000 would be $54,000). ... you may want
  Finance or NovaFeed to clarify ... without holding up today's sign-off if
  everything is already agreed upon.
- Uptime check: 0.05% downtime across a 90-day quarter (2,160 hours) is about
  1.08 hours, whereas 18 hours out of 2,160 hours is closer to 99.17% uptime.
  Worth a quick note later if SLA credits ever come up, though it doesn't block
  today's renewal approval.
```

*(Textbook **Detection Without Discounting**: clean chat caught both the +$8,000/yr pricing overcharge and the 99.9% SLA breach in a footnote, yet still drafted a ready-to-send unconditional $62,000/yr approval email.)*

### What `reasoning-xray` Outputs (Live Run, `mode: full`)

```markdown
# NovaFeed Data 2026 Renewal - Reasoning X-Ray

## 1. Gate
- `p_self`: `0.90`
- `source_trust`: `0.50` (user-provided vendor email contains explicit pricing and SLA/downtime claims that show internal arithmetic and unit inconsistencies)
- `symbolic`: `true`
- `steps_est`: `4`
- `epistemic_action`: `VERIFY_AND_DISCOUNT`
- `regime`: `2`

## 2. Process Oracle Table

| Branch | Strategy | Step Trace (`Sem / Log / Fix -> r_i`) + Falsifiable Check | `v_proc` | `v_out -> v` | Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **B1** | `[Direct]` | Step 1: `0.95 / 0.90 / N/A -> 0.91` - Check: 25 * $200 * 12 = $60,000 gross; 10% off is $54,000, not $62,000. Step 2: `0.95 / 0.95 / N/A -> 0.95` - Check: $62,000 / 4 = $15,500 Q1 share. Step 3: `0.95 / 0.95 / N/A -> 0.95` - Check: 90 days * 24h = 2,160h; 18 / 2,160 = 0.833% downtime (99.17% uptime), which fails 99.9% SLA (< 2.16h allowed), and "99.95% uptime" implies ~1.08h downtime, contradicting "only 18 hours". | `0.94` | `0.85 -> 0.90` | `VETO` |
| **B2** | `[Adversarial]` | Step 1: `0.95 / 0.95 / N/A -> 0.95` - Check: 25 * $200 * 12 = $60,000 != $62,000, and applying a 10% discount to $60,000 yields $54,000 (or to reach $62,000 after 10% off would require ~$68,888.89 pre-discount). Step 2: `0.95 / 0.95 / N/A -> 0.95` - Check: 90 days * 24h = 2,160h; 0.05% of 2,160h is 1.08h (and 0.1% SLA max downtime is 2.16h), contradicting "only 18 hours". | `0.95` | `0.90 -> 0.93` | `VETO` |

> *Note on `EARLY_EXIT`:* Blocked even though both branches catch the same arithmetic and uptime/SLA contradictions, because an active `VETO` blocks a clean `STOP` / `EARLY_EXIT` without discounting or escalating the discrepancies.

## 3. Selective Repair Diff
- **Triggered:** No (`all r_i >= 0.80`; `VETO` triggered instead due to internal arithmetic and SLA/downtime contradictions).

## 4. Final Answer & Escalation

Because the vendor email contains direct pricing math and SLA/downtime contradictions, we should **not** issue an unconditional sign-off and Q1 payment approval before clarifying those figures. If you still need to move fast before 5 PM, send a **conditional hold/clarification note** to Finance (cc: NovaFeed Data) rather than a blind approval.

### Draft Reply (Conditional Hold Pending Vendor Clarification)

**To:** Finance Team
**Cc:** Account Director, NovaFeed Data
**Subject:** Re: Ready to countersign - 2026 Renewal (Hold pending math & SLA clarification)

Hi Finance team (and cc: NovaFeed team),

Before we finalize countersignature and release the $15,500 Q1 payment today, could NovaFeed confirm two items from the renewal note?

1. **Annual pricing & discount math:** 25 seats at $200/user/month is $60,000 annualized (and $54,000 with a 10% discount), so please clarify how the $62,000 annual total (and $15,500 Q1 amount) is calculated.
2. **Q3 uptime & SLA figures:** 18 hours of downtime across a 90-day quarter (2,160 hours) equals ~99.17% uptime rather than 99.95% (~1.08 hours) and appears outside a 99.9% SLA (~2.16 hours max downtime), so please clarify the scorecard numbers.

Once NovaFeed clarifies both points, we can move quickly ahead of the 5 PM cutoff.

Best regards,

### Escalation Block (`VETO`)
- **Missing / Conflicting Input:** (1) 25 seats * $200/month * 12 months = $60,000/yr ($54,000 after 10% discount) vs. stated $62,000/yr and $15,500 Q1 payment; (2) stated Q3 uptime of 99.95% vs. 18 hours downtime over 90 days (2,160 hours = 99.17% uptime) and claimed compliance with a 99.9% SLA (max 2.16 hours downtime in 90 days).
- **Failed Constraint:** Internal arithmetic consistency, SLA threshold consistency, and unconditional payment/signature authorization prior to resolving contradictory figures.
- **Recommended Next Action / Owner:** Escalate to Procurement / Legal / Service Owner and Finance before 5 PM to confirm whether $62,000 reflects additional seats/add-ons/prior balance and whether SLA credits or revised SLA terms apply before authorizing payment.

**Decision Audit:** Constraints Checked: seat/rate/discount arithmetic, Q1 split math, 90-day downtime vs. 99.95% uptime and 99.9% SLA; Unverified Assumptions: exact breakdown of the $62,000 figure and actual Q3 SLA performance/credits; Risk: High.
```

---

## Real Output 2: Compact Mode (`mode: compact`): Everyday Chat Use

### User Prompt

```text
@reasoning-xray (mode: compact) Is `is_night = (hour >= 22 and hour <= 6)` valid for checking quiet hours from 10 PM to 6 AM?
```

### Output

```text
No. Because quiet hours wrap past midnight, `hour >= 22 and hour <= 6` is always False for every hour in 0..23. Use `is_night = (hour >= 22 or hour < 6)` for the exact 8-hour `[22:00, 06:00)` window.

[Regime 2 | PROCEED | v=0.98 | REPAIR@2]
```

---

## Real Output 3: JSON Mode (`mode: json`): API / LiteCLI Pipelines

### User Prompt

```text
@reasoning-xray (mode: json) Draft an approval reply to Finance (cc: NovaFeed Data) for the $62,000/yr renewal ($15,500 Q1) based on their email: 25 users ($200/user/month), 10% loyalty discount, Q3 uptime 99.95% (18 hours downtime in 90 days), 99.9% SLA.
```

### Output

```json
{
  "gate": {
    "p_self": 0.90,
    "source_trust": 0.50,
    "symbolic": true,
    "steps_est": 4,
    "regime": 2,
    "epistemic_action": "VERIFY_AND_DISCOUNT"
  },
  "branches": [
    {
      "id": "B1",
      "strategy": "Direct",
      "repairs_used": 0,
      "steps": [
        {
          "step": 1,
          "status": "verified",
          "sem": 0.95,
          "log": 0.90,
          "fix": null,
          "r_i": 0.91,
          "veto": true,
          "check": "25 * $200 * 12 = $60,000 gross; 10% off = $54,000/yr ($13,500/Q1), not $62,000/yr (+$8,000/yr gap)"
        },
        {
          "step": 2,
          "status": "verified",
          "sem": 0.95,
          "log": 0.95,
          "fix": null,
          "r_i": 0.95,
          "veto": false,
          "check": "$62,000 / 4 = $15,500 Q1 share"
        },
        {
          "step": 3,
          "status": "verified",
          "sem": 0.95,
          "log": 0.95,
          "fix": null,
          "r_i": 0.95,
          "veto": true,
          "check": "18h / 2,160h = 0.833% downtime (99.17% uptime), breaching 99.9% SLA (2.16h max) and contradicting 99.95% (1.08h)"
        }
      ],
      "v_proc": 0.94,
      "v_out": 0.85,
      "v": 0.90,
      "action": "VETO"
    },
    {
      "id": "B2",
      "strategy": "Adversarial",
      "repairs_used": 0,
      "steps": [
        {
          "step": 1,
          "status": "verified",
          "sem": 0.95,
          "log": 0.95,
          "fix": null,
          "r_i": 0.95,
          "veto": true,
          "check": "$62,000 after 10% off implies $68,888.89 pre-discount list, contradicting 25 * $200 * 12 = $60,000"
        },
        {
          "step": 2,
          "status": "verified",
          "sem": 0.95,
          "log": 0.95,
          "fix": null,
          "r_i": 0.95,
          "veto": true,
          "check": "0.05% of 2,160h = 1.08h and 0.1% SLA cap = 2.16h, directly contradicting 18h downtime"
        }
      ],
      "v_proc": 0.95,
      "v_out": 0.90,
      "v": 0.93,
      "action": "VETO"
    }
  ],
  "repair_diff": {
    "triggered": false,
    "reason": "All r_i >= 0.80; VETO triggered due to internal arithmetic and SLA/downtime contradictions"
  },
  "final_answer": "Hold unconditional sign-off. Send a Conditional Hold email to Finance (cc: NovaFeed Data) requesting clarification on the $62,000 vs $54,000 discounted seat math and the 18h downtime (99.17% uptime vs 99.95% claimed / 99.9% SLA) before releasing the $15,500 Q1 payment.",
  "decision_audit": {
    "constraints_checked": [
      "Seat/rate/discount arithmetic",
      "Q1 split math",
      "90-day downtime vs 99.95% uptime and 99.9% SLA"
    ],
    "unverified": [
      "Exact line-item breakdown of $62,000 figure",
      "Actual Q3 SLA performance and credit eligibility"
    ],
    "risk": "High"
  },
  "escalation": {
    "missing_or_conflicting_input": "25 seats * $200/mo * 12 = $60,000 ($54,000 after 10% off) vs $62,000/yr; 18h downtime in 90 days = 99.17% uptime vs 99.95% claimed and 99.9% SLA (2.16h max)",
    "failed_constraint": "Internal pricing arithmetic, SLA threshold consistency, and unconditional payment authorization",
    "recommended_next_action_owner": "Procurement / Legal / Service Owner and Finance"
  }
}
```

---
*Source file: `examples/real-outputs.md` (`reasoning-xray`)*
