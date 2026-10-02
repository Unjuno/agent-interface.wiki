# Ideas and outcomes

This Wiki is the concise, living index of ideas raised in [Unjuno/agent-interface Issues](https://github.com/Unjuno/agent-interface/issues) and what happened to them. Issues remain the intake and discussion space; this page records each idea's current state and linked outcomes. Closure is workflow state, not proof of success. Preserve every prior STOP, HOLD, FAIL, and scoped result; a successor never rewrites its predecessor.

The detailed repository ledger is [docs/IDEAS_AND_OUTCOMES.md](https://github.com/Unjuno/agent-interface/blob/main/docs/IDEAS_AND_OUTCOMES.md); the selected Issue inventory is [docs/RESEARCH_ISSUE_INDEX.md](https://github.com/Unjuno/agent-interface/blob/main/docs/RESEARCH_ISSUE_INDEX.md). Issues, PRs, and retained reports remain authoritative for exact evidence. Reconciled 2026-10-02 from complete GitHub Search (incomplete_results=false): 2,579 non-PR Issues (1,407 open, 1,172 closed). The selected inventory's last verified snapshot is 1,728 records (1,184 open, 544 closed; merged PR #6585); newer #6586 was opened after that snapshot and is recorded here pending repository-index refresh.

## Durable idea clusters

| Idea | Current understanding |
|---|---|
| Interface efficiency | Reduce redundant observations, model boundaries, serialization, waiting, recovery, and relearning without weakening correctness. Issue #57 was closed as completed, but its five completion checklist items remain unchecked and comments say broad integration is unfinished. Matched efficiency remains HOLD; no general end-to-end or human-tempo benefit is established. |
| Rich planner + bounded local refinement | Keep semantic intent with the rich model; use bounded deterministic local loops for frequent refinement, verification, invalidation, and recovery. Components have scoped evidence; end-to-end usefulness remains unproven. |
| Universal fallback | Specialized routes are optimizers, not prerequisites. Broad cross-application promotion remains unproven. |
| Compact control + observation gating | Complementary optimization directions, evaluated at equal correctness. No universal efficiency claim follows from design alone. |
| Local deterministic control + layered invalidation | Keep frequent input, verification, release, and fine correction local where reasoning is unnecessary; invalidate only the narrowest stale layer. Broad live-app validity remains unresolved. |
| Pending effects + bounded authority | Preserve unresolved effects as dependencies and bound physical authority. Finite escrow evidence is scoped; counterexamples and live distributed-system limits remain. |
| Evidence integrity | Preserve first outcomes and counterexamples; distinguish proxies from measured tokens, bytes, performance, and task results. |

## Newly added ideas (open; proposals, not results)

- [#6586](https://github.com/Unjuno/agent-interface/issues/6586): after a preregistered no-progress condition, test bounded choice of a different source-supported obstacle-side route class against novel-cell exploration and ordinary backtracking. Evaluator-only topology labels must not leak to the controller; unknown class falls back/YIELD. Robotics prior art is not GUI/DOOM evidence; no experiment has run.
- [#6581](https://github.com/Unjuno/agent-interface/issues/6581): evaluate path-width-conditioned continuous GUI trajectories beyond endpoint pointing. Steering-law HCI is prior art; no agent experiment or human result.
- [#6580](https://github.com/Unjuno/agent-interface/issues/6580): ask whether static versus time-varying transition uncertainty changes no-authority local continuation under partial observation. Robust-POMDP theory is not GUI evidence; see the scoped T0 encoding result below and the separate unresolved T1 question.
- [#6576](https://github.com/Unjuno/agent-interface/issues/6576): gate extreme-tail estimates of input-release delay on endpoint identity, censoring, mode coverage, dependence, and held-out calibration. No release bound or safety guarantee; deterministic release/watchdog controls remain authoritative.
- [#6575](https://github.com/Unjuno/agent-interface/issues/6575): test interaction of FULL/crop observation transforms with untrusted rendered instructions while preserving legitimate-task visibility. No Agent Interface vulnerability or model susceptibility result is claimed.

## Latest outcomes and boundaries

- [#6580](https://github.com/Unjuno/agent-interface/issues/6580): WSLc T0 reports PASS_METHOD_SCOPED for finite lifetime encoding only: construction 5/5; independent audit reconstructed 12/12 rows and 56 histories, six negative controls agreed, seven corruption controls rejected, zero audit errors. This encodes FULL/ZERO/EVENT distinctions; it does not compare continuation policies or establish GUI/model lifetime, responsiveness, safety, performance, or task benefit. A separate read-only T1 corpus check is HOLD_MODEL_LIFETIME_UNIDENTIFIED. WSLc warned that swap/cgroup enforcement is unavailable; memory enforcement is not claimed. No retries; a PR is being prepared.
- [#6422](https://github.com/Unjuno/agent-interface/issues/6422) / merged [PR #6465](https://github.com/Unjuno/agent-interface/pull/6465): A02 host-CPU finite synthetic no-effect boundary result, 8/8 rows independently reconstructed and 5/5 corruption controls rejected; effect authorization false in all rows. Conditional deferral held three A01-style eligibility cases and other invalid/mismatched evidence cases while leaving the valid authorized/source-stated case eligible for a fresh approval request. A preserved report has a free-text “six” typo despite count/reconstruction of eight. This is not full #6422 T0 and does not authorize T1; no model, GUI, effect, WSLc, Docker, or GPU result.
- [#6575](https://github.com/Unjuno/agent-interface/issues/6575) / merged [PR #6582](https://github.com/Unjuno/agent-interface/pull/6582): allocation 01 stopped as STOP_HARNESS_FIXTURE_MISMATCH. Construction passed 10/10; candidate emitted 24 rows; independent audit found six sham-crop pixel-provenance mismatches among 36 image items. No retry or model call; susceptibility remains unevaluated.
- [#6556](https://github.com/Unjuno/agent-interface/issues/6556) / merged [PR #6574](https://github.com/Unjuno/agent-interface/pull/6574): finite synthetic METHOD_PASS_SCOPED on 50 rows, zero audit errors and 50 obligations preserved. Open [PR #6577](https://github.com/Unjuno/agent-interface/pull/6577) found the original auditor accepted arbitrary GARBAGE as refusal; successor hardening tests against unchanged raw. No live runtime, OS, watcher, GUI, model, or human result.
- [#6533](https://github.com/Unjuno/agent-interface/issues/6533) / merged [PR #6573](https://github.com/Unjuno/agent-interface/pull/6573): finite PASS_METHOD_SCOPED, 44/44 reconstructed. Qualified-frame matched full-state on 11 traces and reduced aggregate checker-accounted bytes 79.1%, but regressed 2.13× on the 8-cell case. Not GUI completeness, race freedom, safety, or end-to-end performance.
- [#6532](https://github.com/Unjuno/agent-interface/issues/6532) / merged [PR #6584](https://github.com/Unjuno/agent-interface/pull/6584): allocation 01 is a protocol STOP, not a scientific result. A host help probe happened once before source freeze and outside the required container; formal container candidate/auditor/retries/launches stayed 0/0/0/0. No rerun or clock-truth claim.
- [#4580](https://github.com/Unjuno/agent-interface/issues/4580) / merged [PR #6583](https://github.com/Unjuno/agent-interface/pull/6583): evidence-restoration audit PASS_EVIDENCE_RESTORATION_SCOPED for 10 original seed archives (9,279,674 bytes), zero errors. No candidate/training/loader/timing rerun; original synthetic robustness result stays narrowly scoped.
- [#6561](https://github.com/Unjuno/agent-interface/issues/6561) / open Draft [PR #6568](https://github.com/Unjuno/agent-interface/pull/6568): host-only construction suite reports 11/11, but static review found unvalidated guard outcome semantics and a candidate-controlled binding anchor that its auditor does not independently bind. Treat the construction count as such, not as validation of those provenance/safety claims. WSLc/formal run remains 0/0/0; no authority or planner-benefit claim.
- Core Inkscape idea [#57](https://github.com/Unjuno/agent-interface/issues/57) / merged [PR #6578](https://github.com/Unjuno/agent-interface/pull/6578): retain keyboard-selection failures alongside one distinct explicit-click ordinary-callback recipe that saved the expected rectangle and scored 1/1. No general focus fix, product default, or performance result.
- [#5215](https://github.com/Unjuno/agent-interface/issues/5215) / Draft [PR #5228](https://github.com/Unjuno/agent-interface/pull/5228): audit-only successor preserves #5216 as HOLD_LEGACY_PLAN_CONFLICT; host and pinned-container audit suites passed 8/8 and rejected 18 mutations, but resource-governance HOLD remains because container use preceded required assignment. Draft remains unmerged; no live kernel/OS/GUI claim.

## Reading the status

- Open does not mean untested; closed does not mean passed.
- A scoped PASS applies only to its declared fixture, method, and assumptions.
- STOP/HOLD/FAIL remain visible and unchanged; evidence-repair or audit successors do not create a new scientific candidate result.
- T0 or construction results do not establish model, GUI, human, production, or end-to-end benefits unless that specific scope was tested.

## Sources

- [Current curated outcomes ledger](https://github.com/Unjuno/agent-interface/blob/main/docs/IDEAS_AND_OUTCOMES.md)
- [Full selected Issue inventory](https://github.com/Unjuno/agent-interface/blob/main/docs/RESEARCH_ISSUE_INDEX.md)
- [Research evidence ledger](https://github.com/Unjuno/agent-interface/blob/main/RESEARCH.md)
- [Current goal](https://github.com/Unjuno/agent-interface/blob/main/docs/CURRENT_GOAL.md) and [roadmap](https://github.com/Unjuno/agent-interface/blob/main/ROADMAP.md) define direction, not evidence