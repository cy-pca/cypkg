# Roadmap

Every milestone ends with the same documents running in three places, against
a local `cvcpkg server` or the dev registry:

- **stock** `ari` with the FTXUI backend;
- **stock** `ari` with the tvision backend;
- ari's xterm.js page in the browser (FTXUI on wasm).

**The terminal is the primary target.** A feature isn't done until it works in
both backends and an `ari snapshot` test covers it. The browser runs the same
terminal UI, so there is no separate browser design. Where the web pages draw
something graphical, such as the downloads chart, the terminal draws it with
half-block or braille cells.

Because the client is documents only, any feature it needs from a host has to
be a **generic** Ariadne feature in libcvc, available through host flags or the
document itself. Those features are the L-items below. Most of them are the
same features nicotina needs, and they keep nicotina's numbers. Server-side
work on cvcpkg is tracked as C-items in
[cy-pca/cvcpkg](https://github.com/cy-pca/cvcpkg).

## libcvc features the client needs

| # | Feature | Status | Needed by |
|---|---------|--------|-----------|
| L1 | Hosts can turn on the HTTP verbs and the `http(s)://` URI handler, with an origin allowlist that denies by default (`--net-allow`) | transfix/libcvc#888 merged | M0 |
| L2 | Host-owned credentials: a Bearer header for bound origins only, a token captured from a reply and redacted, and optional 0600 persistence. Tokens never enter state | transfix/libcvc#888 merged | M2 |
| L2a | Use L2 with cvcpkg's tokens: several fields captured per reply (the access and refresh tokens), a stored credential as a form value (for the refresh at `/v1/auth/token`), and `--credential-env NAME=VAR` for a `cvctok_` token | transfix/libcvc#895 open | M2 |
| L3 | `json-parse` / `json-encode`, so documents can read REST replies | transfix/libcvc#883 open | M0 |
| L4 | The HTTP verbs work on the single-threaded wasm page (`-sASYNCIFY`, no pthreads), so the browser needs no COOP/COEP. #895's CI runs a sign-in, a refresh and a fetch from the single-threaded wasm `ari` under node.  Now run in headless Chrome through #887's page by `tests/browser.mjs` | works in Chrome; tested in CI | M0 (browser) |
| L5 | A scrolling, virtualized list or table, wrapped text, and a filter box, in **both terminal backends** and FTXUI on wasm | open | M0 |
| L6 | A general WebSocket client, natively and in wasm: `ws-open`, `ws-send`, `ws-poll`, `ws-recv`, `ws-close` (async verbs, not signals) | transfix/libcvc PR open | M1 |
| L8 | ari's xterm.js page runs `?src=<same-origin .ari URL>`, with host flags taken from `ariadne.config.json` | transfix/libcvc#887 merged; cypkg's browser job uses it | M0 (browser) |
| L10 | ari's xterm.js page as a cvcpkg package, so a registry can serve it | done: the single-threaded `arigl-web` package ships it from 3.7.8 (transfix/libcvc#952); cypkg's browser job installs it | M5 |
| L11 | Terminal helpers: copy to the clipboard with OSC 52, OSC 8 hyperlinks, and a half-block QR code for the pairing URL | open | M2 |
| L12 | Testing: `(quit code)` sets the host's exit status, `(assert cond [message])`, and an `ari test` command | transfix/libcvc#896 open (issue #894) | M0 tests |
| L13 | Functions a document defines once and hands to the documents it loads, so logic can live in modules and be unit-tested | transfix/libcvc#900 open (on #896) | M0 tests |
| L14 | A `load:`ed module runs its own `on_tick` (today only its `init` runs), and a `link:` hole exposes the subtree under the node it names (today only that node) | transfix/libcvc#904 and #905 open; cypkg's views and request loops are modules on them | M1 |
| L15 | A combo's `on:` fires after a change | transfix/libcvc#902, merged; the filter combos ask for the search in their `on:` | none (done) |
| L16 | (agenda, not planned) file descriptors as state channels or streams | agenda | |
| L17 | `(sha256-hex x)` and `(random-token n)` (OS CSPRNG) builtins, for device pairing's verifier | transfix/libcvc#911 open; cypkg pairs with it | M2 (pairing) |
| L18 | `has?` inside a `load:`ed module (today a NameError), so a module can guard an optional host function itself. cypkg asks in `main.ari` and passes the answers through an `auth` hole | transfix/libcvc#912 open | none (worked around) |
| L19 | Requests in the single-threaded browser `ari` that never resume (about 1 run in 3, before and after #914) | reported to the L4 session | M0 (browser) |
| L20 | A table: a header row over rows of cells in one grid (`type: table`), where a click on a header sorts by its column (ascending, then descending) and the columns' seams drag in every row, with the widths kept; and `collections.sort-by`, a stable, natural sort of rows by a field. Part of L5: it neither scrolls nor virtualizes its rows | transfix/libcvc#1614, merged, in 4.0.11; cypkg's four tables use it | none (done) |
| L21 | `cvc://components/paged_table.ari`, a shipped component any document can import: its functions sort and page rows a document holds into a `type: table` (`table-set-rows`, `table-resort`, `table-turn`) and keep a server's pages in an LRU page cache with a time to live (`table-cache-*`), and its `paged_table` unit is the document's table over a Prev / Next pager. cypkg's search and package builds, and the Builds and Activity pagers, moved their own copy of this onto it | transfix/libcvc#1631, merged, in 4.0.12; cypkg's search and package tables and the Builds and Activity pagers use it | none (done) |
| L22 | A table that fills its window (`fill: true`): its columns share a wider window's width in proportion to their widths, its rows run down to what the window draws after them, and the rows that fit are written to `tree.<id>.fit`, which `paged_table`'s `table-fit` pages by. And under ImGui a window that fits its content resizes by an edge or its corner, as under FTXUI and tvision | transfix/libcvc#1784, merged, for 4.0.15; cypkg's four tables fill their windows, and each page is the rows that fit | none, once 4.0.15 is out |

`ari` itself is already packaged. The xterm.js page has been live since
transfix/libcvc#710.

## cvcpkg features the client needs

| # | Feature | Needed by |
|---|---------|-----------|
| C1 | The registry serves `tools/site.sh`'s output at `/apps/cypkg/` with a strict CSP, as `tests/registry/fixture_registry.py --site` does: ari's page, cypkg's documents and `web/ariadne.config.json` (`--net`, `--server {origin}`) | later; Joe isn't ready to put it on cvcpkg.org, so GitHub Pages hosts it for now (C5) |
| C5 | cvcpkg.org allows `https://cy-pca.github.io` in `CVCPKG_CORS_ORIGINS`, so the GitHub Pages build (https://cy-pca.github.io/cypkg/, `web/ariadne.config.pages.json`) can call its API. Today's CORS doesn't list it: the preflight is a 400, and GETs carry no `Access-Control-Allow-Origin` | M0 (browser) |
| C2 | Check that every action the web pages do through cookie forms also has a Bearer JSON endpoint. Tokens, org members and admin stats do (`/v1/tokens`, `/v1/orgs/{slug}/members`, `/v1/admin/*`). Add the ones that don't | M3 |
| C3 | The `cypkg` recipe. It lives in this repo (`recipes/cypkg/`), as libcvc's do, and builds; `.github/workflows/publish.yml` publishes it under cy-pca (`ari >=4.0.15`) | M5 |
| C4 | One package's dependencies and dependents. `/v1/deps` returns the whole catalog's graph (1.75 MB on cvcpkg.org), which is too much to fetch for one package page. For now the package page shows nothing for dependencies | M1 |
| C6 | `/v1/search?sort=<key>` (or `-<key>`): every match ordered by one key before it is paged, versions in version order, the sort echoed in the reply, a 422 for a key it lacks. The search table's headers send it | cy-pca/cvcpkg#652, merged; live on cvcpkg.org since 2026-11-28 | none (done) |
| C7 | A sort on `/v1/builds` and `/v1/activity`. They page newest first with no sort parameter, so the Builds and Activity windows' headers don't sort (a header could only sort the page on screen) | later |

## Milestones

- **M0, browse** (in progress; see M0 status below): anonymous and read-only. Search with the web page's
  filters; a package page with versions, variants, dependencies and the
  `cvcpkg install` lines. Works in FTXUI, tvision and the browser. Ship the
  `bin/cypkg` launcher with `--server` and `--tvision`. Add `ari snapshot`
  tests to CI. Measure the wasm page's size and time to first frame.
- **M1, live:** builders, the paged build list, a build's details with a live
  log tail, and the activity feed, all over `/v1/live/ws`. Fall back to
  polling on close code 4004. Also orgs, tags and the recipe list.
  - **Done:** the menu bar's View menu opens Builders, Builds (by status,
    paged) and Activity windows. Each module follows `/v1/live/ws` while its
    window is open: builders and jobs change in place, a new job or event
    reloads. Without a feed (no `ws-*` verbs, `--live off`, or close 4004/4001)
    it polls about every 10 s, and tries the feed again then.
  - **Still to do:** a build's details and log tail (the `log` topic).
- **M2, sign in:** a pairing code (`/v1/auth/device`), shown as a URL, a code
  and a QR code. Also: a pasted `cvctok_` token, `whoami`, private orgs, and
  refresh when a session expires. Persistence is native only; in the browser
  the session lasts as long as the page.
  - **Started:** API-token sign-in through `bin/cypkg --token-env VAR`
    (`--credential-env` from transfix/libcvc#895). The Account window shows
    whoami, and Sign out drops the token. Every request sends it, so private
    orgs show in search.
  - **Pairing works:** Sign in with a browser shows the code and URL, polls,
    and captures the session's access and refresh tokens into the host; the
    launcher remembers it between runs (`--no-remember` to not). Sign out
    revokes the session. It's in cypkg#6 and needs transfix/libcvc#911.
  - **Still to do:** refreshing an expired session with the stored refresh
    token, and a QR code for the URL (L11).
- **M3, act:** publisher actions on builds: cancel, pause and resume. Mint
  and revoke tokens, list and revoke sessions, and manage org members. Browse
  a recipe's files and show the downloads chart.
- **M4, admin:** registry stats, health, the audit log, principals, and
  approving token requests.
- **M5, ship:** publish the cvcpkg recipe for every platform `ari` is
  packaged for. cvcpkg.org serves `/apps/cypkg/`. CI runs an end-to-end
  smoke test against a local registry.
- **M6:** the same documents in `arigl`. They need nothing terminal-only and
  run as they are: the browser site offers `arigl` beside the two terminals
  (`arigl-web` 4.0.9), and CI checks that it starts and searches. The main
  window has no size: it fits what it shows, in every host. Left: an `arigl` walk in CI, and
  sizes for the other windows that suit a desktop as well as a terminal.

## M0 status

Done, and checked with an `ari` built from libcvc master (#888 merged) plus #883:

- `share/cypkg/`: `main.ari` composes two modules, `search.ari` and
  `package.ari`. Each owns its state and requests, with views from
  `views.ari` and logic from `lib.ari`. **Search:** a query and the platform, arch and link
  filters, paged 10 rows at a time, sent with `facets=true` so that the
  package count covers every match. The results are a table (L20) whose
  headers sort every match on the registry (C6), and the pages fetched are
  cached (16 pages, 5 minutes each), so paging back or a sort seen before
  makes no request. **Package page:** description, latest
  version, license, homepage, tags, the `cvcpkg install` line, and its builds
  a page at a time, in a table that sorts them all in cypkg. Results are build
  rows, as on the web page. The Builds and Activity windows' tables resize but
  don't sort (C7).
- `bin/cypkg` and `bin/cypkg.cmd`. Each allows only the registry's origin
  (`--net-allow`). `cypkg.cmd` has not been run on Windows.
- The test layers in the README's Tests section, all passing:
  - 8 static checks;
  - 6 view units;
  - 16 `ari test` function tests;
  - 17 `ari test` module tests, each module mounted alone;
  - 21 snapshots;
  - 24 interactive steps across both backends;
  - 1 live contract check.
- Checked by hand:
  - FTXUI and tvision in a 100x30 tmux pane: typing a query, Enter to search,
    Tab to a row's Open, and Back;
  - both views against https://cvcpkg.org.

What the tests found and fixed:

- A filter change didn't re-run the search (L15).
- A long name ran into the next column.
- A 1-byte build showed as "0 KB".
- Bad JSON, a reply of the wrong shape, or null fields stopped the request
  program.
- cvcpkg.org answers an unknown package with 200 and no builds, not 404. The
  fixture had assumed 404.

To do for M0:

- **CI: `.github/workflows/test.yml`.** It runs the packages from cvcpkg.org:
  `ari` (3.7.6 is the first with what cypkg uses) and, for the browser,
  `arigl-web` (3.7.8 is the first).
- **The browser path: works.**
  - `tools/site.sh` assembles `/apps/cypkg/`; `web/ariadne.config.json` sets
    `--net` and `--server {origin}`.
  - `tests/browser.mjs` passes 7 steps in headless Chrome under a strict CSP,
    and CI's browser job runs it on the `arigl-web` package's page.
  - Measured locally: `arigl-web` 3.7.8's `ari.wasm` is 23.8 MB raw, 7.7 MB
    gzipped. It's the full build, with image and mesh I/O cypkg doesn't use;
    the lean page CI built before was 8.8 MB raw, 3.1 MB gzipped. xterm.js is
    0.4 MB. On that lean page the first search results showed 3.7 s after
    navigation (headless Chrome, localhost, cold).
  - GitHub Pages hosts it for now: CI deploys `main`'s tested page to
    https://cy-pca.github.io/cypkg/ with `web/ariadne.config.pages.json`.
    It needs cvcpkg.org's CORS to allow that origin (C5).
  - Left: C5, and later a registry serving it (C1).
- **Wrapped text (L5).** Until it lands, long descriptions are cut at 89
  characters.
- **Tables (L20, L21, C6).** The tables need `type: table`
  (transfix/libcvc#1614, in `ari` 4.0.11) and the `paged_table` component
  (transfix/libcvc#1631, in 4.0.12), and the search's sort needs
  cy-pca/cvcpkg#652 on the registry; a registry without it ignores the
  sort, which the search then says. cvcpkg.org runs #652, and
  `tests/integration.sh`'s `CVCPKG_REF` (d7c70288) has it.
