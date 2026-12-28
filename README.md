# Renovate config

Shared dependency policy for my repositories.

## Usage

Add this to `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>timmo001/renovate-config"]
}
```

This follows the preset's default branch. Changes apply on the next update run,
Upkeep's or Renovate's.
Keep repository-specific pins, custom managers and groups in the consumer config.

## Policy

- One-day release delay by default.
- Two hours for Effect packages, including compiler tooling, plus OpenCode, Pi,
  Herdr and Plannotator.
- No release delay for first-party dependencies or Git submodules. Home
  Assistant, Music Assistant, ESPHome and Open Home Foundation projects count
  as first party, including their npm scopes, container images and the npm
  and PyPI packages published from their repositories.
- Coordinated Effect, OpenCode 2, OpenTUI, Lit and Oxlint groups.
  Effect compiler tooling stays outside the runtime group. Browser Control has
  its own release cycle and stays outside the OpenCode 2 group.
- The first-party Oxlint rules package updates independently, without a release
  delay.
- OpenCode `references` in `opencode.json` that pin a release tag as their
  `branch` (for example `v2.0.28`) move to newer tags. References that follow
  a branch are left alone.
- Exact mise Python pins only move to versions with a precompiled Linux x86_64
  build, so mise installs without compiling from source.
- Vendored Home Assistant frontend submodules only move between release tags,
  beta and stable, never development commits. Set the submodule's `branch` in
  `.gitmodules` to its current tag (for example `branch = 20260930.3`) and check
  out that tag. Submodules that still track a branch get no updates.
- Recommended presets, a dependency dashboard, the `dependencies` label, and
  grouped GitHub Actions pinned to commit digests.

Package-family patterns cover new members without adding each package here.
Renovate's maintained monorepo groups cover other families, including Astro,
Babel, Tailwind CSS and Vitest.

Renovate owns release-age policy. pnpm consumers should set
`minimumReleaseAge: 0` in `pnpm-workspace.yaml`.

## Validation

Run `mise run check` with Docker available. It validates the preset using the
pinned official Renovate image.
