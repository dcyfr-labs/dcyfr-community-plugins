# AGENTS.md

`dcyfr-community-plugins` is the community plugin registry for the DCYFR AI framework, run by DCYFR Labs. Plugins arrive by pull request and are **scanned by CI, then merged by a maintainer**; treat every plugin here as unaudited input. Automatic merge is off. It returns once CI generates the SBOM from the plugin source rather than trusting the submitted `sbom.json` and `trust-score.json`. There is no `package.json`, no build and no test suite; the whole mechanism is one GitHub Actions workflow plus the docs.

## Layout

```
marketplace.json                          registry index: version, type "community", disclaimer, "plugins": [] (currently empty)
CONTRIBUTING.md                           submission rules, manifest and trust-score examples, merge policy
VERIFIED_PUBLISHERS.md                    criteria for a verified badge; current list: @dcyfr
SECURITY.md, README.md, LICENSE
.github/workflows/community-plugin-scan.yml   the only workflow: validate, vulnerability scan, review summary
.devin/wiki.json                          wiki config, not part of the registry
```

**There is no `plugins/` directory yet.** The first submission creates it. `README.md` says "no plugins yet", and `marketplace.json` has no entries.

## How a plugin gets in

1. A contributor opens a pull request to `main` adding `plugins/<name>/` with `.claude-plugin/manifest.json`, `trust-score.json`, `sbom.json` and `LICENSE` (the README also asks for a `README.md`; CI does not check it).
2. `community-plugin-scan.yml` runs on pull requests to `main` that touch `plugins/**`.
3. If every check passes, the `review-status` job writes a job summary saying the plugin passed the automated checks and needs manual review and merge by a maintainer. It merges nothing and holds no token permissions.

## What CI checks (`validate-plugin` job)

- The plugin directory is the first path under `plugins/` in the PR's diff against the base branch. Only that one directory is validated, even if the PR touches several.
- `.claude-plugin/manifest.json` exists and has non-empty `plugin_id`, `name`, `version`, `description`, `license`, `capabilities`, `permissions`, `entrypoint`, `minFrameworkVersion`.
- `trust-score.json` exists and `overall` is at least **70**.
- `sbom.json` and `LICENSE` exist.
- `license` is one of `MIT`, `Apache-2.0`, `BSD-2-Clause`, `BSD-3-Clause`, `ISC`.
- If the `plugin_id` prefix is neither the PR author's login nor `dcyfr`, the step sets the job output `needs_review=true`, which the `review-status` summary calls out.

The `vulnerability-scan` job requires every `sbom.json` component to carry a `purl` (osv-scanner skips components without one), then runs a pinned, checksum-verified `osv-scanner` on the SBOM. Any known advisory, an empty component list, or an unreadable SBOM fails the job, and `review-status` needs it to pass. The scan covers only what the contributor declares in `sbom.json`; it does not inspect the plugin's code. The score is read from the contributor's own `trust-score.json`; nothing computes it, although `README.md` says CI does.

## Commands

There are no local scripts. Read-only checks you can run (Node 20 or newer for any snippet):

| Check | Command | Result on `main` |
|---|---|---|
| Workflow lint | `actionlint .github/workflows/community-plugin-scan.yml` | Clean. |
| `marketplace.json` parses | `node -e "JSON.parse(require('fs').readFileSync('marketplace.json'))"` | Passes. |

## Gotchas and known contradictions

- **`main` has no required status checks.** The only rules on it (a ruleset named `main protection`) block branch deletion and force-pushes, as of 2026-11-17. The scan is not a merge gate in the GitHub sense, and the workflow no longer merges; a maintainer does.
- **Policy text and CI differ.** `CONTRIBUTING.md` says PRs are held for review at trust scores 50 to 69, when network access or secret access is requested, and requires `plugin_id` to match the author's handle, and no critical CVEs. In the workflow, a score under 70 fails the check, network and secret requests are not inspected, a `plugin_id` mismatch holds the PR for review, and any OSV advisory (not only critical ones) fails the scan. Do not describe the documented policy as enforced.
- **Automatic merge is off on purpose.** It returns once CI generates the SBOM from the plugin source rather than trusting the submitted `sbom.json` and `trust-score.json`. Do not re-enable it before then. When it returns, note that `GITHUB_TOKEN` is read-only on `pull_request` runs from forks, so a merge step there needs a different design.
- **`README.md` says `network` requires a trust score of 85 or more and that scores under 70 need manual review;** the workflow checks neither beyond failing under 70.
- **Three manifest shapes appear in the docs.** `CONTRIBUTING.md` (nested `permissions`, `entrypoint: index.js`), `README.md` (`permissions` as a list, a `dcyfr` compat block, no `plugin_id` or `entrypoint`) and the CI (the field list above). The CI field list is what blocks a merge; fix the docs toward it.
- `.github/workflows/community-plugin-scan.yml` grants no write permission to any job (two jobs read contents, `review-status` has none). Treat edits to it as security-sensitive.
- Changing a submission requirement means changing `CONTRIBUTING.md`, `README.md` and the workflow together.

## Never

- Merge, or change the workflow so it merges, a plugin that has not passed every check.
- Execute or install a submitted plugin to "test" it. Review manifests and SBOMs as data.
- Add `verified` status or a publisher to `VERIFIED_PUBLISHERS.md` without the criteria in that file being met.
- Interpolate PR-controlled values (title, branch name, body) into `run:` scripts; pass them through `env`.
- Commit secrets or tokens.
- Push to `main`.
