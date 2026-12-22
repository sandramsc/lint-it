# sbpa-lint

Offline pre-flight inspector and semantic differ for exported SAP Build Process Automation (SBPA) project archives (`.zip` and `.mtar`).

Before importing an automation package into a QA or production BTP subaccount, point `sbpa-lint` at the archive (or at two versions of it) to surface leftover dev references, required Destination names, and meaningful changes between exports—without connecting to SAP or unpacking untrusted files to disk.

---

## Why This Exists

* Existing SAP static scanners focus on ABAP or UI5 source code, not exported low-code `.zip` / `.mtar` archives.
* Generic secret and vulnerability scanners catch tokens and dependencies, yet treat SBPA's internal JSON structure as opaque text.
* Diffing two raw unzipped exports produces noisy generated metadata instead of showing added Destinations, changed endpoints, or leftover dev subaccount references.

`sbpa-lint` stays narrow on purpose: it inspects and diffs SBPA archive contents and delegates secret scanning to dedicated tools like Gitleaks.

---

## Architecture

Zero database, web server, or live SAP connection—everything runs locally against exported archive files:

```text
  v1.mtar / v2.mtar (exported .zip or .mtar file)
         |
         v
  [1. Safe Archive Reader]  -- opens zip in memory, enforces size & path limits
         |
         v
  [2. JSON Normalizer]      -- parses files, strips noisy timestamps/generated IDs
         |
         v
  [3. Rule & Diff Engine]   -- checks rules (scan) OR compares v1 vs v2 (diff)
         |
         v
  [4. Report Printer]       -- prints plain-English summary (or JSON for CI)
```

1. **Safe Archive Reader:** Opens `.zip` and `.mtar` archives in memory without extracting untrusted paths to disk, enforcing unpacked size caps (SBPA imports support up to 400 MB).
2. **JSON Normalizer:** Parses JSON/YAML entries inside the archive, sorts dictionary keys, and strips noisy generated metadata so unchanged logic compares cleanly.
3. **Rule & Diff Engine:**
   * `scan`: flags leftover dev subaccount references, hardcoded URLs, and referenced BTP Destination names.
   * `diff`: lists added, removed, or modified endpoints, Destinations, and decision branches between two versions.
4. **Report Printer:** Prints a concise 10–20 line terminal summary for humans, or structured output with `--json` for CI pipelines.

---

## Planned Usage & Deployment

Packaged as a standard Python CLI (`pyproject.toml` with an `sbpa-lint` console script entry point):

```bash
# Inspect a single exported archive before import
sbpa-lint scan export.mtar

# Compare two exported versions and show semantic changes
sbpa-lint diff v1.mtar v2.mtar

# Machine-readable output for CI/CD gates (non-zero exit code on findings)
sbpa-lint scan export.mtar --json
```

Pair with Gitleaks in GitHub Actions or GitLab CI when secret scanning is also needed.

---

## Learning Path

### SAP Courses & Documentation (Free)

* **Developing with SAP Build Process Automation (SAP Learning):** Intermediate 6-unit course (~7 hours) covering processes, forms, automations, and API Actions.
* **Developing with SAP Build – From Apps to Automation (SAP Learning):** Broader journey connecting process automations, APIs, and access setup.
* **SAP Help — Import a Project (SBPA):** Documents `.zip` / `.mtar` export formats and the 400 MB import limit.

### Python Fundamentals

* Standard library modules: `pathlib`, `zipfile`, `json`, and `argparse`.
* Recursive traversal of nested dictionaries and lists.
* Unit testing with `pytest` against small synthetic `.zip` archives.

### Cybersecurity Fundamentals

* Static analysis without executing untrusted files.
* Safe archive handling: path traversal ("zip slip") and decompression bomb limits.
* Environment separation (preventing dev IDs or endpoints from leaking into QA/production).
* Structured finding format: severity, archive file path, JSON key path, and explanation.

---

## Reference Tools

* **OWASP ABAP Code Scanner:** Offline MIT-licensed Python CLI for exported SAP files with one module per check inside `checks/` and CI support.
* **Gitleaks:** Secret detection and `.toml` rule configuration (use alongside `sbpa-lint` instead of rebuilding secret regexes).
* **Trivy:** CLI UX, severity levels, and structured JSON reporting across configs and archives.
