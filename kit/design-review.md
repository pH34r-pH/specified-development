# From a feature idea to a reviewable implementation

Keep the cost proportional to the change. A new field may need one example and one row of design notes. A stateful operation with interacting callers needs a worked trace. Use the same review whether a person or an agent drafts the records.

## 1. Settle what users can observe

Ask the owner for a smallest useful outcome, a failure they would reject and the neighboring behavior to preserve. Write those as present-tense scenarios in the feature page. Name the actor, initial state, units, ordering and tie rules, mutation policy, output shape and failure effects where relevant. Give requirements stable IDs. Ask for a decision if two plausible implementations disagree about an observable result.

## 2. Work through one case by hand

After behavior review, map each changed requirement to a plan decision, a case and an implementation task. Walk the data from producer to consumer. Record exact signatures, state representation and ownership, ordered updates, conditional versus unconditional actions, and an invariant after each iteration. For transitions, cover each state/event pair and describe rejected inputs. If the invariant cannot hold, revise the design before assigning work.

For example, a calendar reports maximal free half-open intervals in a window. Busy intervals arrive sorted and clipped. The output excludes empty gaps. The plan can scan once with a cursor that never retreats.

| Input in window [0,8) | Cursor before | Emit | Cursor after |
| --- | --- | --- | --- |
| [0,4) | 0 | nothing | 4 |
| [1,2) | 4 | nothing | 4 |
| [6,7) | 4 | [4,6) | 7 |
| End of input | 7 | [7,8) | 8 |

Only emission depends on a positive gap. Every interval advances the cursor to the greater of its old value and the interval end. A reviewer can now spot two mistakes, updating only after emission and moving backwards on nested intervals.

## 3. Author independent checks before implementation

Derive expected outcomes from the accepted behavior. Partition inputs by where the answer changes. Include empty, boundary, tied and invalid values as applicable. Choose a public example that distinguishes two plausible readings. Reserve a different case for independent verification. Test a producer directly on the input used by a downstream integration case so that a failure can be localized.

In the calendar example, give the worker the trace above. Independently check touching intervals covering the whole window, a busy interval nested at the end, and an empty window where allowed. A passing example alone establishes only that observation. Keep existing regression and integration checks.

## 4. Hand off and repair

For each task list its IDs, direct dependencies and signatures, editable location, public examples, invariant and checks. Confirm that the next worker can calculate the expected result without reading an unrelated file. Follow links backwards from every check to its requirement. Keep design notes in the plan and independent expectations in the test contract.

A supervisor can request a short plan before editing. Recheck the resulting candidate against every admitted case so far. On failure, identify the first directly failing producer, compare a concrete counterexample with the agreed invariant and retry within a declared budget. Revalidate retained work and rerun downstream tasks. Escalate ambiguous ownership, repeated failures and product decisions. Preserve each prior result. A new requirement or changed oracle needs fresh review.

The layout checker verifies structure and references. These design questions still require judgment. For a Python handoff, [Long Haul's optional design input](https://github.com/pH34r-pH/long-haul/blob/research/long-haul-inspection/docs/local-preparation.md) carries the reviewed steps and executable examples.

## Sources and further experiments

- [NASA SWE-052](https://swehb.nasa.gov/spaces/SWEHBVC/pages/50888903/SWE-052%2B-%2BBidirectional%2BTraceability) motivates checking links in both directions. [MIT Software Construction](https://www.ocw.mit.edu/ans7870/6/6.005/s16/classes/03-testing/) explains partitions and boundary cases.
- [CodePlan](https://arxiv.org/abs/2309.12499) explores dependency-aware planning. [AlphaCodium](https://arxiv.org/abs/2401.08500) and [Self-Debugging](https://arxiv.org/abs/2304.05128) motivate separating design, execution and revision. These are inspirations for the review process.
- [EvalPlus](https://arxiv.org/abs/2305.01210) motivates checking beyond visible examples. [Research on intrinsic self-correction](https://arxiv.org/abs/2310.01798) gives a reason to measure extra passes with external feedback.
- With more time, compare independent candidates under the same acceptance suite, then test inputs where they disagree. [Large Language Monkeys](https://arxiv.org/abs/2407.21787) examines repeated sampling and [S*](https://arxiv.org/abs/2502.14382) explores combining sampling with test-time selection. The owner still decides the correct output when the contract is incomplete.
