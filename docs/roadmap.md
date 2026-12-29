# Build roadmap

The goal is to build the tool yourself, understand every part and test it with real users within 3–8 months. The schedule is a guide, not a deadline.

| Stage | Learn | Build | Done when |
|---|---|---|---|
| 1 — First 1–2 weeks | SAP processes, export format, basic Git diff | [Controlled export experiment](../project-validation.md) | You know where actual step data lives or have decided to change format. |
| 2 — Weeks 3–6 | Python functions, files, dictionaries, sets, exceptions | Read a small local example and compare two step lists | You can independently explain and test the difference logic. |
| 3 — Months 2–3 | Archive reading, parsing, test cases | Extract verified step identities from two real exports and compare them | Added and removed steps match the manually recorded edits. |
| 4 — Months 3–4 | CLI arguments, input validation, testing | A local `lint-it diff` command and a readable report | A second person can run it on sample files. |
| 5 — Months 4–5 | Secure input handling, packaging, GitHub Actions | Enforce safe archive limits; installable tool; automated tests | Bad input fails safely and tests run offline. |
| 6 — Months 5–8 | User testing, debugging, writing | Test with 3–5 developers and fix what matters | Results, feedback and limitations are documented. |

## Essential tests

- The same workflow compared with itself returns no supported changes.
- A re-export without changes does not invent added or removed steps.
- A known addition and removal are reported correctly.
- Ambiguous identity, malformed data or unsupported formats produce an explicit error or incomplete result.
- Duplicate archive entries, invalid paths, and oversized input are rejected without extracting files to disk.
- A synthetic secret does not appear in reports or error messages.

Compare results against manually recorded edits and ordinary file diffs. The first release only covers supported step additions/removals; it cannot tell whether two workflows behave identically.

## After the first release

Consider connections/branches, modified settings or Destination references only if the experiment and feedback justify them. Graph algorithms, broader static analysis and other platforms are later learning opportunities, not commitments.
