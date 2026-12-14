# Generic icons for open-in-app targets

The web UI's `Open in` menus show an icon for each local application. For the configured application ids (`filemanager`, `cursor`, and `vscode` by default), this bundle always serves a generic SVG, even when DSH could provide the application's own icon. Every other id keeps DSH's response. It answers authenticated GET requests only.

## Sub-features

- `icon-get` returns `200` with `image/svg+xml` and `cache-control: private, max-age=3600` for each configured id.
- `icon-auth` returns `401` without the web session cookie and `403` for an untrusted `Origin`. This check comes before the method check.
- `icon-method` returns `405` with `allow: GET` for other authenticated methods.
- `icon-other` leaves every other id with the upstream response: `200` with `cache-control: public, max-age=3600`, or `404`.

## How to get to it (user POV)

- Right sidebar, with a session in a workspace: `Open right sidebar`, `Workspace files`, then `More ways to open`. This works before the first message.
- Session header, after a message was sent: `More actions`, then `Open in`.
- Session row, after a message was sent: `Session actions for <title>`, then `Open in`.
- Open `<WEB_ORIGIN>/open-in-app/icon/cursor` in the authenticated browser tab.

The browser fetches `/open-in-app/icon/<id>` for the applications these menus show.

## Driving it with dshv

Preconditions:

- `dshv up plugins/dsh-open-in-app-icons` and doctor shows `include:local-open-in-app-icons` active. The manifest allows DSH `0.2.1-rc.3 || 0.2.2-alpha.2 || 0.2.2-rc.1`.
- For the menu steps, `dshv web "$RUN" fetch /open-in-app/apps` lists `cursor` or `vscode`.

- **Authenticated GET.** Run `dshv web "$RUN" fetch /open-in-app/icon/cursor`. `status` is `200`, `contentType` is `image/svg+xml; charset=utf-8`, `cacheControl` is `private, max-age=3600`, and `start` begins with `<svg`. Repeat for `vscode` and `filemanager`.
- **Unauthenticated.** `U=$(dshv state "$RUN" webOrigin)/open-in-app/icon/cursor`. `curl -s -o /dev/null -w '%{http_code}' "$U"` prints `401`. Adding `-H 'Origin: https://untrusted.invalid'` prints `403`.
- **Wrong method.** Run `dshv web "$RUN" fetch /open-in-app/icon/cursor --method POST`. `status` is `405` and `cacheControl` is `no-store`. `fetch` does not print `allow`; to see `allow: GET`, sign `curl` in and repeat: `JAR=$(dshv state "$RUN" run)/home/cookies.txt; curl -s -o /dev/null -c "$JAR" "$(dshv state "$RUN" webUrl)"; curl -s -D - -o /dev/null -b "$JAR" -X POST "$U"`.
- **Unconfigured id.** `dshv web "$RUN" fetch /open-in-app/icon/no-such-app` returns `404`. Fetching an id that `/open-in-app/apps` lists but the bundle does not configure returns `public, max-age=3600` (or `404`), never `private`.
- **Add a workspace.** Make a directory under `$(dshv state "$RUN" run)/home` with one file in it, and add it as in [workspace-attach.md](./workspace-attach.md).
- **Right sidebar menu.** Run `click --role button --name "Open right sidebar"`, `click --role button --name "Workspace files"`, `click --role button --name "More ways to open"` (each as `dshv web "$RUN" …`). `snapshot --role menu` lists menuitems such as `Cursor (default)` and `VS Code`; `screenshot open-in-app-icons/menu.png`. Cursor and VS Code show the generic arrow. Close with `press --role menu --key Escape`, then `click --role button --name "Collapse right sidebar"`.
- **Session menus.** Send a message: `fill --role textbox --name "Describe what you want to build" --value "Say hello"`, then `click --role button --name "Send message"`. Run `click --role button --name "More actions" --exact` and `click --role menuitem --name "Open in" --exact`; the submenu lists `Cursor` and `VS Code`. Run `open --reload`, then `click --role button --name "Session actions for"` and `click --role menuitem --name "Open in" --exact` for the same submenu from the sidebar row.

## Gotchas

- Never click an application in these menus, or the `Open in <app>` button: that asks DSH to launch the real application on the operator's machine.
- A screenshot alone does not prove the bundle: DSH draws a similar arrow when an icon fails to load (from source). The proof is the `private, max-age=3600` response.
- Application detection is not isolated by `dshv`: the menus list what is installed on the machine. `filemanager` did not appear in the isolated run, so prove it with the direct GET. If neither Cursor nor VS Code is listed, report the menu steps as unreachable, not verified.
- A new draft session has no `More actions` button and its sidebar row has no `Session actions` button.
- The run's browser caches the image for an hour, so a repeated `dshv web fetch` may be served from cache. After changing the config, start a new run instead of fetching again.
