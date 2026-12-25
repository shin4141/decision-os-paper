# Decision-OS research gateway

Decision-OS studies how human–AI work can remain controllable over time: how to make decisions, integrate updates, preserve usable memory, close work so it can be resumed, and decide whether another cycle or public release is justified. It proposes structures for keeping evidence, responsibility, stop conditions, and recovery paths attached to decisions.

[Paper index](#series-index) · [V8 Time-Tube](notes/v8/Decision_OS_V8_Time_Tube_Control_for_Self_Safe_AGI__EN２.pdf) · [V13 Working AI Loops](notes/v13/Decision-OS_V13_From_Human_Aspiration_to_Working_AI_Loops_EN.pdf) · [V14 Beyond Safe Stopping](notes/v14/Decision_OS_V14_Beyond_Safe_Stopping_FINAL.pdf) · [Software and evidence](#public-implementations-and-evidence)

The papers are available directly in this repository. The [publication timeline](docs/research_timeline.md) records earlier editions and their DOIs. Public availability alone does not establish peer review or validate a research claim.

## Start here (Gateway)

You do not need to read every volume. Pick the problem closest to your work; follow the optional background only when needed.

| Interest | Start with | Continue if useful |
| --- | --- | --- |
| Memory and reconnection across AI sessions | [V11: Forget for Future](notes/v11/README.md) — compress context while keeping a path to evidence and stop conditions | [V12](notes/v12/README.md) for closure; [V13 implementation](#public-implementations-and-evidence) for selective reuse; [V6](notes/v6/README.md) for integration foundations |
| Completion checks and restartable handoffs | [V12: Completion Integrity](notes/v12/README.md) — check what the next person or AI needs to resume | [V12 software and CI](#public-implementations-and-evidence), then [V13](notes/v13/README.md) for the next-cycle decision |
| Whether to continue, pause, limit, or rescale | [V13 paper (PDF)](notes/v13/Decision-OS_V13_From_Human_Aspiration_to_Working_AI_Loops_EN.pdf) for GO / HOLD / CAP / BLOCK; [V10](notes/v10/README.md) if the goal itself is exhausting available capacity | [LoopKit](#public-implementations-and-evidence), then V11 → V12 for memory and completion |
| Safety and public-release judgment | [V5 Adoption Gate](notes/v5-addendum/README.md), then [V5 Revised](notes/v5/README.md) | [V9.1](notes/v9/README.md) for impact-weighted release and reuse; [V8 (PDF)](notes/v8/Decision_OS_V8_Time_Tube_Control_for_Self_Safe_AGI__EN２.pdf) for control over trajectories |
| Burden returned to humans at handoffs | [V14 Beyond Safe Stopping (PDF)](notes/v14/Decision_OS_V14_Beyond_Safe_Stopping_FINAL.pdf) — who must reconstruct, verify, or repair when a transfer fails? | [V11](notes/v11/README.md) → [V12](notes/v12/README.md) → [V13](notes/v13/README.md) for the adjacent layers |
| Structural theory and research lineage | [V6: Canonical Commitment](notes/v6/README.md) → [V7 Final](notes/v7-final/README.md) → [V8 (PDF)](notes/v8/Decision_OS_V8_Time_Tube_Control_for_Self_Safe_AGI__EN２.pdf) | [V4 (PDF)](notes/Decision-OS_V4_Polaris-Origin.pdf) for structural thinking; [chronological timeline](docs/research_timeline.md) for development history |

For a short evaluator checklist, use [START_HERE.md](START_HERE.md). The [notes directory guide](notes/README.md) routes to local manuscripts and supplements.

<a name="series-index-zenodo"></a>

## Series index

Select a title to open its PDF on GitHub. Each V-number identifies a research layer. The guides explain how the editions relate to each other.

| Paper (PDF) | Research question | More |
| --- | --- | --- |
| [V4 · Polaris-Origin](notes/Decision-OS_V4_Polaris-Origin.pdf) | How can AI help a person see the structure of a problem? | [Grounded Decision Protocol](notes/v4-addendum/README.md) |
| [V5 Revised · SiriusA2](notes/v5/Decision_OS_V5_Revised_SiriusA2_2026-04-28.pdf) | When should a system confirm, pause or revoke an irreversible action? | [Guide and earlier editions](notes/v5/README.md) |
| [V6 · Canonical Commitment Architecture for Non-Destructive Integration](notes/v6/Decision-OS_V6_v2.pdf) | How can updates preserve safety conditions when they are combined? | [PIC guide](notes/v6/README.md) |
| [V7 Final · Guardable Self-Recursive Evolution](notes/v7-final/Decision-OS_V7_Final_EN_v1.0.pdf) | Where can recursive updates fail? | [English edition and Japanese source](notes/v7-final/README.md) |
| [V8 · Time-Tube Control for Self-Safe AGI](notes/v8/Decision_OS_V8_Time_Tube_Control_for_Self_Safe_AGI__EN２.pdf) | How do drift, dependency and reversibility change over time? | [Version history](docs/research_timeline.md#version-relationships) |
| [V9.1 · Impact-Weighted Release](notes/v9/Decision__O_S_V9__1_1.pdf) | When can someone reuse a past judgment, and when do its conditions expire? | [V9 and V9.1](notes/v9/README.md) |
| [V10 · Recalculating Goal-Length Without Breaking the Carrier of Aspiration](notes/v10/Decision_OS_V10_Recalculating_Goal_Length_Without_Breaking_the_Carrier_of_Aspiration_EN_v1.pdf) | How can a plan preserve the resources needed to keep going? | [日本語稿 PDF](notes/v10/Decision_OS_V10_Recalculating_Goal_Length_Without_Breaking_the_Carrier_of_Aspiration_JP_v1.pdf) · [Guide](notes/v10/README.md) |
| [V11 · Forget for Future](notes/v11/Decision_OS_V11___Forget_for_Future.pdf) | What must survive compression so an AI can reconnect to earlier work? | [Paper and earlier note](notes/v11/README.md) |
| [V12 · Completion Integrity](notes/v12/Decision-OS_V12_Completion_Integrity_v2.pdf) | What does the next person or AI need to restart the work? | [Guide and companion software](notes/v12/README.md) |
| [V13 · From Human Aspiration to Working AI Loops](notes/v13/Decision-OS_V13_From_Human_Aspiration_to_Working_AI_Loops_EN.pdf) | How can one cycle of work improve the next? | [Supplement, Japanese draft and earlier notes](notes/v13/README.md) |
| [V14 · Beyond Safe Stopping](notes/v14/Decision_OS_V14_Beyond_Safe_Stopping_FINAL.pdf) | Who owns the work left after a pause or stop? | [v1.0 Final Candidate and earlier note](notes/v14/README.md) |

Read in series order for the conceptual lineage, or consult the [timeline](docs/research_timeline.md#version-relationships) for publication order and edition history.

### Addenda and Value Dynamics notes

| Paper (PDF) | Focus | More |
| --- | --- | --- |
| [V4 Addendum · Grounded Decision Protocol](notes/v4-addendum/Decision_OS_V4_Addendum_Grounded_Decision_Protocol_V5_Compatible_Guard.pdf) | GO, HOLD and NO for irreversible decisions | [Guide](notes/v4-addendum/README.md) |
| [V5 Addendum · SiriusA Adoption Gate](notes/v5-addendum/Decision-OS_V5_Addendum_SiriusA_Adoption_Gate_0p3.pdf) | Adoption checks and evidence requirements | [Guide](notes/v5-addendum/README.md) |
| [V6 Addendum · Evaluation Hooks for PIC](notes/v6/Decision_OS_V6_Addendum_Verification_Note_1p.pdf) | Proposed tests and falsifiers | [Guide](notes/v6/README.md) |
| [V7 Addendum V2 · Why Aspire, Why PIC](notes/v7-addendum/Decision_OS_V7_Addendum_V2__Why_Aspire_Why_PIC.pdf) | Direction and structural invariance | [Guide](notes/v7-addendum/README.md) |
| [Time-is-an-Ally V3](notes/time-is-an-ally/Decision_OS_Note_Time_is_an_Ally_V3.pdf) | Accumulation and re-evaluation | [Note](notes/time-is-an-ally/note.md) |
| [Genesis Selection](notes/genesis-selection/Decision_OS_Note__Genesis_Selection.pdf) | How accumulated value meets external selection | [Guide](notes/genesis-selection/README.md) |
| [Settlement Conditions of Value](notes/settlement-conditions/Decision_OS_Series___Value_Dynamics_Part_III__Settlement_Conditions_of_Value.pdf) | What can endure after selection | [Guide](notes/settlement-conditions/README.md) |

## Public implementations and evidence

**Paper proposals and software evidence answer different questions.** V11–V14 do not establish a complete self-evolving AI system. A schema check, an observed handoff, or a prototype stop condition supports only the tested behavior. The links below distinguish current software entry points from records pinned to the inspected code revision.

| Public implementation | What is available | Verification record and practical limit |
| --- | --- | --- |
| [V12 Completion Integrity](https://github.com/shin4141/decision-os-v12-completion-integrity) | Completion Record schema, CLI, examples, checklist, and CI; [installation guide](https://github.com/shin4141/decision-os-v12-completion-integrity/blob/main/docs/install-in-your-repo.md) | [Successful CI run 27920845535](https://github.com/shin4141/decision-os-v12-completion-integrity/actions/runs/27920845535) at `be1b3f7`; [workflow at that commit](https://github.com/shin4141/decision-os-v12-completion-integrity/blob/be1b3f70128d67e642d288c2bab9b53719720c37/.github/workflows/validate.yml) checks nine example records, including DELAY/BLOCK and declared/inferred output agreement. It checks record structure and restart handles, not the truth of evidence or code correctness. |
| [V13 LoopKit](https://github.com/shin4141/decision-os-v13-loopkit) | Operating prototype: V12→V13 next-loop reporting, handoff, selective external-memory reuse, and a bounded repository scanner. Start with [English onboarding](https://github.com/shin4141/decision-os-v13-loopkit/blob/main/docs/external_intelligence_onboarding.md) and the [reading order](https://github.com/shin4141/decision-os-v13-loopkit/blob/main/docs/ai_reading_order.md); inspect only relevant Field Notes (dated operating observations). | [Forward Use 003](https://github.com/shin4141/decision-os-v13-loopkit/blob/42e406e858b05b6b8aff5cc6669cf10ad506b424/examples/aspire_gap_forward_use_003/results.md) records note selection and a recommendation; [004](https://github.com/shin4141/decision-os-v13-loopkit/blob/42e406e858b05b6b8aff5cc6669cf10ad506b424/examples/aspire_gap_forward_use_004/results.md) records one patch in one private target. These are creator-owned bounded observations, not independent certification or broad adoption evidence. |
| [MMAR/L0 core](https://github.com/shin4141/mmar-l0-core) and [SiriusA core](https://github.com/shin4141/siriusA-core) | Related gate implementations producing PASS / DELAY / BLOCK artifacts; MMAR means Multi-Model / Multi-Rule Analysis. This repository's demo uses MMAR/L0 plus local policy annotations. | [Demo workflow](.github/workflows/decision-gate.yml) and [runs](https://github.com/shin4141/decision-os-paper/actions/workflows/decision-gate.yml). Rule-based synthetic scenarios do not validate the full V5 revised ZK/duress architecture or general real-world safety. |

Further V13 evidence, pinned to inspected public main `42e406e`:

- [Runner v0.2 External Validation Run 001](https://github.com/shin4141/decision-os-v13-loopkit/blob/42e406e858b05b6b8aff5cc6669cf10ad506b424/validation/v13_runner_v0_2_external_validation_run_001.md): 12 scans across three unrelated public repositories; repeated-output determinism and no-write checks passed. Usefulness was one useful, one partly useful, one not useful. Evaluation was internal; independent reproduction and generalization were not established.
- [Onboarding validation](https://github.com/shin4141/decision-os-v13-loopkit/blob/42e406e858b05b6b8aff5cc6669cf10ad506b424/validation/external_intelligence_onboarding_13_189.md): five focused tests and bounded fresh-context trials on a local candidate. The record leaves a fresh public-URL trial unverified and does not validate a new memory implementation.
- [Cycle 006 terminal failure record](https://github.com/shin4141/decision-os-v13-loopkit/blob/42e406e858b05b6b8aff5cc6669cf10ad506b424/validation/a7_creator_live_cycle_006_terminal_public_evidence_001.md): one attempt stopped at `A1_CAPTURE` with `A1_CANDIDATE_INDEPENDENCE_NOT_PASS`; no Note or real After was produced, and A2–A7 did not run. The file remains marked draft/publication approval pending. Its public presence and this link do not certify successful reuse, a complete Compactor, or release eligibility.

The [V12 software release `v2.2.3`](https://github.com/shin4141/decision-os-v12-completion-integrity/releases/tag/v2.2.3) and [V13 software release `v0.1.0`](https://github.com/shin4141/decision-os-v13-loopkit/releases/tag/v0.1.0) are software snapshots, not paper versions. V13's current main has evolved beyond that initial release; use its current README to navigate and fixed commits when describing an observation. Selective reuse does not update model weights, and a successful V12 check does not automatically authorize a V13 GO.

## Decision Gate demo (Actions)

[![Decision Gate](https://github.com/shin4141/decision-os-paper/actions/workflows/decision-gate.yml/badge.svg)](https://github.com/shin4141/decision-os-paper/actions/workflows/decision-gate.yml)

Open the [Decision Gate workflow](https://github.com/shin4141/decision-os-paper/actions/workflows/decision-gate.yml), choose a completed run, and open the `decision_gate` artifact containing `decision_gate.json`. Artifact download requires GitHub sign-in and depends on retention. To dispatch a run, use repository write access or a fork with Actions enabled.

The [workflow source](.github/workflows/decision-gate.yml) offers `pass`, `delay`, `block`, crypto, coordination, phishing, allowlist, and secrets scenarios. Inputs are synthetic; annotations inspect supplied fields, not live wallets, domains, or secrets. Manual runs can be green for any gate verdict; the badge reports workflow status, not safety approval. The workflow fetches the engine's moving `main`, so inspect the run's checkout revision when reproducing it.

Canonical engine contracts are in MMAR/L0: [decision_gate.schema.json](https://github.com/shin4141/mmar-l0-core/blob/main/decision_gate.schema.json) and [mmar_findings.schema.json](https://github.com/shin4141/mmar-l0-core/blob/main/mmar_findings.schema.json). For scope and adoption context, see the [policy semantics](docs/policy-pack-v5.md) and [template boundary](docs/adoption-github-actions.md).

## Terms and evaluation

- **Aspire / Carrier:** the continuing direction of a goal / the human, organization, resources, and recovery capacity that sustain it.
- **As-of / Seat:** the evidence and conditions at a specified time / the holder of decision rights and responsibility.
- **PIC / canonical commitment:** Phase-Invariant Core; integrating admissible updates under declared invariants so update order does not change the committed result.
- **Residue / re-entry:** selected decision-relevant structure retained from prior work / a path back to its source, conditions, and unresolved issues.
- **Joint layer:** a transfer point between sessions, agents, tools, files, or repositories where state and responsibility must continue.

For human or AI evaluation, follow **claims → assumptions → dependencies → check type → falsifier → summary**. Label each claim as a definition, conditional theoretical result, operational proposal, or bounded empirical observation. A confident summary is not evidence; inspect the cited paper and, for implementation claims, the relevant code and result record.

## Citation and historical anchors

Cite the edition you used. For a repository manuscript, give its title, version or cover date, and a permanent GitHub link to the file at the relevant commit. [CITATION.cff](CITATION.cff) includes references for the V13 English paper and V14 candidate. Cite software by its own repository and version.

The [historical DOI table](docs/research_timeline.md#publication-sequence) preserves deposit identifiers even when a Zenodo page is unavailable. The V13 and V14 research-note DOIs refer to those earlier notes only. A concept DOI groups versions of one work.

Older “SSOT” (single source of truth) labels below are **historical fixation anchors only**, not authority over today's entire series:

- V5-era ProjectFiles `v2025-11-03`: DOI `10.5281/zenodo.17511725`; original abbreviated `SHA256=0941d922...` retained as recorded, not a complete verifiable hash.
- Genesis DOI `10.5281/zenodo.17480645`, *SiriusA: Choose the Operating Point*: earlier README associated commit `840c85de344f5dd197dc5122ad9f4ba452f2970d` with that PDF. Byte identity was not reverified here.
- V8 `v2` DOI `10.5281/zenodo.18137204`: earlier README recorded `a771021949fabf4b0ea23141863bab5f1a266e8c`. This does not identify V8 `v3` or later papers.
- [Evidence of 2025-11-04](evidence/2025-11-04/README.txt), [manifest](evidence/manifest.json), and commit [`991d81e2a7`](https://github.com/shin4141/decision-os-paper/commit/991d81e2a7531ae6ab565ce2ced77ed2605fda6f) remain dated evidence records, not a current validation certificate.

The [research timeline](docs/research_timeline.md) preserves the publication sequence and edition relationships. [The September 2026 gateway audit](docs/gateway_update_2026-09-13.md) records sources, validation limits, and rollback. Original papers, PDFs, evidence, hashes, releases, and tags are preserved.

Author: **Shinichi Nagata**, Independent Researcher, Kanagawa, Japan. See [Author's Note](AUTHORS_NOTE.md), [license](LICENSE), and [optional tools](notes/tools.md). Contact: **siriusa.paper@gmail.com** · [DecisionOS on X](https://x.com/DecisionOS).
