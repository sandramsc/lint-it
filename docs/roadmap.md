# Build roadmap

Start with the validation experiment. The timeline is flexible; move on when you can explain the result, not simply when a month ends.

| Stage | Learn | Build or investigate | Done when |
|---|---|---|---|
| 1 — Foundations (weeks 1–4) | Python strings, lists, dictionaries, functions, files, Git | Read a small JSON file and list its keys and values | You can write, run and explain it without copying a solution |
| 2 — SAP experiment (month 2) | Processes, API Actions, Destinations, exports | Controlled exports in project-validation.md | You can locate supported declarations and know what is not visible |
| 3 — Prototype (month 3) | zipfile, exceptions, argparse, pytest | List archive entries and extract one verified declaration | A known input produces the expected result; an invalid input fails cleanly |
| 4 — Report (month 4) | Data modelling, sets, JSON | Report all supported declarations, evidence and unknowns | Output agrees with manually verified sample expectations |
| 5 — Security (month 5) | Trust boundaries, resource limits, secure logging | Add bounded reading, rejection paths and tests | Invalid or oversized inputs are rejected without misleading output |
| 6 — Release (month 6) | Packaging, README examples, CI | Installable CLI and automated offline tests | Another person can install and run it using the README |
| 7 — User testing (months 7–8) | Feedback, measurement, technical writing | Test with 3–5 developers and revise | Feedback and limitations are documented |

## Tests to write

- A small valid archive and a file that is not an archive.
- Missing/invalid supported declarations and duplicate names.
- A supported project with no dependencies versus an unsupported project.
- A truncated archive and an entry that exceeds configured limits.
- A fixture with a fake secret: the secret must not appear in reports or error messages.
- Repeated runs on the same input produce the same findings.

## Evaluate

Manually record the expected declarations independently of the parser. Count correct findings, incorrect findings and missed declarations; report unsupported content separately. Measure time and memory on representative files. Compare developers' preparation time and missed requirements using their usual tools versus using the report alongside them. A small test is useful feedback, not proof of industry-wide demand.

## Later, if the evidence supports it

Compare dependency lists between versions; then consider workflow structure and graph traversal as the degree introduces those topics. Do not add a database, web dashboard or AI unless there is a specific user need.
