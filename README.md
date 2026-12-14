# sbom-attest audit

Fail the build when your published SBOM does not match what the build links: omitted, phantom or drifted deps.

This repository is the GitHub Marketplace listing for [Mattbusel/sbom-attest](https://github.com/Mattbusel/sbom-attest). It forwards every input and output to that action unchanged.

## Usage

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: Mattbusel/sbom-attest-action@v1
    with:
      sbom: sbom.cdx.json
```

## Inputs

| Input | Description | Required |
| --- | --- | --- |
| `sbom` | Path to the SBOM you publish (CycloneDX or SPDX JSON). | yes |
| `manifest-path` | Cargo.toml of the build the SBOM describes. | no |
| `package` | Workspace package the SBOM describes (default: the whole workspace). | no |
| `target` | Target the SBOM describes: auto (what the SBOM records, else the host), a triple, all or host. | no |
| `features` | Cargo features the release is built with (comma separated). | no |
| `waive` | Checks to skip, comma separated. Every waiver is printed and written into the report. Leave empty to enforce all of them. | no |
| `args` | Extra arguments for `sbom-attest audit` (e.g. --binary target/release/app, --compile-commands build/compile_commands.json). | no |
| `version` | sbom-attest version to install. | no |
| `pro-key` | SBOM Attest Pro key (https://sbom.tensorust.com). When set, the SBOM is also attested to Pro: daily advisory re-checks of the release, drift from the previous release, your project policy and a signed release receipt. Pass it from a secret. | no |
| `pro-project` | Pro project name (default: the repository name). | no |
| `pro-release` | Pro release name (default: the tag or branch name, plus the short commit for branches). | no |

Full documentation: https://github.com/Mattbusel/sbom-attest

## Paid tier

SBOM Attest Pro: daily advisory re-checks, release drift, project policy and signed release receipts: https://sbom.tensorust.com/?src=gh-marketplace

License: MIT.
