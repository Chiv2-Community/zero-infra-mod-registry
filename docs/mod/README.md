# Mod integration

1. Add [`mod.json`](../../schemas/mod.schema.json) at the repository root. Include
   name, description, authors and dependency declarations required by the schema.
2. Commit the file and [validate metadata](#metadata-workflow) before tagging.
3. Publish a semantic version tag and attach exactly one file ending in lowercase `.pak`. A release-asset
   `mod.json` overrides metadata committed at the tag. The registry scans pak
   assets to generate manifests.
4. Submit a [registration issue](../registry/README.md#issue-payload) for each
   published release. Each version needs separate maintainer approval.

For a mod without dependencies, start with:

```json
{
  "name": "Practice Yard",
  "description": "A small practice map.",
  "authors": ["Your name"],
  "mod_dependencies": []
}
```

The registry supplies `repo_url` and scans the pak for maps and blueprints.
For media, use `icon_url` and an array of screenshot URLs in `image_urls`.

## Version

Release tags must be SemVer, optionally prefixed with `v`. Prerelease and build
metadata are supported, for example `v1.2.3-rc.1+build.42`.

`mod.json` accepts an optional `version` string, for example `"version": "1.2.3"`.
The registry preserves it in release metadata and `latest_release_info`. During
ingestion, omitted versions are inferred from the release tag without its leading
`v`. Existing stored metadata without a version remains readable. When provided,
it must be an unprefixed semantic version matching
the release tag after stripping its leading `v`. A `v` prefix in the metadata
version is rejected. Prerelease and build
identifiers must match too. Mismatches fail before pak download or scanning.
The registry matches dependency requirements against release tags. For pak
`latest_release_info`, it uses the newest pak asset update time, which may
differ from the order of the version numbers.
The metadata validation action has no release tag to compare against.

## Dependencies and backward compatibility

Use `mod_dependencies` for pak mods and `plugin_dependencies` for DLL plugins.
`mod.json` also accepts `dependencies`, a deprecated alias of `mod_dependencies`.
`mod_dependencies` is required when `dependencies` is absent. Use
`"mod_dependencies": []` for mods with no pak dependencies.
If both are present, their lists are combined, deduplicating repository/version
pairs case-insensitively by repository URL.

Each dependency has a `repo_url` such as `https://github.com/Owner/Library`
and a `version` requirement such as `1.2.3`, `^1.2.3` or `>=1.2.3,<2.0.0`.
Register a matching version before validating the dependent mod.

Serialized pak releases and `latest_release_info` include both `mod_dependencies`
and an identical `dependencies` list for older clients, including when empty.
`plugin_dependencies` remain separate; they are never copied to `dependencies`.
Existing registry files receive the alias when rewritten, not by validation alone.

## Metadata workflow

The action validates metadata schemas and registered dependency versions.
The standalone workflow below reports results on pushes and pull requests.
To block a release on failure, include the `validate` job in the release
workflow and set `needs: validate` on its publishing job. For all options, see the
[metadata action inputs](../plugin/README.md#metadata-workflow).

| Input | Type | Default | Example | Description |
|---|---|---|---|---|
| `mod_file` | string | Auto-detect root `mod.json` | `mod.json` | Pak metadata path |
| `registry_repository` | string | `Chiv2-Community/C2ModRegistry` | `Chiv2-Community/C2ModRegistry` | Dependency registry owner/repository |
| `registry_ref` | string | `main` | `main` | Registry branch, tag or commit SHA |

Save as `.github/workflows/metadata.yml`:

```yaml
name: Validate mod metadata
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
          mod_file: mod.json
```

## Automated publish (optional)

The action authenticates to your registry's gateway using GitHub OIDC. The gateway
checks the published pak asset and opens or reuses a registry issue. Registry
processing creates an approval PR. No custom publisher secret is required. See
[all release-request inputs and retry behavior](../plugin/release-requests.md).

This action and `automated-registry-gateway` are optional. Publishers can open
registration issues manually instead.

| Input | Type | Default | Example | Description |
|---|---|---|---|---|
| `kind` | enum (`plugin`, `mod`) | Required | `mod` | Select pak registration |
| `endpoint` | string | Empty | `https://registry.example.com/registrations` | Your registry's HTTPS gateway URL |
| `release_tag` | string | `github.ref_name` | `v1.0.0` | Published semantic version tag; must match the workflow tag |

Add this job to your release workflow. Use your publishing job name in `needs`:

```yaml
request-registration:
  needs: publish-release
  runs-on: ubuntu-latest
  permissions:
    contents: read
    id-token: write
  concurrency:
    group: registry-release-${{ github.ref }}
    cancel-in-progress: false
  steps:
    - uses: Chiv2-Community/zero-infra-mod-registry/actions/automated-publish@v1
      with:
        endpoint: https://registry.example.com/registrations
        kind: mod
```

For manual requests, use the [registry issue payload](../registry/README.md#issue-payload).
