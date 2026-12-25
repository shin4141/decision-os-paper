# Decision-OS V10: Survival-Bounded Planning
## Recalculating Goal-Length Without Breaking the Carrier of Aspiration

V10 proposes rescaling goals while preserving the people, resources, and recovery capacity needed to continue. It is a conceptual planning framework; the prompts below are reflective examples, not validated predictions or a complete implemented planning system.

[English paper (PDF)](Decision_OS_V10_Recalculating_Goal_Length_Without_Breaking_the_Carrier_of_Aspiration_EN_v1.pdf) · [日本語稿（PDF）](Decision_OS_V10_Recalculating_Goal_Length_Without_Breaking_the_Carrier_of_Aspiration_JP_v1.pdf)

DOI `10.5281/zenodo.20371623`, published preprint, 2026-05-25, deposited `v2.0`. The earlier short Note is a separate `v1.0` publication in the same V10 lineage; see below. Return to the [series index](../../README.md#series-index).

---

## For people who want AI that does not deny their dream

If you want an AI that does not simply tell you to give up on your dream,  
but also does not push you until you break, read V10 into the model and ask it to evaluate your goal.

**GO / HOLD / RESCALE**

V10 is designed for moments when the question is not:

> "Can I reach this goal?"

but:

> "Can I continue pursuing this goal without destroying the Carrier that must carry my Aspire?"

---

## Ordinary prompt vs. V10 prompt

Ordinary prompt:

> "Create a roadmap to make my dream come true."

V10 prompt:

> "Check whether my current Goal-Length can be carried without burning the Carrier of my Aspire."

Ordinary AI roadmaps often encourage progress.  
V10 roadmaps check whether progress is still survivable.

---

## Files

- Earlier Note: [local PDF](Decision_OS_V10_Note_Survival_Bounded_Planning_V1.pdf); DOI `10.5281/zenodo.19871495`, *Decision-OS V10: Survival-Bounded Planning: Why Optimization Conflicts with Survival*, working paper, `v1.0`, 2026-04-29.
- Full Paper (EN): [local PDF](Decision_OS_V10_Recalculating_Goal_Length_Without_Breaking_the_Carrier_of_Aspiration_EN_v1.pdf).
- Full Paper (JP): [local PDF](Decision_OS_V10_Recalculating_Goal_Length_Without_Breaking_the_Carrier_of_Aspiration_JP_v1.pdf).

The full-paper filenames retain `_v1`; the deposit is `v2.0`. Both DOI records belong to concept DOI `10.5281/zenodo.19871494`. Filename/subject matching is not a byte-identity check; see [verification limits](../../docs/gateway_update_2026-09-13.md).

---

## One-line thesis

Planning is not the preservation of a fixed goal.  
Planning is the repeated recalculation of a survivable trajectory toward Aspire.

---

## What V10 Does

Decision-OS V10 introduces **Survival-Bounded Planning**.

It argues that long-term planning should not preserve a fixed goal form at all costs.  
When fixed-goal optimization begins to consume the person, organization, relationship base, time, or recovery capacity, the trajectory must be rescaled.

V10 separates:

- **Dream**: the human-readable surface
- **Goal**: the temporary form of Aspire
- **Aspire**: the long-horizon directional gradient
- **Carrier**: the person, organization, resources, relationships, time, credibility, and recovery capacity
- **Goal-Length**: the effective burden of pursuing the current goal form
- **Returnability**: the ability to return from deviation without destroying future participation
- **Recovery Debt**: accumulated burden without a credible repayment window
- **Branching**: the remaining set of viable future paths

---

## Operational Gate

V10 converts this into a practical gate:

| Output | Meaning |
|---|---|
| **GO** | Continue with the smallest reversible delta |
| **HOLD** | Pause for observation, recovery, and evidence conditions |
| **PROTECTIVE RESCALE** | Lighten, lengthen, narrow, or reduce the current Goal-Length to protect the Carrier |
| **ACCELERATIVE RESCALE** | Shorten or advance Goal-Length only when increased load has already been absorbed |

Protective Rescale is used when Returnability declines, Recovery Debt becomes unpaid, or Branching narrows.  
Accelerative Rescale is used only when increased load has already been absorbed by the Carrier.

---

## Why this matters for AI assistance

AI can generate motivation, roadmaps, alternatives, encouragement, and future images faster than ever.  
V10 asks whether AI-generated motivation increases usable trajectory energy without increasing unrecoverable load.

> AI-generated motivation should fuel the trajectory, not consume the engine that carries it.

A dream-supporting AI should not merely optimize the user's current goal.  
It should check whether the Aspire can still be carried.

---

## V10 Dream Roadmap Prompt

Copy and paste the following prompt into an AI assistant after giving it the V10 paper.

```
Analyze the following dream using Decision-OS V10.

Purpose:
Do not decide whether I should abandon the dream.
Instead, distinguish the Dream, Aspire, Goal-Length, Carrier capacity, Recovery Debt,
Returnability, and Branching. Then output the correct gate verdict and a rescaled roadmap.

Input:
1. My dream:
2. Why I want it:
3. Current goal form:
4. Deadline or time horizon:
5. Available time:
6. Available money:
7. Family, work, health, or social constraints:
8. Progress already made:
9. What is already being depleted:
10. Decision I am currently facing:

Output:
- Dream
- Aspire
- Current Goal
- Baseline Completion Line
- Carrier
- Internal Progress
- Delayed Load
- Recovery Debt
- Returnability
- Branching
- Gate: GO / HOLD / PROTECTIVE RESCALE / ACCELERATIVE RESCALE
- Recommended Roadmap
- One sentence: "Do not abandon the dream; rescale the Goal-Length by ____."
```

---

## Example: Café Dream Roadmap

A 46-year-old company employee wants to quit his job and open a small local café by age 50.

V10 does not simply say "go for it" or "give up." It separates:

- **Aspire**: creating a place where people can return and feel at ease
- **Current Goal**: quitting the company job and opening a physical café
- **Carrier**: health, family, savings, income, time, and recovery capacity
- **Recovery Debt**: sleep loss, reduced family time, decreasing savings
- **Returnability**: still reversible now, but sharply reduced after signing a lease

**V10 Output: HOLD → Protective Rescale**

Do not abandon the dream. Do not sign a full property lease yet.  
Test the Aspire through shared-space, pop-up café events, weekend operation, or smaller staged experiments first.

---

## Optional Memory Instruction

Save the following in your AI assistant:

```text
When helping me with long-term dreams or major projects, use Decision-OS V10.
Before encouraging me to continue, check my Aspire, Goal-Length, Carrier capacity,
Recovery Debt, Returnability, Branching, and whether the correct gate is GO, HOLD,
Protective Rescale, or Accelerative Rescale.
Do not simply optimize my current goal if it is burning the Carrier of my Aspire.
```

Japanese version:

```text
長期の夢や大きなプロジェクトを相談するときは、Decision-OS V10形式で考えてください。
単に目標達成を応援するのではなく、Aspire、Goal-Length、Carrier capacity、Recovery Debt、
Returnability、Branchingを確認し、GO / HOLD / Protective Rescale / Accelerative Rescale の
どれが妥当かを出してください。
Aspireを運ぶCarrierを壊す形で現在のGoalを最適化しないでください。
```

---

## Boundary

V10 is not a theory of abandoning dreams.  
It is not a guarantee that dreams will be achieved.  
It is not financial, medical, legal, psychological, career, or professional advice.

It claims only that when fixed-goal optimization begins to consume the Carrier of Aspire, the trajectory should be rescaled before Returnability collapses.

Users remain responsible for their decisions. For high-stakes financial, legal, medical, mental health, employment, family, or safety-related decisions, consult qualified professionals and use V10 only as a supplementary reflection tool.

---

## Citation

Nagata, Shinichi. Decision-OS V10: Recalculating Goal-Length Without Breaking the Carrier of Aspiration — Aspiring SiriusA Intelligence. 2026.

Zenodo version DOI: `10.5281/zenodo.20371623`, deposited `v2.0`.
