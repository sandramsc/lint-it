# Resources

Read when you reach the relevant task. Do not complete every course before starting.

## 1. Learn SAP and inspect exports

- [Developing with SAP Build Process Automation](https://learning.sap.com/courses/developing-with-sap-build-process-automation) — build a simple process.
- [Importing and exporting projects](https://learning.sap.com/courses/developing-with-sap-build-process-automation/importing-and-exporting-sap-build-process-automation-projects_e1768046-fbfc-4808-a092-4ffb10abdb85) — perform the export experiment.
- [SAP sample project folder](https://github.com/SAP-samples/process-automation-enablement/tree/main/Project) — documented sample; availability and contents not yet verified.

## 2. Learn Python by building

- [Python tutorial](https://docs.python.org/3/tutorial/) — functions, dictionaries, sets, files and exceptions.
- [Pro Git](https://git-scm.com/book/en/v2) — commits, branches and changes.
- [zipfile](https://docs.python.org/3/library/zipfile.html), [json](https://docs.python.org/3/library/json.html), [ElementTree](https://docs.python.org/3/library/xml.etree.elementtree.html) — use only the readers needed for the observed format; do not assume JSON or XML.
- [argparse](https://docs.python.org/3/library/argparse.html) and [pytest](https://docs.pytest.org/) — build the command and write tests.

## 3. Learn from existing workflow tools

- [bpmn-js-differ](https://github.com/bpmn-io/bpmn-js-differ) — comparison of BPMN diagrams, including layout versus model edits.
- [flowdiff](https://github.com/akojif/flowdiff) — n8n workflow comparisons.
- [Problem evidence](../project-validation.md) — developer reports and other competing approaches.

These are references, not proof of an unmet market need. Understand their scope; do not copy source code without checking its licence.

## 4. Security and release

- [OWASP Input Validation](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) and [Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — untrusted archives and safe output. Apply your TryHackMe security learning to controlled local tests.
- [Python packaging tutorial](https://packaging.python.org/en/latest/tutorials/packaging-projects/) — make the tool installable.
- [GitHub Actions quickstart](https://docs.github.com/en/actions/get-started/quickstart) — automate offline tests.

## Read later

- [BPMNDiffViz (2014)](https://research.tue.nl/en/publications/bpmndiffviz-a-tool-for-bpmn-models-comparison/) — existing academic work on comparing process models.
- [Analyzing business process management capabilities of low-code development platforms](https://doi.org/10.1002/spe.3177) — BPMN as a reference for comparing platforms.
- [What's Wrong With Low-Code Development Platforms?](https://doi.org/10.1109/TR.2023.3295009) — empirical study of bugs in low-code platforms, not proof of an SBPA-specific gap.

Read the academic work after the first experiment, when there is a concrete technical question to investigate.
