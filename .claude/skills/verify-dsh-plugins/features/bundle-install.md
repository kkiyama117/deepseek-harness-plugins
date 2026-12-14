# Install a bundle into a profile

A user adds one of this repository's bundles to a DSH profile. After that, the bundle's rows mount when the profile boots and appear as active plugins in the web UI's plugin inventory. DSH refuses a bundle whose version requirements do not accept the running DSH.

## Sub-features

- `install-cli` adds a source directory or release archive to a profile with `dsh plugin`.
- `install-compose` lists the bundle's rows in the composed profile tree.
- `install-active` makes every row of the bundle `active` in the running web host.
- `install-headless-pending` leaves web-only rows `pending` in the headless profile, with a printed warning.
- `install-refused` rejects an incompatible bundle and leaves the profile as it was.

## How to get to it (user POV)

- Run `dsh plugin --profile <web|headless> add <link:dir | file:archive.tgz>` in a terminal. Without a `link:` or `file:` prefix, start a path with `/`, `./`, or `../`: a bare `plugins/<name>` is read as a GitHub repository and fails with `ERR_PNPM_GIT_RESOLVE_FAILED`.
- Run `dsh --profile <p> --dump-config` to see the composed tree.
- Open the web UI and choose `Plugins` in the sidebar. The bundle is listed under `Installed plugins`.

## Driving it with dshv

Preconditions:

- A package directory under `plugins/`, or an archive, whose DSH requirements accept the checkout's version (`engines.dsh` if the manifest has it, otherwise its `@deepseek-ai/dsh` and `@deepseek-ai/dsh-*` peer ranges).
- The bundle inserts at least one top-level row that names the package or one of its subpaths.
- To test an archive when `releases/` has none, pack one outside the repository: `python3 bin/pack-local-bundle.py plugins/<pkg> <scratch-dir>/<name>.tgz`.

- **Install.** Run `dshv up plugins/<pkg>` (or the archive's path). Exit code 0; the JSON has `"run"` and `"doctor": {"ok": true}`.
- **Composed tree.** Run `dshv exec "$RUN" -- dsh --profile web --dump-config`. The output has a `# == <package name>` section listing the rows the bundle inserts. A section whose rows a later layer changed is headed `# == <origin>, patched by <layer>`.
- **Active in the host.** Run `dshv doctor "$RUN"`. `checks` has an `include:<row id> is active` entry with `"ok": true` for every row whose module is the package or a subpath of it, including rows inside a group, which are named `include:<group id>:<row id>` (from source, not driven). Other rows are checked only for `failed`; rows nested in an agent preset are not checked.
- **Visible in the UI.** Run `dshv web "$RUN" click --role button --name Plugins`, then `dshv web "$RUN" snapshot`. Under `Installed plugins` the bundle's title has a checked `Enable <title>` switch.
- **Headless pending.** Run `dshv headless "$RUN" "Say hello"`. `text` is `mock response recovered`. For web-only rows, `warnings` has `dsh: warning: 1 entry did not activate` (`entries` for more than one) and one `<row id> (<row module>): pending (waiting for service: <name>)` line per pending row.
- **Refused install (`install-refused`).** Run `dshv up` with a package that does not accept the checkout's version (on DSH `0.2.2-rc.1`, `plugins/dsh-pi-ai-server-recovery`). It exits 1 with `dsh: installation rejected: Plugin <name>@<version> is incompatible with dsh <version>: …`, followed by `dsh: nothing was installed.` for a directory or `dsh: restored package.json, pnpm-lock.yaml, and node_modules.` for an archive. Remove the run with the `dshv down <run>` command the error ends with.

## Gotchas

- `dsh plugin add link:` prints a peerDependencies warning for `@deepseek-ai/cordis`. It is harmless when doctor shows the rows active.
- The version exemption (`dsh plugin --profile <p> allow-version <pkg>@<ver> --dsh-version <ver> --accept-risk`) cannot be applied through `dshv up`, which creates fresh profiles. A bundle installed earlier and booted on a version it does not accept is skipped with `dsh: skipping profile bundle` (from source, not driven).
- `dshv up` fails doctor with `<name> has rows in the web profile` for a bundle that installs but inserts no row of its own, such as `plugins/dsh-prompt-compact` with its empty patch.
- `link:` tests the working tree, including uncommitted edits. Pass the `.tgz` to test what will ship.
- Rows that inject a web-only service (for example `workspaceRegistry`) stay `pending` in headless by design. That is not a failure of this feature.
