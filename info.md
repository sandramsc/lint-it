# Design and engineering notes

## Planned design

```text
Exported project
    -> Archive reader
    -> SBPA-specific parser
    -> List of dependencies
    -> Terminal / JSON report
```

The archive reader lists files and reads selected entries without extracting them to disk. The parser recognises only structures observed in real exports. The report lists each identified declaration, its type and evidence (file and field location), plus anything that could not be inspected.

Proposed modules, to be created as needed: cli.py, archive.py, parser.py, models.py and report.py. Start with one script; split it when the responsibilities become clear.

Do not delete generated IDs or reorder lists unless experiments show it is safe. IDs can connect workflow components and list order can affect execution.

## Security requirements

- Treat exports as untrusted. Do not execute their contents or make network requests.
- Limit input size, entry count, decompressed bytes, nesting and parsing depth. Use small initial limits and document them; the SAP import limit is not a safe decompression limit.
- Reject ambiguous paths, duplicate names and unsupported entries. Report incomplete analysis separately from a complete scan with no findings.
- Do not print raw credentials or complete payloads. Do not attempt to rebuild a secret scanner.
- Use only controlled fixtures when testing malformed inputs.

## Decisions

| Decision | Reason |
|---|---|
| Python and a local CLI | Learn programming and file processing without adding servers or databases. |
| Destination declarations first | One concrete task to verify before broadening the tool. |
| Preserve unknowns | Offline analysis cannot establish live configuration or deployment safety. |
| Defer comparison | Reliable extraction must come before meaningful comparison. |

## Journal

Add an entry whenever an experiment, failure or design choice changes the project.

```text
Date:
Question or task:
What I tried:
What I observed (with permitted evidence):
What I learned:
Decision / next step:
```

Future questions, only after the first version works: Can dependency changes be compared reliably? Can workflow steps and their relationships be extracted? Which checks could detect meaningful changes without executing the workflow?
