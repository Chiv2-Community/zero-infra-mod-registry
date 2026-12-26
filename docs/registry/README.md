# Registry setup

Create a GitHub repository with a `main` branch and enable Issues and Actions.
Enable **Settings → Actions → General → Allow GitHub Actions to create and approve
pull requests**. Maintainers still review and merge registration PRs. Register
dependencies before dependent releases.

## Initialize the registry

Run these commands in a **new registry repository**. The publisher metadata
check requires `package_db/mod_list_index.txt` even before the first pak or
when you publish only DLLs.

```sh
mkdir -p registry package_db dll_db
touch registry/.gitkeep package_db/mod_list_index.txt dll_db/plugin_list_index.txt
git add registry/.gitkeep package_db/mod_list_index.txt dll_db/plugin_list_index.txt
git commit -m "Initialize registry indexes"
```

The placeholder keeps `registry/` in Git. The PR workflow stages all three
directories even when the first request adds only a DLL.

Put the indexes and workflows below on the default branch before accepting
requests. Registration writes package files under `package_db/packages/` or
`dll_db/packages/` and pak repository records in `registry/`. Keep existing
indexes when upgrading. For your own registry, publishers must set
`registry_repository` and `registry_ref` in their [metadata checks](../plugin/README.md#metadata-workflow).

The examples use the `v1` tag. For a pinned deployment replace **both** `@v1`
and `tool_ref: v1` with the same reviewed revision. Omitting `tool_ref` checks
out the implementation from `main`.

## Process issues

The workflow reads the current issue body, registers one release, validates both
databases and DLL downloads, and opens a PR linked to the issue. Failures are
reported with a workflow-log link. Correct the request or release, then reply
`retry`. No registration commit is created on failure. Merging the PR closes the
issue. PR comments are ignored.

The workflow uses the caller's `GITHUB_TOKEN`; no additional secrets are required.

| Input | Type | Default | Example | Description |
|---|---|---|---|---|
| `registry_branch` | string | `main` | `main` | Registry branch used as the registration PR base |
| `tool_ref` | string | `main` | `91583711a43d2ca53bf88e097d7a788165d9cf68` | Upstream implementation revision; pin to the same SHA as the workflow reference |

Save as `.github/workflows/register.yml`:

```yaml
name: Register release
on:
  issues:
    types: [opened]
  issue_comment:
    types: [created]
permissions:
  contents: write
  issues: write
  pull-requests: write
concurrency:
  group: registration-${{ github.event.issue.number }}
  cancel-in-progress: false
jobs:
  register:
    uses: Chiv2-Community/zero-infra-mod-registry/.github/workflows/register-release.yml@v1
    with:
      registry_branch: main
      tool_ref: v1
```

### Issue payload

Put one published release in the first fenced JSON block in the issue body.
Use a separate issue per asset kind. A release must have exactly one lowercase
`.pak` asset for pak registration. For multiple DLLs, specify which one to register.

| Field | Example | Requirement | Description |
|---|---|---|---|
| `action` | `add-package-release` | Required | `add-package-release` for pak mods or `add-dll-release` for plugins |
| `repo_url` | `https://github.com/Owner/Mod` | Required | GitHub repository hosting the release |
| `release_tag` | `v1.0.0` | Required | Exact published release tag |
| `dll_file` | `Plugin.dll` | Required for multiple DLLs | Exact, case-sensitive DLL asset filename |

````text
```json
{
  "action": "add-package-release",
  "repo_url": "https://github.com/Owner/Mod",
  "release_tag": "v1.0.0"
}
```
````

For a DLL request, use a block like this:

````text
```json
{
  "action": "add-dll-release",
  "repo_url": "https://github.com/Owner/Plugin",
  "release_tag": "v1.0.0",
  "dll_file": "Plugin.dll"
}
```
````

The workflow translates `dll_file` to the root action's `release_asset_name`.
For issue templates, see [C2ModRegistry](https://github.com/Chiv2-Community/C2ModRegistry/tree/main/.github/ISSUE_TEMPLATE).

## Validate pull requests

This checks the PR merge snapshot, dependencies, indexes and downloaded DLL
hashes/sizes. The issue workflow also validates the files before opening a PR.
For PRs created with `GITHUB_TOKEN`, GitHub can [require approval to run PR workflows](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow#triggering-a-workflow-from-a-workflow).
Review the changes first. If prompted, a maintainer with write access can select
**Approve workflows to run**. Check the result before merging.

| Input | Type | Default | Example | Description |
|---|---|---|---|---|
| `tool_ref` | string | `main` | `91583711a43d2ca53bf88e097d7a788165d9cf68` | Upstream implementation revision; pin to the same SHA as the workflow reference |

Save as `.github/workflows/validate.yml`:

```yaml
name: Validate registry
on:
  pull_request:
    branches: [main]
permissions:
  contents: read
jobs:
  validate:
    uses: Chiv2-Community/zero-infra-mod-registry/.github/workflows/validate-registry.yml@v1
    with:
      tool_ref: v1
```

## Publish

Clients can read `main` directly. To maintain a separate consumer branch, use
[the publishing workflow](publishing.md). See [action inputs and CLI](actions.md)
for manual registry operations.

## Migrate metadata versions

Backfill versions in an existing registry from its stored release tags. Run from
the tooling checkout, passing the registry checkout root:

```sh
uv run python -m zero_infra_mod_registry.migrate_versions --registry-directory /path/to/C2ModRegistry
uv run python -m zero_infra_mod_registry.migrate_versions --registry-directory /path/to/C2ModRegistry --write
```

The first command previews changes. `--write` updates
`package_db/packages/<owner>/<repo>.json` and `dll_db/packages/<owner>/<repo>.json`.
Each release's `info.version` is inferred from its tag, stripping a leading `v`;
`latest_release_info.version` comes from the newest metadata-bearing release by
stored `release_date` (pak asset update time or DLL release publication time).
Missing or null versions are filled; matching versions are
preserved. Packages use the same model serializer as registration: four-space
indentation for mods and two spaces for plugins, with schema defaults and
dependency compatibility aliases normalized in the usual way. Release contents
are preserved; indexes are unchanged. No downloads occur.

The shared serializer sorts object keys alphabetically at every nesting level;
array order is preserved. Older records receive a one-time ordering normalization
when rewritten, after which key order is independent of model field order.

All packages are checked before writing. Invalid tags, conflicting versions, or
inconsistent latest metadata abort the migration. Writes use the registry's
atomic file replacement and rollback on write errors; this is not a crash-safe
multi-file transaction. Stop registry writers and run on a clean branch or backup.
Review the diff and run normal registry validation before publishing. Repeating
the migration leaves already migrated files unchanged.

Before publishing a migrated registry, check that your clients accept the
added `version` fields. See the [launcher compatibility issue](https://github.com/Chiv2-Community/UnchainedLauncher/issues/183).

## Optional automated publishing

The registry works with manually opened registration issues. To automate them,
deploy [automated-registry-gateway](automated-registry-gateway.md) on an HTTPS
server and let publishers use `actions/automated-publish`. Both are optional.
The gateway authenticates publishers with GitHub OIDC and creates issues using
your GitHub App. The issue workflow above processes those requests unchanged.
