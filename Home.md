# Ideas and outcomes

This Wiki is the concise, living index of ideas raised in [Unjuno/agent-interface Issues](https://github.com/Unjuno/agent-interface/issues) and what happened to them. Issues remain the intake and discussion space; this page records each idea's current state and linked outcomes. Closure is workflow state, not proof of success. Preserve every prior STOP, HOLD, FAIL, and scoped result; a successor never rewrites its predecessor.

The detailed repository ledger is [docs/IDEAS_AND_OUTCOMES.md](https://github.com/Unjuno/agent-interface/blob/main/docs/IDEAS_AND_OUTCOMES.md); the selected Issue inventory is [docs/RESEARCH_ISSUE_INDEX.md](https://github.com/Unjuno/agent-interface/blob/main/docs/RESEARCH_ISSUE_INDEX.md). Issues, PRs, and retained reports remain authoritative for exact evidence. Last reconciled: 2026-10-02 (Asia/Tokyo), from all 6,584 GitHub issue-collection records (2,578 non-PR Issues: 1,405 open, 1,173 closed). The selected inventory contains 1,728 records (1,184 open, 544 closed).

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

- [#6581](https://github.com/Unjuno/agent-interface/issues/6581): evaluate path-width-conditioned continuous GUI trajectories beyond endpoint pointing. Steering-law HCI is prior art; no agent experiment, human result, or runtime authority is claimed.
- [#6580](https://github.com/Unjuno/agent-interface/issues/6580): test whether static versus time-varying transition uncertainty changes no-authority local continuation under partial observation. Robust-POMDP theory is not GUI evidence; no experiment or safety proof is claimed.
- [#6576](https://github.com/Unjuno/agent-interface/issues/6576): gate extreme-tail estimates of input-release delay on endpoint identity, censoring, mode coverage, dependence, and held-out calibration. No release bound or safety guarantee; deterministic release/watchdog controls remain authoritative.
- [#6575](https://github.com/Unjuno/agent-interface/issues/6575): test interaction of FULL/crop observation transforms with untrusted rendered instructions while preserving legitimate-task visibility. No Agent Interface vulnerability or model susceptibility result is claimed.

## Latest outcomes and boundaries

- [#6575](https://github.com/Unjuno/agent-interface/issues/6575) / merged [PR #6582](https://github.com/Unjuno/agent-interface/pull/6582): allocation 01 stopped as STOP_HARNESS_FIXTURE_MISMATCH. Construction passed 10/10; candidate emitted 24 rows; independent audit found six sham-crop pixel-provenance mismatches among 36 image items. No retry or model call; susceptibility remains unevaluated. A separate unassigned preparation branch is not evidence.
- [#6556](https://github.com/Unjuno/agent-interface/issues/6556) / merged [PR #6574](https://github.com/Unjuno/agent-interface/pull/6574): finite synthetic METHOD_PASS_SCOPED on 50 rows, zero audit errors and 50 obligations preserved; standard durable instance/event-ID sufficed with preserved routing but admitted stipulated provenance-loss/rebinding cases. Open [PR #6577](https://github.com/Unjuno/agent-interface/pull/6577) found the original auditor accepted arbitrary GARBAGE as refusal; successor hardening rejects five corruptions against unchanged raw. No live runtime, OS, watcher, GUI, model, or human result.
- [#6533](https://github.com/Unjuno/agent-interface/issues/6533) / merged [PR #6573](https://github.com/Unjuno/agent-interface/pull/6573): finite PASS_METHOD_SCOPED, 44/44 reconstructed. Qualified-frame matched full-state on 11 traces and reduced aggregate checker-accounted bytes 79.1%, but regressed 2.13× on the 8-cell case. Not GUI completeness, race freedom, safety, or end-to-end performance.
- [#6532](https://github.com/Unjuno/agent-interface/issues/6532) / merged [PR #6584](https://github.com/Unjuno/agent-interface/pull/6584): allocation 01 is a protocol STOP, not a scientific result. A host help probe happened once before source freeze and outside the required container; formal container candidate/auditor/retries/launches stayed 0/0/0/0. No rerun or clock-truth claim; future test needs a new allocation.
- [#4580](https://github.com/Unjuno/agent-interface/issues/4580) / merged [PR #6583](https://github.com/Unjuno/agent-interface/pull/6583): evidence-restoration audit PASS_EVIDENCE_RESTORATION_SCOPED for 10 original seed archives (9,279,674 bytes), 10 seeds audited, zero errors. No candidate/training/loader/timing rerun; original synthetic robustness result stays narrowly scoped.
- [#6561](https://github.com/Unjuno/agent-interface/issues/6561) / open [PR #6568](https://github.com/Unjuno/agent-interface/pull/6568): host-only construction hardening now passes 11/11 after red/green fixes for NaN source age, boolean health values, and oversized guard IDs. The earlier 8/8 remains historical. WSLc construction, separate-container audit, and formal candidate/auditor remain unrun (0/0/0); no authority or planner-benefit claim.
- Core Inkscape idea [#57](https://github.com/Unjuno/agent-interface/issues/57) / merged [PR #6578](https://github.com/Unjuno/agent-interface/pull/6578): preserve keyboard-selection failures alongside one distinct explicit-click ordinary-callback recipe that saved the expected rectangle and scored 1/1. No general focus fix, product default, or performance result.
- [#5215](https://github.com/Unjuno/agent-interface/issues/5215) / draft [PR #5228](https://github.com/Unjuno/agent-interface/pull/5228): audit-only successor preserves #5216 as HOLD_LEGACY_PLAN_CONFLICT; host and pinned-container audit suites passed 8/8 and rejected 18 mutations, but resource-governance HOLD remains because container use preceded required assignment. Draft remains unmerged; no live kernel/OS/GUI claim.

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