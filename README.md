# renovate-config
Shared Renovate configuration presets for bright-room repositories, referenced via `extends`.

## Usage

Extend the base preset plus one preset per language used in the repository:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>bright-room/renovate-config",
    "github>bright-room/renovate-config:java"
  ]
}
```

`github>bright-room/renovate-config` resolves to `default.json` (the base preset), and
`github>bright-room/renovate-config:<name>` resolves to `<name>.json`.

Multi-language repositories (e.g. Tauri apps, monorepos) extend every applicable language preset.

## Presets

| Preset | File | Contents |
|---|---|---|
| base | `default.json` | `config:best-practices` (pinned digests, dev dependency pinning, config migration, abandonment warnings), schedule (all day Saturday JST; open PRs are also updated and automerged only within it, `updateNotScheduled: false`), labels, no PR limits, minor and patch updates in the same PR, non-major updates in `.github/workflows/**` grouped into one PR, mise enabled, 7-day minimum release age (including a package rule that raises npm from the 3-day default of `config:best-practices`), weekly lock file maintenance (Saturday), automerge (major: manual merge, except GitHub Actions where all update types automerge), rebases only conflicted branches (`rebaseWhen: conflicted`, to save CI usage), comment-tagged version tracking |
| `java` | `java.json` | Groups Spring Boot updates |
| `kotlin` | `kotlin.json` | Groups Kotlin monorepo and Spring Boot updates |
| `go` | `go.json` | `gomodTidy`, groups Go toolchain and `golang.org/x` updates |
| `python` | `python.json` | Groups non-major Python package updates |
| `rust` | `rust.json` | Groups non-major cargo updates and Tauri updates |
| `typescript` | `typescript.json` | Pins npm dependency versions, `pnpmDedupe`, groups TypeScript/@types, React, Testing Library, Vite/Vitest, Electron |
| `terraform` | `terraform.json` | Tracks `terraform_version` in GitHub workflow files. Temporarily disables Terraform lock file maintenance and updates of `hashicorp/**`, `integrations/github` and every Terraform provider (HCSEC-2026-64) |

Framework-specific rules (Spring Boot, React, Electron, Tauri) live inside the relevant language
preset: grouping rules only take effect when the matching packages are present, so repositories
that don't use those frameworks are unaffected.

## Comment-tagged version tracking

The base preset includes a generic regex manager: annotate a key/value version line
(`KEY: value`, `KEY = value`, `KEY := value`, `KEY ?= value`, `ENV`/`ARG`/`export` prefixes)
with a `# renovate:` comment on the line directly above and Renovate will track it.
Works in YAML, TOML, Terraform, Dockerfile, Makefile, and `.env` files. Non key/value
syntax such as Dockerfile `FROM image:tag` is not covered here — those are already
handled by Renovate's built-in `dockerfile` manager.

```yaml
# renovate: datasource=github-releases depName=hashicorp/terraform
terraform_version: 1.7.0
```

```dotenv
# renovate: datasource=node-version depName=node
NODE_VERSION=22.5.1
```

Optional attributes: `packageName=`, `versioning=`, `extractVersion=`, `registryUrl=`.

A digest may follow the version (`<version>@sha256:<64 hex>`); it is tracked as `currentDigest`
and updated together with the version. Use it to pin container images by digest:

```yaml
# renovate: datasource=docker depName=ghcr.io/gitleaks/gitleaks
GITLEAKS_VERSION: v8.30.1@sha256:c00b6bd0aeb3071cbcb79009cb16a60dd9e0a7c60e2be9ab65d25e6bc8abbb7f
```

### Examples

| Repository type | `extends` |
|---|---|
| Spring Boot (Java) | `[base, java]` |
| Spring Boot (Kotlin) | `[base, kotlin]` |
| Go | `[base, go]` |
| Rust CLI | `[base, rust]` |
| Tauri app | `[base, rust, typescript]` |
| Electron app | `[base, typescript]` |
| Terraform | `[base, terraform]` |
