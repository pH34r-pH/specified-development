# Specified Development architecture and first use

**Can a feature have a valid specification, a case for every requirement and a known bug?** Yes. Try the included Tally project. You can inspect its records and run the checks without adopting the kit in another repository.

## Trace a requirement through the system

Start at [Tally's feature page](../tests/fixtures/onboarding/tally/spec/features/tally/index.md). Requirement `TAL-FR-002` says that adding a negative amount raises `ValueError` and leaves the total unchanged. A reviewer chose the intended behavior even though the existing code accepts negative inputs.

```mermaid
flowchart TD
    Sources["Existing behavior and owner decisions"] -->|initial review| Spec["Accepted requirements"]
    Spec --> Plan["Implementation plan"]
    Spec --> Tests["Independent test contract"]
    Plan --> Tasks["Implementation tasks"]
    Tests --> Tasks
    Tasks --> Code["Implementation"]
    Tests --> Run["Independent test run"]
    Code --> Run
    Run --> Evidence["Outcomes at one revision"]
    Spec --> Gap["Requirement status and gaps"]
    Evidence --> Gap
    Gap -->|affected work| Tasks
```

The diagram follows one feature. The specification owns observable behavior. The plan selects a way to implement it. Tests take their expected results directly from the specification. A separate test runner supplies observed outcomes. The gap report shows which requirements still need work.

| Question | Tally record | Answer |
| --- | --- | --- |
| What must callers be able to rely on? | [Plan](../tests/fixtures/onboarding/tally/build/tally/plan.md) | `Tally.add` returns the new total or raises for a negative amount. |
| How can a test distinguish the two behaviors? | [Independent case TAL-002](../tests/fixtures/onboarding/tally/build/tally/tests.md) | Add 4, then −1. The second call must raise and leave the total at 4. |
| What does the existing code do? | [Implementation](../tests/fixtures/onboarding/tally/src/tally.py) | It adds the amount and decreases the total to 3. |
| How did the reviewer record the mismatch? | [Onboarding record](../tests/fixtures/onboarding/tally/onboarding.json) | `specify-intended` keeps the requirement and records a gap. |

## Run the example locally

Use CPython 3.12 in an activated virtual environment and a POSIX shell from the repository root. Install the authoring dependencies from the [development pins](../requirements-dev.in). The checks run offline once those packages are available.

```sh
python -m pip install PyYAML==6.0.4 jsonschema==4.26.0 markdown-it-py==4.3.0
fixture=tests/fixtures/onboarding/tally
python -m tools.layout --root "$fixture"
python -m tools.onboarding "$fixture/onboarding.json" --root "$fixture"
```

Both commands should exit 0. The [layout check](../tools/layout.py) finds four requirements, two cases and `untested: []`. Every requirement has a case. The [onboarding check](../tools/onboarding.py) reports the two declared gaps, `tally#TAL-FR-002` and `tally#TAL-SC-001`. The second is the success criterion that all cases pass. Supplying `--results` would also check the declared gaps against baseline outcomes.

Run the [independent cases](../tests/fixtures/onboarding/tally/tests/test_tally.py) separately in the same shell.

```sh
PYTHONPATH="$fixture/src" python -m unittest discover -s "$fixture/tests" -v
```

**One failure is expected.** `TAL-001` passes. `TAL-002` reports `ValueError not raised` and the process exits 1. This is the known defect. An import error means the test never reached the behavior. Check that `fixture` still points to the Tally directory and that the repository root is your working directory.

## Read a real change report

The [archive read policy pilot](../docs/evidence/brownfield-pilot-experiment-compiler/README.md) used an isolated copy of [Experiment Compiler](https://github.com/pH34r-pH/experiment-compiler). Its retained records are enough to recompute the final report locally. No checkout of that project is needed.

```sh
pilot=docs/evidence/brownfield-pilot-experiment-compiler/artifacts
python -m tools.gaps "$pilot/evidence.json" --root "$pilot"
```

Compare the JSON with [status-after-change.json](../docs/evidence/brownfield-pilot-experiment-compiler/artifacts/status-after-change.json). All 11 requirements are `satisfied` and `gaps` is empty. To see the intermediate state, open [status-spec-change.json](../docs/evidence/brownfield-pilot-experiment-compiler/artifacts/status-spec-change.json). Adding `ARP-FR-010` created an untested requirement. Three revised requirements had stale evidence.

The [gap tool](../tools/gaps.py) joins requirement hashes, case references and recorded results at the supplied revision. Use `--previous` with an earlier report to identify changed requirements and affected cases, tasks and plan sections. Exit 0 means it produced a report. Inspect `gaps` to decide what remains open.

## Apply it to your project

1. Choose one bounded feature and follow the [adoption kit](README.md#install-from-a-pinned-revision) using one reviewed commit for the templates, tools and CI. Leave other areas explicitly outside the initial scope.
2. Use the [onboarding checklist](ONBOARDING.md) to document caller-visible behavior, list actual names in the plan's public interface and record reviewer decisions. Keep `build/<feature>/plan.md` and `tests.md` tracked. A broad `build/` ignore rule triggers `LAYOUT_RECORDS_IGNORED`. The kit shows the narrower rule.
3. After acceptance, start behavior changes in the [living specification](../spec/usage/lifecycle.md#living-specification). Refresh affected plans and tests, run the independent cases and compare reports for the new revision. The [command reference](../docs/tooling.md) maps module names to installed commands.

For a working CI example, [Knowledge](https://github.com/pH34r-pH/knowledge/blob/main/.github/workflows/documentation-quality.yml) installs the tools from a pinned revision. It validates an [accepted adapter record](https://github.com/pH34r-pH/knowledge/blob/main/onboarding.json) and a [candidate claim review record](https://github.com/pH34r-pH/knowledge/blob/main/onboarding-claim-review.json) separately. An onboarding decision covers only its named area.

The [delivery review](../REVIEW.md#delivery-status) separates available validators from the planned Spec Kit distribution. The [bundle validator](../docs/bundle-validation.md) checks the structure and identity of supplied task bundles. Task acceptance, adoption in another repository and release of the packaged distribution each require separate evidence.
