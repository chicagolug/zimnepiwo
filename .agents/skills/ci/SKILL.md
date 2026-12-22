---
name: ci
description: >-
  GitHub Actions workflows, projectbluefin/actions composite actions,
  Renovate configuration, and PR validation for zimnepiwo.
  Use when changing .github/workflows/, .github/renovate.json, or .hadolint.yaml.
---

# CI

## When to Use

- Editing any `.github/workflows/*.yml`
- Editing `renovate.json`
- Adding new tooling to `build-image.yml`
- Debugging CI failures
- Deciding what to automerge vs require review

## When NOT to Use

- Containerfile / Justfile / build script changes — use `build`
- Runtime customisations — use `custom`

## Core Process

1. **Identify the workflow responsible** for your change (see table below)
2. **Check `projectbluefin/actions`** to confirm the composite action exists and what inputs it takes
3. **Pin any new tool** with a specific version + Renovate tracking comment
4. **Validate** locally: `actionlint .github/workflows/*.yml`
5. **Do not widen automerge scope** beyond `digest/pin/pinDigest` for the broad rule

## Workflow Map

| File                          | Trigger                                              | Purpose                                                       |
| ----------------------------- | ---------------------------------------------------- | ------------------------------------------------------------- |
| `build-image.yml`             | push main + stable, manual                           | Publish `:stable-testing` (main) or `:stable` (stable)        |
| `promote-main-to-stable.yml`  | push main, manual                                    | Squash promotion PR `main` → `stable` via factory reusable    |
| `pr-validation.yml`           | PR → main + stable, merge_group                       | shellcheck + hadolint + pre-commit via `validate-pr`          |
| `renovate.yml`                | schedule 6h, push renovate config                    | Self-hosted Renovate runner                                   |
| `clean.yml`                   | schedule weekly                                      | Delete GHCR images older than 90 days                         |
| `validate-brewfiles.yml`      | PR paths: `custom/brew/**`                           | Homebrew Brewfile syntax check                                |
| `validate-flatpaks.yml`       | PR paths: `custom/flatpaks/**`                       | Flathub app ID existence check                                |
| `validate-justfiles.yml`      | PR paths: `Justfile`, `custom/ujust/**`              | `just --unstable --fmt --check` validation                    |
| `validate-renovate.yml`       | PR/push paths: `.github/renovate.json`, `renovate.yml` | `renovate-config-validator`                                 |

## Branch Promotion and Tags

- `main` is the testing branch and publishes `:stable-testing` (plus bare
  `:testing`, which the promotion release gate resolves).
