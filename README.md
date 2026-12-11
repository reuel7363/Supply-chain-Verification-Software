# Supply-chain-Verification-Software
An open-source software supply-chain security and metadata verification platform.  The idea is to address a real problem: developers often rely on software packages without having reliable, up-to-date information about their origins, licenses, security vulnerabilities and maintenance quality.
# SupplyLens

**SupplyLens** is an open-source software supply-chain metadata verification tool. It imports dependency manifests and software bills of materials (SBOMs), checks supported packages against public metadata and vulnerability sources, and produces reports with evidence and source timestamps.

> **Status:** early prototype (v0.1.0). This is not a security certification, malware detector or legal licence opinion. A clean scan does not prove that a package is safe.

## What it does

- Imports Python requirements files, `pyproject.toml`, npm `package.json` and `package-lock.json`, CycloneDX JSON and SPDX JSON.
- Uses Package URLs (PURLs) to retain package identity and version information when available.
- Checks PyPI and npm registry metadata.
- Checks known vulnerabilities through OSV.dev for exact package versions.
- Checks package version and licence/deprecation metadata through deps.dev API v3.
- Flags missing licence, repository or description metadata, registry/deps.dev licence disagreements, deprecated versions, known advisories, unsupported ecosystems and incomplete version pins.
- Compares npm lockfile integrity values with npm registry integrity values and compares supplied PyPI SHA-256 hashes with release distribution hashes where available.
- Saves responses in a local SQLite cache to reduce repeat requests.
- Exports Markdown, JSON and SARIF 2.1.0 reports.
- Supports offline scans using previously cached responses.

## Supported sources in v0.1.0

| Source | Purpose | Supported ecosystems |
|---|---|---|
| PyPI JSON API | Project/release metadata and distribution digests | PyPI |
| npm Registry API | Package/version metadata and distribution integrity | npm |
| OSV API v1 | Known vulnerability records for exact versions | PyPI, npm |
| deps.dev API v3 | Version licences, publication and deprecation metadata | PyPI, npm |

Other PURL ecosystems can be imported from SBOMs, but live registry checks are not yet implemented for them. The source adapters are separate modules so contributors can add ecosystems without changing the report engine.

## Requirements

- Python 3.10 or later.
- Internet connection for live source checks.
- The prototype uses the Python standard library. Python 3.10 installs the small `tomli` backport for TOML parsing; Python 3.11+ uses the built-in `tomllib`.

## Install on Windows

Open PowerShell in the extracted project folder:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e .
```

If PowerShell blocks virtual-environment activation, run the executable directly instead:

```powershell
.\.venv\Scripts\python.exe -m pip install -e .
.\.venv\Scripts\python.exe -m supplylens --help
```

## Install on Linux/macOS

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

## Quick start

### Scan a Python requirements file

```bash
supplylens scan examples/requirements.txt --format markdown --output report.md
```

Windows PowerShell:

```powershell
supplylens scan .\examples\requirements.txt --format markdown --output .\report.md
```

### Scan an npm lockfile or manifest

```bash
supplylens scan package-lock.json --format json --output supplylens-report.json
```

For an npm `package.json`, exact versions are only known if versions are pinned. For reliable version-specific findings, scan the matching lockfile.

### Scan an SBOM

```bash
supplylens scan sbom.cdx.json --format sarif --output supplylens.sarif
```

Supported SBOM input formats: CycloneDX JSON and SPDX JSON.

### Scan specific packages

```bash
supplylens scan --package pypi:requests@2.32.3 --package npm:lodash@4.17.21
```

Scoped npm packages are supported:

```bash
supplylens scan --package npm:@scope/tool@1.2.3
```

### Validate a file without network access

```bash
supplylens validate-input requirements.txt
supplylens validate-input sbom.cdx.json --format json
```

### Offline mode

After at least one online scan, cached responses can be reused:

```bash
supplylens scan requirements.txt --offline
```

Offline mode uses stale cache entries when necessary and marks them `stale-offline` in the evidence. A missing cached response is reported as an unavailable source, not as a clean result.

### CI gate

Fail a build when a high or critical finding is present:

```bash
supplylens scan requirements.txt --format sarif --output supplylens.sarif --fail-on high
```

Exit codes:

- `0`: scan completed and fail threshold not reached.
- `1`: invalid input or no packages found.
- `2`: `--fail-on` threshold reached.
- `130`: interrupted.

## CLI options

```text
supplylens scan [INPUT ...]
  --package ECOSYSTEM:NAME@VERSION   Add a package (repeatable)
  --format {json,markdown,sarif}     Report type
  --output FILE                     Save report
  --workers N                       Concurrent package scans (1-16)
  --timeout SECONDS                 Request timeout
  --cache-ttl-hours HOURS           Cache lifetime (default 6)
  --cache-file PATH                 SQLite cache location
  --no-cache                        Disable cache
  --offline                         Do not use the network
  --fail-on {none,low,medium,high,critical}
```

Default cache file: `~/.cache/supplylens/responses.sqlite3` (Windows uses the user's home directory under `.cache/supplylens`).

## How to interpret the findings

- **Critical/high/medium/low** are prioritisation labels, not a guarantee of exploitability. CVSS numeric scores are used when supplied by OSV; otherwise the record may be marked `unknown`.
- **No version pin** means the source manifest did not identify one exact version. SupplyLens deliberately does not guess which version will be installed.
- **Licence conflict** means two metadata sources returned different strings. It is a prompt for human verification, not a legal conclusion.
- **Hash mismatch** means the supplied digest differs from registry metadata under the comparison described in the finding. Mirrors, alternate artifacts or incomplete records can cause a mismatch; investigate before drawing conclusions.
- **Source unavailable** means the scan could not verify that source. It never means the package has no vulnerabilities.

## Privacy and network behaviour

SupplyLens sends package names and, for exact-version checks, version identifiers to the selected public source APIs. It does not upload the contents of the manifest, source code, environment variables or installed package files. The cache is local SQLite data. Do not scan confidential package names if disclosing those names to public APIs would violate your organisation's policy. Use `--offline` for previously cached results where available.

SupplyLens does not download or execute packages. It does not inspect the contents of installed distributions. It currently does not verify cryptographic signatures, attestations, build provenance or maintainer identity.

## Development and tests

```bash
python -m unittest discover -s tests -v
```

The tests are offline and do not call the public APIs.

## Roadmap

1. Add Cargo, Go, Maven, NuGet and RubyGems source adapters.
2. Add batch OSV queries and smarter API backoff.
3. Add dependency graph analysis and dependency confusion indicators.
4. Add support for package source attestations and verified provenance.
5. Add user-defined policy profiles and signed report manifests.
6. Add optional local web UI after the CLI/data model stabilise.
7. Add differential tests with curated SBOM fixtures and upstream regression corpora.

## API references

- [OSV API v1 query](https://google.github.io/osv.dev/post-v1-query/)
- [PyPI JSON API](https://docs.pypi.org/api/json/)
- [npm registry package metadata](https://github.com/npm/registry/blob/main/docs/responses/package-metadata.md)
- [deps.dev API v3](https://docs.deps.dev/api/v3/)
- [Package URL specification](https://github.com/package-url/purl-spec)
- [CycloneDX](https://cyclonedx.org/specification/)
- [SPDX specifications](https://spdx.github.io/spdx-spec/)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Please open issues for additional ecosystems, source outages, false positives and parser edge cases.

## Licence

Apache License 2.0. See [LICENSE](LICENSE).
