# Registry action

The root Docker action registers, removes, or validates entries in a checked-out
registry. It runs on Linux and edits workspace files. Commit changes through a
reviewed PR. Failures fail the step.

Outputs: `result` (command log), `failed` (`true` or `false`). Read log outputs
through environment variables, not inline shell interpolation.

| Input | Type | Default | Example | Description |
|---|---|---|---|---|
| `command` | enum (`add-package-release`, `add-dll-release`, `remove`, `validate`) | Required | `add-dll-release` | Registry operation |
| `repo_url` | string | Empty | `https://github.com/Owner/Plugin` | Required for registration and removal |
| `release_tag` | string | Empty | `v1.0.0` | Exact published tag; required for registration |
| `release_asset_name` | string | Empty | `Plugin.dll` | Exact DLL asset name; required for ambiguous DLL releases |
| `github_token` | string | `github.token` | `${{ secrets.GITHUB_TOKEN }}` | Token with read access to source repositories |
| `dry_run` | boolean | `false` | `'true'` | Check an operation without writing files |
| `verify_dll_downloads` | boolean | `false` | `'true'` | Download DLLs and check recorded hashes/sizes on `validate` |
| `log_level` | enum (`DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`) | `INFO` | `DEBUG` | Logging verbosity |
| `registry_path` | string | `./registry` | `./registry` | Repository records directory |
| `package_db_path` | string | `./package_db` | `./package_db` | Pak database directory |
| `dll_db_path` | string | `./dll_db` | `./dll_db` | Plugin database directory |

Check out the registry before calling the action. `release_asset_name` here
corresponds to `dll_file` in a [registration issue](README.md#issue-payload),
`asset_name` in [automated publish](../plugin/release-requests.md) and
`--dll-file` on the CLI.

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: Chiv2-Community/zero-infra-mod-registry@v1
    with:
      command: add-dll-release
      repo_url: https://github.com/Owner/Plugin
      release_tag: v1.0.0
      release_asset_name: Plugin.dll
```

## CLI

Install [uv](https://docs.astral.sh/uv/) and check out the tools and the
registry side by side. From the **tools** directory, export a GitHub token
with read access to the release repositories as `GITHUB_TOKEN`. Even local
`validate` constructs a GitHub client. Keep tokens out of shell history.

Set `registry` to the path to your registry checkout. Missing index files
can look like an empty registry. Check the paths before trusting a successful
exit. This shell function passes all three global paths before the subcommand:

```sh
registry=../C2ModRegistry
registry_cli() {
  test -f "$registry/package_db/mod_list_index.txt" || return 1
  test -f "$registry/dll_db/plugin_list_index.txt" || return 1
  uv run --locked zero-infra-mod-registry \
    --registry-path "$registry/registry" \
    --package-db-path "$registry/package_db" \
    --dll-db-path "$registry/dll_db" "$@"
}
LOG_LEVEL=INFO registry_cli validate
```

Expect `Validation complete!` and exit code 0. To also fetch registered DLLs
and verify their hashes and sizes, use `registry_cli validate --verify-dll-downloads`.
Use `registry_cli --help` or `registry_cli add-dll-release --help` for usage.

| Option | Example | Default | Description |
|---|---|---|---|
| `--registry-path` | `./registry` | `./registry` | Repository records directory |
| `--package-db-path` | `./package_db` | `./package_db` | Pak database directory |
| `--dll-db-path` | `./dll_db` | `./dll_db` | Plugin database directory |
| `--dry-run` | `--dry-run` | Disabled | Check an operation without writing files |

To preview a registration, substitute the real repository, tag and filename.
Dry runs still fetch release assets. Pak registration runs `bin/UnchainedScanner`
from the tools checkout; set `UNCHAINED_SCANNER_PATH` to override it.

```sh
registry_cli --dry-run add-package-release https://github.com/Owner/Mod v1.0.0
registry_cli --dry-run add-dll-release https://github.com/Owner/Plugin v1.0.0 --dll-file Plugin.dll
```

To write records, run the selected command without `--dry-run` on a clean
registry branch. Validate again and inspect `git -C "$registry" status --short`
and the changed records before submitting a PR.

**Removal:** `remove` deletes the pak package file for **all** its releases.
It leaves the index entry behind. Check dependents, reconcile the index and
repository records, and revalidate before publishing. It cannot remove a DLL.

For Docker, build `docker build -t registry-tool .` from the tools directory,
then mount the **registry** checkout:

```sh
docker run --rm -e GITHUB_TOKEN -v "$(realpath "$registry"):/github/workspace" \
  -w /github/workspace registry-tool validate --verify-dll-downloads
```
