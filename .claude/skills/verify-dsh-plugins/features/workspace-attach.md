# Headless sessions join a web workspace

A user runs `dsh --profile headless` from a directory that is a workspace in the web UI, with `DSH_WORKSPACE_ID=cwd` (or a workspace id). The session then appears under that workspace in the web sidebar instead of under `Ungrouped`. Without the variable, nothing changes. The web host attaches the session when it next scans the requests, which it does when the request directory changes and every 30 s; the recipes allow a minute.

## Sub-features

- `attach-cwd` attaches when `DSH_WORKSPACE_ID=cwd` and the run's cwd equals a workspace path.
- `attach-id` attaches when `DSH_WORKSPACE_ID=<workspace id>` names an existing workspace and the run's cwd is that workspace's directory.
- `attach-none` does nothing when the variable is unset or empty (the control).
- `attach-reject` replaces the hint with `<sessionId>.rejected.json` (`{hint, reason, at}`). The reason is `unknown-workspace` (no workspace has that id), `no-workspace-for-cwd` (`cwd` form, no workspace at that path), `attach-failed` (the cwd is not the named workspace's directory, or is not a directory the host can resolve), `malformed-hint`, or `expired` (still not attachable 600 s after the hint was written, by default). A rejected hint is not retried.

## How to get to it (user POV)

- In the web UI, choose `Add workspace`, then `Edit path`, type the directory, press Enter, and choose `Open`.
- In a terminal: `cd <that directory>; DSH_WORKSPACE_ID=cwd dsh --profile headless "<task>"`. The bundle must be installed in both profiles: the `headless` profile writes the request and the `web` host attaches it.
- Back in the web UI, the session shows under the workspace header in the `Sessions` tree.

## Driving it with dshv

Preconditions:

- `dshv up plugins/dsh-workspace-attach` (or an archive of it), and doctor shows `include:local-workspace-attach` and `include:local-workspace-attach-producer` active.
- No workspace named `attach-project` exists yet (a fresh run). `DIR=$(dshv state "$RUN" run)/home/attach-project; mkdir -p "$DIR"`.

- **Whole journey.** Run `node .claude/skills/verify-dsh-plugins/scripts/journey-workspace-attach.mjs "$RUN"`. It prints `pass: evidence in …/workspace-attach` and exits 0. It runs the next five steps and writes the numbered files named in them.
- **Add workspace.** Run `dshv web "$RUN" click --role button --name "Add workspace"`, then with `--in "dialog=Select Workspace Directory"`: `click --role button --name "Edit path"`, `fill --role textbox --name "Edit path" --value "$DIR"`, `press --role textbox --name "Edit path" --key Enter`, `click --role button --name Open --exact`. `dshv web "$RUN" wait --in "tree=Sessions" --role treeitem --name attach-project` succeeds, and the tree shows one draft `New Session` row under it (`1-workspace-added.png`, `1-sidebar.aria.txt`).
- **Control run (`attach-none`).** Run `dshv headless "$RUN" --cd "$DIR" "Say hello"`. `finished` is true, and the session never appears in the workspace record.
- **Attach run (`attach-cwd`).** Run `dshv headless "$RUN" --cd "$DIR" --env DSH_WORKSPACE_ID=cwd "Say hello"`. Note its `sessionId`.
- **Side effect.** Within 60 s, `dshv store "$RUN" workspace` lists that `sessionId` in the `attach-project` record and not the control's id, and `$(dshv state "$RUN" run)/home/.dsh/workspace-attach-hints/` has no file for it (`4-workspace-store.json`).
- **Visible result.** Run `dshv web "$RUN" open --reload`, then `dshv web "$RUN" snapshot --role tree --name Sessions`. `attach-project` has exactly one more session row than the baseline (`5-session-grouped.png`, `5-sidebar.aria.txt`), and `result.json` has `"verdict": "pass"`.
- **By workspace id (`attach-id`).** After the journey, find the id with `dshv store "$RUN" workspace` (the key of the `attach-project` record), then run `dshv headless "$RUN" --cd "$DIR" --env DSH_WORKSPACE_ID=<id> "Say hello"`. Within 60 s its `sessionId` is in that record's `sessionIds`.
- **Through a symlink.** `LINK=$(dshv state "$RUN" run)/home/attach-link; ln -s "$DIR" "$LINK"`, then `dshv exec "$RUN" -- sh -c "cd '$LINK' && DSH_WORKSPACE_ID=cwd dsh --profile headless --json 'Say hello'"`. The first output line reports the resolved directory as `cwd`, and the session joins `attach-project`.
- **Rejected hints (`attach-reject`).** `OTHER=$(dshv state "$RUN" run)/home/not-a-workspace; mkdir -p "$OTHER"`. Run each of these, then look for `<sessionId>.rejected.json` in the hint directory within 60 s. The session is in no workspace record.
  - `dshv headless "$RUN" --env DSH_WORKSPACE_ID=no-such-id "Say hello"` gives `unknown-workspace`.
  - `dshv headless "$RUN" --cd "$OTHER" --env DSH_WORKSPACE_ID=cwd "Say hello"` gives `no-workspace-for-cwd`.
  - `dshv headless "$RUN" --cd "$OTHER" --env DSH_WORKSPACE_ID=<id> "Say hello"` gives `attach-failed`.
- **Not driven.** `malformed-hint` needs a hand-written hint, which the proof standards forbid, and `expired` takes 600 s. Both reasons are listed from source.

## Gotchas

- The default `hintRoot` is `os.homedir()/.dsh/workspace-attach-hints`, not `$DSH_HOME`. Outside `dshv`, a test run writes into the live host's hint directory. `dshv` isolates `HOME` for this reason.
- Adding a workspace in the UI also creates one draft `New Session` in it. Count rows relative to that baseline; do not expect an empty workspace. The draft row shows only while it is selected (from source).
- A workspace lists at least its first five non-draft sessions, extended through the last one (up to the 50th) that is running, has a running child, waits for the user, has an unread completion, or is current. The rest are behind a `Show <n> more sessions` button (from source).
- A headless run records the resolved (`realpath`) cwd, so a run started through a symlink to the workspace directory still matches.
- Session rows are siblings of their workspace header in the `Sessions` tree, not children. Headers carry `aria-expanded`; rows do not. Clicking a header toggles it, so read `aria-expanded` before clicking.
- A headless session against the mock is titled `Untitled` in the sidebar. Match rows by count or session id, not by title.
- With the bundle in both profiles (as `dshv up` installs it), a headless run warns that `local-workspace-attach` is pending on `workspaceRegistry`. That is expected: only the producer row acts there.
