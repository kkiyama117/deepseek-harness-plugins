# Evolve human commands

DSH Evolve watches tool failures and repeated calls. A human manages it with `/evolve` commands typed in the composer. In the default `observe` mode, no command or observation calls the LLM, and `cycle` is refused. A successful command replies with its result as JSON. The only tool the bundle gives the model is the read-only `evolve_inspect`.

## Sub-features

- `evolve-status` (`/evolve status`, or bare `/evolve`) shows the mode, whether a cycle is running, whether storage is uncertain, the daily budget and `dailyRequestLimit` (`null` unless configured), the applied revision per asset, the candidate and observation counts, and the last error.
- `evolve-candidates` lists stored candidates with their id, asset, digest, status, and validation result. A fresh install has none; the list does not depend on the mode.
- `evolve-show` (`/evolve show <id>`) prints one candidate.
- `evolve-history` lists the last 10 apply, reject, and rollback actions.
- `evolve-cycle` generates and tests a candidate, in `propose` mode only. In `observe` it replies with `[OBSERVE_ONLY]`.
- `evolve-approve` (`approve <id> <digest>`) applies a `ready` candidate.
- `evolve-reject` (`reject <id> <digest>`) marks an unapplied candidate rejected and keeps it, without changing what is applied.
- `evolve-rollback` (`rollback <asset> <revision>`) takes the currently applied revision id and restores the one before it. For an approved candidate with no earlier revision it clears the asset; the operator-configured baseline is refused with `BASELINE_REVISION`.

## How to get to it (user POV)

- In the web UI, open a session that already has a normal message, type `/evolve status` (or another verb) in the composer `Message or run a task, / commands, @ files or sessions`, and choose `Send message`. In a new session with no turn yet, the new-session view stays and shows no reply.

## Driving it with dshv

Preconditions:

- A DSH checkout that the manifest accepts. `engines.dsh` is exactly `=0.2.1-rc.3`. On any other version `dshv up plugins/dsh-evolve` exits 1 with `dsh: installation rejected: Plugin @kkiyama117/dsh-evolve@<version> is incompatible with dsh <version>` and starts nothing; remove the run with the `dshv down <run>` command the error ends with. Report the feature as unreachable with that line.
- Once it installs (run `pnpm install --ignore-workspace --ignore-scripts --config.auto-install-peers=false` in the package first if `node_modules` is missing), doctor shows `include:local-evolve` active. Doctor prints no line for `include:preset-evolve-trial` unless that row failed.
- A workspace (see [workspace-attach.md](./workspace-attach.md)) and a session with one finished turn.

- **First turn.** Send `Say hello` and wait for `mock response recovered`. Count the `request` records in `dshv logs "$RUN" mock.out --tail 1000` once the count stops growing.
- **Status.** Run `dshv web "$RUN" fill --role textbox --name "commands, @ files" --value "/evolve status"`, then `dshv web "$RUN" click --role button --name "Send message"`. An `evolve` reply with `"mode": "observe"` and `"candidateCount": 0` appears; expand it if it is collapsed, then capture a snapshot and `screenshot evolve-commands/status.png`.
- **No model call.** The `request` count is unchanged.
- **Candidates.** Send `/evolve candidates` the same way. The reply is `[]`.
- **Cycle refused.** Send `/evolve cycle`. The reply contains `[OBSERVE_ONLY]`.

## Gotchas

- Not yet executed with `dshv`: the install is refused on DSH `0.2.2-rc.1` (last tried 2026-12-14). Everything here after the refusal comes from source reading.
- The bundle's default `locale` is `ja`. It changes the command description, the error text, and the description and card title of `evolve_inspect`, not the JSON of a successful reply; the verb list shown as the input hint is the same in both languages.
- `propose` mode needs a fixed route, request limits, `dailyRequestLimit`, and at least one `evolve-` asset in a profile patch, with at least one output test for every asset, and it calls the model. The proposal must be strict JSON, so the default mock text creates no candidate.
