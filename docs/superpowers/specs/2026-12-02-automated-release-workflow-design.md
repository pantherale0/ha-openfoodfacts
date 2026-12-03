# Automated Release Workflow Design

## Intent

Automate versioning and GitHub releases for the Open Food Facts Home Assistant integration, following the established `ha-samsungehs` release workflow. A release should include a downloadable ZIP containing only `custom_components/open_food_facts` for HACS users.

## Goals

- On pushes to `main`, use Release Please to open/update a release PR from conventional commits and publish when that PR is merged.
- Keep the integration manifest version synchronized with the release version.
- Upload a validated `open_food_facts.zip` to each generated GitHub release.
- Allow maintainers to manually package/upload an existing tag to repair a missing or incorrect release asset.

## Non-goals and constraints

- Do not create an actual GitHub release while implementing or reviewing this change.
- Do not change the existing integration version (`0.1.0`) or unrelated workflows.
- Preserve the reference workflow’s permissions, concurrency, release-please token fallback, and tag-based packaging behavior, adapting integration paths and archive name.
- Avoid unrelated repository changes.

## Approaches

1. **Reference workflow (chosen):** Release Please manifest configuration plus a workflow that creates release PRs, packages on release creation, and supports manual tag repair. This matches the requested reference and HACS ZIP delivery.
2. **Tag-triggered ZIP only:** Simpler, but leaves version bumps and release creation manual and omits the reference’s repair path; not selected.

## Design

- Add `.github/workflows/release.yml`, triggered on `main` pushes and `workflow_dispatch` with optional `release_tag`.
- Use `googleapis/release-please-action@v4`, `release-please-config.json`, and `.release-please-manifest.json`. Configure a simple root package, `v`-prefixed tags, and JSON extra-file update for `custom_components/open_food_facts/manifest.json` at `$.version`.
- Seed the manifest at `0.1.0`. Use the full repository initial commit SHA (`0114ff3415ab90bcc3ea35f7f9105ff7c1879396`) as `bootstrap-sha`, so subsequent commits are scanned for the first release PR.
- On a generated release or supplied tag, checkout that tag, archive only `custom_components/open_food_facts` to `open_food_facts.zip`, verify ZIP integrity and that the contained manifest version matches the tag without its leading `v`, then upload with `gh release upload --clobber`.
- Validate the workflow/config/manifest syntax and packaging/version behavior locally where practical; do not make a GitHub release during verification.

## Remaining implementation choices

Use the same action references and overall step behavior as the reference, while retaining this repo’s established checkout action version where appropriate. No other product or CI changes are in scope.
