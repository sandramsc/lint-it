# lint-it

See what changed between two versions of an automation before deploying it.

**Status:** Planning and feasibility testing. No working tool yet.

## The problem

Low-code developers can export their workflows as files, but ordinary file comparison may mix actual workflow changes with generated metadata. Reviewing a change can then mean reading large files or opening both versions manually.

Developers have reported this problem in n8n and SAP Integration Suite. SAP Build Process Automation (SBPA) is the intended first platform, but demand for this exact tool and the readability of its exports still need to be tested.

## First version

A local Python command-line tool that compares two exports of the same workflow and reports added or removed process steps. It will recognise only the export structure verified during the first experiment.

Example of the intended result, not actual output:

```text
$ lint-it diff before.mtar after.mtar
+ Added step: Manager approval
- Removed step: Manual review
```

A successful comparison does not prove that the workflow behaves correctly or is safe to deploy. Changes outside the supported fields may not be detected.

Start with step comparison. Connections, changed settings and Destination references can come later if users need them. No web server, AI, database, SAP connection or security scanner is planned for v0.1.

## Start here

1. [Problem evidence and first experiment](project-validation.md)
2. [Build roadmap](docs/roadmap.md)
3. [Learning resources](docs/resources.md)
4. [Design and engineering notes](info.md)

This is an independent computer science learning project. Use personal or authorised learning environments, synthetic data and permitted exports. Do not commit credentials, employer or client material.
