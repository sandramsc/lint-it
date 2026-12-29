# sbpa-lint

**Status: planning and feasibility testing. No working tool yet.**

A planned Python command-line tool that reads exported SAP Build Process Automation (SBPA) projects locally and lists the connections a developer needs to review before deploying a project in another environment.

## Why build it?

SAP developers can use Destinations to connect workflows to external systems. These connections may need different configuration in development, test and production environments. The goal is to find out whether an offline report can make that preparation easier.

SAP already offers tools for deployment and transport. This project will not replace them. Whether a separate inspector saves developers time is still to be tested.

## First version

- Read one verified SBPA business process export format (.mtar).
- Find supported Destination declarations and show where they occur.
- Print a short report for the developer, with JSON output for later automation.
- Clearly identify unsupported content and incomplete analysis.

An offline report cannot confirm that a target system is reachable, correctly configured or safe for deployment.

Planned command (not implemented):

```bash
sbpa-lint scan project.mtar
```

Later, if useful, compare the declared connections in two exported versions. Full workflow comparison and security analysis are not part of the first release.

## Start here

1. [Project validation](project-validation.md) — check that this is possible and useful.
2. [Build roadmap](docs/roadmap.md) — learn and implement one step at a time.
3. [Resources](docs/resources.md) — read only what the current task requires.
4. [Design and engineering notes](info.md) — how the tool will work and record decisions.

This is an independent learning project. Use personal or authorised learning environments, synthetic data and permitted exports only. Do not commit credentials, client material or employer artifacts.
