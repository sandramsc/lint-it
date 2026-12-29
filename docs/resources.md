# Reading list

Read the resources for the current stage. There is no need to finish every course before starting an exercise.

## Stage 1 — Python and Git

- [Python tutorial](https://docs.python.org/3/tutorial/) — functions, dictionaries, files, exceptions.
- [Pro Git](https://git-scm.com/book/en/v2) — commits, branches and reviewing differences.
- [Missing Semester](https://missing.csail.mit.edu/) — terminal and debugging basics.

## Stage 2 — SAP

- [Subscribe to SAP Build Process Automation](https://developers.sap.com/tutorials/spa-subscribe-booster.html) — check trial access and conditions.
- [Developing with SAP Build Process Automation](https://learning.sap.com/courses/developing-with-sap-build-process-automation) — complete relevant process, Action and deployment lessons.
- [Importing and exporting projects](https://learning.sap.com/courses/developing-with-sap-build-process-automation/importing-and-exporting-sap-build-process-automation-projects_e1768046-fbfc-4808-a092-4ffb10abdb85) — perform the feasibility experiment.
- [Manage Destinations](https://help.sap.com/docs/build-service/build-service-guide/manage-destinations) — understand the existing configuration screens.

## Stages 3–6 — Implementation and security

- [zipfile](https://docs.python.org/3/library/zipfile.html), [json](https://docs.python.org/3/library/json.html), [argparse](https://docs.python.org/3/library/argparse.html) — read as needed when implementing.
- [pytest](https://docs.pytest.org/) — write tests before adding features.
- [Python packaging tutorial](https://packaging.python.org/en/latest/tutorials/packaging-projects/) — make the tool installable.
- [OWASP Input Validation](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) and [Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — safe input and reporting. Apply related TryHackMe security lessons to local fixtures.

## Existing tools to review

| Tool | What to learn |
|---|---|
| [OWASP ABAP Code Scanner](https://github.com/OWASP/abap-code-scanner) | SAP-specific offline analysis; its focus is ABAP source, not SBPA workflows. |
| [bpmnlint](https://github.com/bpmn-io/bpmnlint) | Workflow checks on BPMN diagrams. |
| [bpmn-js-differ](https://github.com/bpmn-io/bpmn-js-differ) | Separates layout changes from model changes. |
| [flowdiff](https://github.com/akojif/flowdiff) | Readable version comparisons for n8n workflows. |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | Existing secret scanning; verify archive compatibility before using. |
| [Microsoft Solution Checker](https://learn.microsoft.com/en-us/powerapps/maker/common-data-service/use-powerapps-checker) | Platform-specific checks and the limits of offline analysis. |

No equivalent public SBPA-specific dependency inspector was identified in the initial search. That is not proof that none exists.

## Read later — if moving toward workflow comparisons

- [BPMNDiffViz (2014)](https://research.tue.nl/en/publications/bpmndiffviz-a-tool-for-bpmn-models-comparison/) — graph-based process comparisons already exist.
- [Analyzing business process management capabilities of low-code development platforms](https://doi.org/10.1002/spe.3177) — BPMN as a reference for comparing platforms.
- [What's Wrong With Low-Code Development Platforms?](https://doi.org/10.1109/TR.2023.3295009) — empirical study of bugs in four low-code platforms, not evidence about SAP specifically.

These are background reading, not prerequisites for version 0.1.