- `stable` is the production branch and publishes `:stable`.
- Promotion uses `reusable-promote-squash.yml` from `projectbluefin/actions` —
  the factory contract. Do not re-add `sync-stable-to-main.yml`
  (`reusable-sync-branches.yml`): it targets the opposite topology (`main` →
  `testing`) and fails closed whenever `main` advances ahead of `stable` after a
  squash promotion (see `projectbluefin/actions#543`,
  `projectbluefin/finpilot#682`). Hotfixes land on `main` and are promoted to
  `stable`. pull[bot] / `.github/pull.yml` was rejected (issues #235/#237); do
  not add it.
- The `Determine image tag` step sets `TAG_STREAM=testing` off the production
  branch; `Finalize branch tags` renames `testing*` tags to `stable-testing-*`
  so they never collide with production `stable-daily*` aliases.
- The release gate verifies cosign signatures on `:testing`; the `Sign and
  publish` step in `build-image.yml` provides them, and unsigned images report
  `release/blocked`. For organization-owned repositories, ensure the GHCR
  container package is set to **Public** (requires enabling Public package
  creation under `https://github.com/organizations/<org>/settings/packages`),
  because `cosign verify` in `reusable-release-gate.yml` does not read
  `skopeo login`'s `containers/auth.json` and will fail with HTTP 401 against a
  private package.
- `promote-main-to-stable.yml` sets `enqueue_promotion: false` and
  `auto_merge: false` so promotion PRs are merged manually by a human (allowing
  downstream `on: push` workflows on `stable` to trigger), while running its own
  `repair-promotion-branch`, `unblock-promotion-checks`, and `gate`
  (`reusable-release-gate.yml`) jobs.

## Composite Action Pins

All actions from `projectbluefin/actions` are pinned to a **commit SHA**:

```yaml
uses: projectbluefin/actions/bootc-build/setup-runner@<sha> # v1
```

**Never use a floating tag like `@v1` or `@main`.** Renovate updates the SHA automatically.

The SHA comment (`# v1`) is for human readability only — Renovate ignores it.

## Runner Compatibility

Pins of `projectbluefin/actions/bootc-build/validate-pr` older than commit
`4199208` (`projectbluefin/actions#745`) hardcoded `shellcheck=0.9.0-1` for
Ubuntu 24.04 (`noble`), failing with `apt-get` exit code `100` on
`ubuntu-26.04` (`Version '0.9.0-1' for 'shellcheck' was not found`). Current
`projectbluefin/actions` pins (such as `23cbbfe2854016228ed2e65731764ab8f3be228e`)
select `shellcheck=0.9.0-1` on `ubuntu-24.04` and `0.11.0-2` on
`ubuntu-26.04`. Keep `pr-validation.yml` and the `matchFileNames`-scoped Ubuntu
major-update rule in `.github/renovate.json` aligned with the pinned factory
action; verify `validate-pr` still resolves both releases before removing the
runner pin and Renovate rule.

## Reusable Workflow Permissions

A caller's `permissions:` block is a **ceiling** for every nested job in a reusable
workflow. A nested job requesting an ungranted permission fails the whole workflow
at startup (`startup_failure`, no jobs run, no logs — only the inline validation
error). Issue #256: `promote-main-to-stable.yml` omitted `packages`, but the
reusable's `gate` job requests `packages: read`. Fix: update the caller to grant
at least the permission(s) requested by the reusable workflow (prefer the minimal set).

## Rechunking

Set `ENABLE_RECHUNKING: "true"` in `build-image.yml` to enable the existing
`bootc-build/chunka` step. Keep the action active behind the feature flag rather
than commenting it out so Renovate continues to update its SHA.

The action is OCI-native and does not use `/usr/libexec/bootc-base-imagectl`.
This project's default Fedora Silverblue image follows the RPM path, where chunkah
discovers components from the RPM database.

Rechunking is not a drop-in switch after replacing the default base with a
BuildStream-produced image. Those images require a generated `xattr-manifest`
because BuildStream strips component xattrs during OCI export.

Package cadence optimization is optional. `bootc-build/apply-pkg-intervals`
requires a maintained `files/pkg-intervals.tsv`; the reusable cadence workflow
also requires GitHub App credentials. Do not present either as a prerequisite
for basic rechunking.

## Adding a New Tool (e.g., jq, cosign)

Always pin to a specific version with a Renovate tracking comment:

```yaml
- name: Install <tool>
  env:
    # renovate: datasource=github-releases depName=owner/repo
    TOOL_VERSION: "1.2.3"
  run: |
    sudo wget -qO /usr/local/bin/<tool> \
      "https://github.com/owner/repo/releases/download/v${TOOL_VERSION}/<tool>-linux-amd64"
    sudo chmod +x /usr/local/bin/<tool>
```

The `renovate.json` custom manager tracks this pattern:

```json
{
  "customType": "regex",
  "description": "Track pinned tool versions in workflow env vars",
  "managerFilePatterns": ["/^\\.github\\/workflows\\/.+\\.yml$/"],
  "matchStrings": [
    "# renovate: datasource=(?<datasource>[^\\s]+) depName=(?<depName>[^\\s]+)\\n\\s+\\w+: \"(?<currentValue>[^\"]+)\""
  ]
}
```

Never use `/releases/latest/` — it is non-reproducible.

## Renovate Automerge Scope

### ✅ Safe to automerge broadly (digest/pin only)

```json
{
  "matchUpdateTypes": ["digest", "pin", "pinDigest"],
  "automerge": true
}
```

Digest-only updates are hash changes with no API surface change. Safe.

### ✅ Safe to automerge for trusted first-party actions

```json
{
  "matchPackageNames": ["projectbluefin/actions"],
  "matchUpdateTypes": ["digest", "pinDigest", "pin", "patch", "minor"],
  "automerge": true
}
```

`projectbluefin/actions` is controlled by the same factory — minor/patch bumps are safe.

### ❌ Do NOT automerge broadly for `minor`/`patch`

Minor and patch updates across all packages can change workflow behaviour or introduce
regressions. They require human review before merging to an OS image template that ships
to users' machines.

## Renovate OCI Digest Tracking

All OCI image digests are pinned inline in `Containerfile` `FROM` lines and
tracked by Renovate's built-in `dockerfile` manager — pinning pattern:
`build`.

When Renovate updates a digest it opens a PR that changes only the relevant
`Containerfile` line. The next CI build uses it directly.

## Renovate Workflow Requirements

The self-hosted Renovate runner requires a `RENOVATE_TOKEN` (the approved
**Classic PAT** with `repo` + `workflow` scopes; creation: `onboarding`). The
`check-token-health` composite action validates it at the start of the workflow,
so a missing or expired token fails the workflow **before** running Renovate —
not midway through. When `Check for RENOVATE_TOKEN` succeeds (`configured=true`)
and `Validate RENOVATE_TOKEN` exits `1` without workflow edits, the stored
`RENOVATE_TOKEN` secret has expired, been revoked, or lacks `repo`/`workflow`
scopes and must be rotated in GitHub repository settings rather than via a PR.

## Renovate Abandoned Dependencies

Renovate's `config:best-practices` preset includes `abandonments:recommended`,
which defaults `abandonmentThreshold` to 1 year and flags inactive dependencies
under "Abandoned Dependencies" on the Dependency Dashboard.

To exempt false positives (e.g., stable tools or hooks with infrequent releases
like `pre-commit/pre-commit-hooks`), add a package rule setting
`abandonmentThreshold` to `null`:

```json
{
  "description": "Ignore abandonment threshold for pre-commit hooks",
  "matchDepNames": ["pre-commit/pre-commit-hooks"],
  "abandonmentThreshold": null
}
```

## hadolint Config (.hadolint.yaml)

Suppressions are documented with reasons:

```yaml
ignore:
  - DL3006 # Commented-out alternative FROM lines use ARG interpolation
  - DL3059 # Multiple consecutive RUN — intentional design (cache layering)
  - SC2312 # Style preference — command substitution in conditions
```

Add suppressions sparingly. If you suppress a new rule, document the reason inline.

## Common Rationalizations

| Rationalization                                          | Reality                                                                                |
| -------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| "I'll use `/releases/latest/` for now and pin it later." | You won't. Non-reproducible builds silently fail months later. Pin immediately.        |
| "Minor/patch automerge is fine — it's just a template."  | Templates ship to users' machines. A bad automerge in a CI action can break all forks. |
| "I don't need Renovate tracking for this one tool."      | Unpinned tools silently break when upstream releases a breaking change.                |

## Red Flags

- Tool installed via `/releases/latest/` without version pin
- Automerge rule includes `minor` or `patch` for all packages (`matchPackageNames` not scoped)
- Composite action used with a floating tag (`@v1`, `@main`) instead of a commit SHA
- `GITHUB_TOKEN` used as the Renovate token (it cannot open PRs to other repos)
- `renovate.json` changed without running `renovate-config-validator`

## Verification

- [ ] Every `uses:` in workflows is pinned to a commit SHA with a version comment?
- [ ] Every new tool install has a pinned version + `# renovate: datasource=...` comment?
- [ ] Automerge broad rule is `digest/pin/pinDigest` only (not `minor`/`patch`)?
- [ ] `actionlint .github/workflows/*.yml` passes clean?
- [ ] `renovate-config-validator .github/renovate.json` passes clean?
- [ ] `RENOVATE_TOKEN` secret documented in SETUP_CHECKLIST.md?
