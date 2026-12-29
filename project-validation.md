# Is this worth building?

## Evidence

| Source | What it shows |
|---|---|
| [n8n feature request, January 2025](https://community.n8n.io/t/viewing-which-nodes-have-changed-between-workflow-saves/70890) | A developer asked to see changed nodes and connections for review and troubleshooting. |
| [n8n visual diff tool, March 2026](https://community.n8n.io/t/i-built-a-free-visual-diff-tool-for-n8n-workflows/283288) | A developer built a comparison tool for their team's reviews because generated metadata obscured actual changes. A solution already exists on this platform. |
| [SAP Cloud Integration iFlow comparison](https://community.sap.com/t5/technology-blog-posts-by-sap/sap-cloud-integration-ci-cpi-automated-iflow-comparison-and-summarization/ba-p/14289057) | A developer describes a tool for reviewing changes in integration flows. This is SAP Integration Suite, not SBPA. |
| [CPIOps](https://community.sap.com/t5/technology-blog-posts-by-members/cpiops-quality-checks-and-git-integration-for-all-your-iflows/bc-p/14454802) | Another existing approach to quality checks and Git-based review of integration flows. |
| [Microsoft cloud flow version history](https://learn.microsoft.com/de-de/power-automate/drafts-versioning) | The documentation says direct version comparison is unavailable; users can open versions separately. This applies to solution-aware cloud flows, not desktop flows. |
| [SBPA export documentation](https://help.sap.com/docs/build-process-automation/sap-build-process-automation/export-project) and [release documentation](https://help.sap.com/docs/build-process-automation/sap-build-process-automation/releasing-project) | SAP supports exporting projects and managing releases. Check what its existing tools already show before building a comparator. |

Research reviewed December 2026. The SAP Community integration articles were available as indexed excerpts, not fully inspected pages. The evidence supports a workflow review problem across platforms, not an unsolved SBPA-specific problem or a new research contribution.

SBPA Destination setup is also a [reported issue](https://community.sap.com/t5/technology-q-a/unable-to-see-destinations-for-bpa-deployment/qaq-p/13913933), but the accepted solution involves live configuration. An offline comparison tool cannot diagnose the target environment.

## First experiment — before writing the tool

Use the [SAP sample project folder](https://github.com/SAP-samples/process-automation-enablement/tree/main/Project) referenced in [SAP's BPMN import tutorial](https://community.sap.com/t5/technology-blog-posts-by-sap/import-bpmn-and-generate-executable-process-with-sap-build-process/ba-p/14071936), or create a small approval process in an authorised learning environment. The sample is documented but has not yet been downloaded or inspected for this project.

1. Export a small process as A. Record the observed file types and contents.
2. Export the same process again as A2, without editing it if possible.
3. Add one approval step and export as B. Then remove one step and export as C.
4. Compare A vs A2, A vs B and B vs C using ordinary file comparison.
5. Find the data that represents steps and their identity. Record whether unchanged steps retain stable identifiers and whether the added/removed steps can be identified reliably.

Do not assume the internal files are JSON, that IDs are disposable, or that different projects use the same structure. If exports are inaccessible, unreadable or cannot be compared reliably, pause before committing to SBPA.

## Test usefulness with people

Ask 3–5 automation developers, ideally including SBPA users:

- How do you currently review changes between workflow versions?
- Can you recall a change that was difficult to spot? What tools did you use?
- What does the platform already show you?

Once a prototype exists, give participants two permitted sample versions and ask them to identify step changes using their existing method and then the report (use different but comparable pairs and vary the order). Record correct and missed changes, incorrect findings and review time, plus what they would actually use. Avoid collecting confidential workflows.

## Decision

- [ ] Real SBPA exports reveal identifiable process steps.
- [ ] An unchanged re-export does not create false added/removed steps.
- [ ] The controlled edit produces the expected report.
- [ ] A potential SBPA user confirms a real review task and agrees to try it.

If the technical experiment fails, consider a single publicly documented workflow format as an alternative, not a simultaneous second platform. If the task is already solved adequately by existing tools, reconsider the project. Do not claim demand or novelty until supported by evidence.
