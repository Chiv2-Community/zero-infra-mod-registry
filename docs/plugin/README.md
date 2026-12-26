# Plugin integration

1. Add [`plugin.json`](../../schemas/plugin.schema.json) at the repository root.
   Include `name`, `description` and at least one author. `plugin_dependencies`
   and `mod_dependencies` default to empty lists. Set `target` to `server`,
   `client`, or `shared` (default).
2. Commit the file and [validate metadata](#metadata-workflow) before tagging.
3. Tag a semantic version release and upload the DLL. A release-asset
   `plugin.json` overrides metadata committed at the tag.
4. Open a [registration issue](../registry/README.md#issue-payload) manually or use [automated publish](release-requests.md).
   The automated action and gateway are optional. Each version requires registry
   maintainer approval. Publish a new version when DLL contents change.

For a server-only DLL with no dependencies:

```json
{
  "name": "Practice Timer",
  "description": "Reports round times to the host.",
  "authors": ["Your name"],
  "target": "server"
}
```

If several DLLs are attached, select one by exact, case-sensitive asset name.
Use `dll_file` in the issue or `asset_name` in automated publish. A release
with a pak and a DLL needs a separate request for each kind.

## Version

Release tags must be SemVer, optionally prefixed with `v`. Prerelease and build
metadata are supported, for example `v1.2.3-rc.1+build.42`.

`plugin.json` accepts an optional `version` string, preserved in registry metadata.
When provided, it must be an unprefixed semantic version matching the release tag
after stripping its leading `v`. A `v` prefix in the metadata version is rejected.
Prerelease and build identifiers must match too.
Mismatches fail during ingestion before DLL download. If omitted, `info.version`
stays absent on registration. The release tag still identifies the version.
The metadata validation action has no release tag to compare against.

## Metadata workflow

The action checks metadata schemas and dependency versions against the registry.
Use Linux runners and register dependencies first. The standalone workflow
below reports results on pushes and pull requests. To block publication on
failure, include the `validate` job in your release workflow and set
`needs: validate` on the publishing job in that same workflow.

The action installs Python through uv and reads dependency records from a
checkout at `.metadata-validation-registry`. It fails if neither metadata file
exists.

| Input | Type | Default | Example | Description |
|---|---|---|---|---|
| `plugin_file` | string | Auto-detect root `plugin.json` | `plugin.json` | Plugin metadata path |
| `mod_file` | string | Auto-detect root `mod.json` | `mod.json` | Pak metadata path; also validated when present |
| `registry_repository` | string | `Chiv2-Community/C2ModRegistry` | `Chiv2-Community/C2ModRegistry` | Dependency registry owner/repository |
| `registry_ref` | string | `main` | `main` | Registry branch, tag or commit SHA |
| `registry_token` | string | `github.token` | `${{ secrets.REGISTRY_READ_TOKEN }}` | Read access token; supply one for private registries |

Save as `.github/workflows/metadata.yml`:

```yaml
name: Validate plugin metadata
on: [push, pull_request]
permissions:
  contents: read
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: Chiv2-Community/zero-infra-mod-registry/actions/validate-metadata@v1
        with:
          plugin_file: plugin.json
```
