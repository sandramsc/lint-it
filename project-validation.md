# Project validation

## What is known?

| Observation | Evidence | What it means |
|---|---|---|
| SAP supports exporting business process projects as MTAR files and importing projects into another tenant. | [Export](https://help.sap.com/docs/build-process-automation/sap-build-process-automation/export-project), [Import](https://help.sap.com/docs/build-process-automation/sap-build-process-automation/importing-project) | Exports are a possible input. The internal format still needs inspection. |
| Destination setup can cause difficulties. | [Missing destinations during deployment](https://community.sap.com/t5/technology-q-a/unable-to-see-destinations-for-bpa-deployment/qaq-p/13913933), [Destination error](https://community.sap.com/t5/technology-q-a/build-process-automation-destination-error-irpa-core-error-destinationerror/qaq-p/12766594) | Actual reported difficulties; an archive inspector might not prevent them. |
| SAP supports assigning variables during deployment. | [Deploy a project](https://help.sap.com/docs/build-process-automation/sap-build-process-automation/deploy-project) | A variable name is not necessarily a target Destination name. |
| SAP supports versions and release notes; Cloud Transport Management supports transport. | [Release a project](https://help.sap.com/docs/build-process-automation/sap-build-process-automation/releasing-project), [Transport guide](https://community.sap.com/t5/technology-blog-posts-by-members/transporting-content-in-sap-build-process-automation/ba-p/13556499) | Compare against the actual existing workflow before building a replacement. |

SAP release notes dated 31 August 2026 describe direct Destination selection and runtime updates. [What's New](https://help.sap.com/whats-new/cf0cb2cb149647329b5d02aa96303f56?Component=SAP+Build+Process+Automation&locale=en-US). Check this in the learning environment rather than assuming every Action uses a variable.

Unknown: the archive file structure, how frequently engineers need this report, whether native or third-party tools already meet the need, and whether a noisy archive diff is a problem for SBPA. No novel research gap is claimed. Some community reports were available only as indexed excerpts; their complete root causes were not verified.

## First experiment: inspect real exports

Use a personal SAP trial or another authorised learning environment. Check access and export permissions first.

| Sample | Change | Look for |
|---|---|---|
| A | Form and approval only | Files and basic project structure |
| B | Export A again | Changes caused only by exporting |
| C | Add an API Action | Action representation |
| D | Configure a Destination variable | Declaration and references |
| E | Add a second variable | Multiple dependencies |
| F | Direct Destination name, if supported | How it differs from a variable |
| G | Change a target environment binding | Whether deployment values appear in exports |

Record each export version, file types, relevant locations, expected dependencies, actual observations and uncertainties. Redact sensitive values; do not share raw exports unless permitted. Synthetic archives can test the reader but cannot prove SAP compatibility.

## Ask 3–5 developers

- How did you prepare your last deployment?
- How did you identify required connections?
- What went wrong, if anything, and how did you fix it?
- What does SAP already show you? What is still manual?
- Would an offline inventory help? Can you try it on an authorised demonstration project?

Record anonymised observations, not employer/client information.

## Decide before investing months

- [ ] At least two authentic exports contain reliably identifiable declarations.
- [ ] A developer confirms a concrete review task that the report could improve.
- [ ] Existing SAP tools have been checked for that task.
- [ ] A small set of expected results can be verified manually.
- [ ] A potential user agrees to test the prototype.

If extraction is unreliable or the existing process is already sufficient, stop or revise the scope. Do not build more features to compensate for an unvalidated problem.
