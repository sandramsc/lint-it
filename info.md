# Design and engineering notes

## Planned design

```text
Before export + After export
       |
Read supported files safely
       |
Identify process steps
       |
Compare their identities
       |
Print changes and limitations
```

Start with one Python script. Split into reader, parser, comparison and report modules only when necessary.

The first version compares step additions and removals, not runtime behaviour. Use identifiers only after confirming that they remain stable across re-exports. If identity cannot be established, report the comparison as incomplete instead of guessing. Do not remove generated IDs or reorder lists just to reduce diff noise: they may represent connections or execution order.

## Safe input handling

- Treat exports as untrusted. Never execute workflow contents or send them to a server.
- Read selected entries without extracting archive paths to disk. Set limits on file size, entry count, decompressed bytes and nesting; enforce them during reads.
- Reject ambiguous paths, duplicate names and unsupported formats. Do not confuse an incomplete result with no changes.
- Do not print raw credentials or complete payloads. Limit and safely render names in terminal output.
- Test malformed inputs and fake secrets using synthetic files only.

## Decisions

| Decision | Why |
|---|---|
| Python and local CLI | Focus on programming, algorithms and testing rather than infrastructure. |
| SBPA first, pending experiment | Connect the project with SAP learning; verify the exported structure before committing. |
| Added/removed steps first | One understandable, testable comparison. |
| No deployment or security verdict | File comparison cannot determine runtime behaviour or target configuration. |

## Engineering journal

Add short entries when you learn something from building. No daily filler required.

```text
Date:
Question:
What I tried:
What I observed:
What I learned / next step:
```
