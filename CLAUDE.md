# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dist    # Compile TypeScript → dist/
npm start       # Run compiled app (node ./dist/index.js)
npm test        # Unit tests (node:test + ts-node, no extra deps)
```

`npm run dev` is declared in `package.json` but references `run-test.sh`, which is not in the repo — the script will fail unless someone reintroduces that file.

## Tests

`tests/*.spec.ts` run on Node's built-in test runner via `ts-node/register`, type-checked against `tsconfig.test.json`. Tests cover the pure helpers, retry classification/backoff, observer lifecycle with fake timers and Axios adapters, and RoomWorker status notifications and subscription persistence with test doubles. Tests do not contact live BGA or WeChat services. Limit test concurrency to 4 and Node heap size to 2048 MB.

Two config details matter:

- `tsconfig.json` pins `"rootDir": "src"`. Without it, adding any include outside `src/` moves tsc's inferred root to the project root and the build silently starts emitting `dist/src/index.js`, breaking both `npm start` and the Dockerfile entrypoint.
- `tsconfig.test.json` (extends the base, `noEmit`, `rootDir: "./"`) is the only config that sees `tests/`; the build config must not.

## Environment Setup

Required:

- `WORK_TOKEN` — token for `@juzi/wechaty-puppet-service` (the puppet is constructed with `tls.disable = true` and a 60s timeout).

Optional:

- `ALARM_CONTACT_ID` — WeChat contact ID that doubles as (a) the admin who can issue commands in a private chat and (b) the recipient of error alarms via `RoomWorker.sendAlarm`.
- `OB_STATE_FILE` — path of the observation-state JSON file (default `./data/ob-state.json`). `RoomWorker` persists the observed tables + subscribers (via `src/helper/obStateStore.ts`, atomic tmp-file rename) on every change and restores them once on the bot's `ready`/`login` events.
- `PLAYER_<n>_BGA_NAME` / `PLAYER_<n>_WECHAT_ID` — pair-wise BGA-to-WeChat mapping. `<n>` is any positive integer; `config.ts` scans every env var matching `^PLAYER_\d+_BGA_NAME` and looks up the matching `PLAYER_<n>_WECHAT_ID`.

There is no `.env` loader in the code — vars must already be exported in the process environment (VSCode launch config, shell, Docker `-e`, etc.).

## Architecture

WeChat bot that watches Board Game Arena (BGA) Ark Nova tables and @-mentions the active player in a WeChat room when the turn changes.

**Flow:**

1. `src/index.ts` — Builds a Wechaty bot with `@juzi/wechaty-puppet-service`, prints the login QR via `qrcode-terminal`, and on `login` instantiates a single `RoomWorker`.
2. `src/service/roomWorker.ts` — Owns all WeChat message handling.
   - Recognized commands — the command must **end** the message (case-insensitive). The start is deliberately *not* anchored, because a room message that @-mentions the bot arrives with a `@<botname>` prefix in `text()`. False triggers are kept out by requiring the mention, not by the regex:
     - `ob <tableId>` → start observing one table
     - `停止 <tableId>` / `stop <tableId>` → stop observing that table
     - `订阅 <name|id>` / `subscribe <name|id>` → follow a BGA player: every in-progress Ark Nova table of theirs is auto-observed, and a scan every `PLAYER_SCAN_INTERVAL_MS` (5min) picks up new ones
     - `退订 <name|id>` / `unsubscribe <name|id>` → stop following. **Tables already being observed are deliberately left running** — use `停止 <tableId>` for those.
   - `unsubscribe` is matched before `subscribe`: `"unsubscribe x"` ends with `"subscribe x"`, so the looser pattern would swallow it.
   - Private-chat commands are only honored from the `ALARM_CONTACT_ID` contact. **Room commands require an @-mention of the bot** (`isMentioningSelf`, which trusts `message.mentionSelf()` and falls back to searching `text()` for `@<bot name>` when the puppet gives no `mentionIdList`).
   - `safeSay` must never forward an `undefined` second argument to `say()`. `Room.say` treats trailing arguments as a variadic mention list, so `say(text, undefined)` becomes `mentionList: [undefined]` and throws `mentionList must be contact when not using TemplateStringsArray function call.` — which silently killed *every* plain-text room reply.
   - Multiple subscribers (rooms/contacts) can share one `TableObserver`. Subscribers are compared **by `.id`**, not by object identity, because a `Room`/`Contact` resolved during state restore is not the same instance as the one carried by an incoming message. When the last subscriber leaves, the observer is closed and its entry is dropped from `tableObserveList`.
   - All outgoing messages go through `RoomWorker.safeSay`, which isolates per-recipient send failures; `sendAlarm` notifies `ALARM_CONTACT_ID` when an observer is permanently paused or a table fails to restore.
   - On start, prefetches an anonymous BGA session cookie via `axios` (`https://en.boardgamearena.com/`) and refreshes it every 2 hours (`BGA_SESSION_TTL_MS`). The cookie is shared with each new `TableObserver`.
3. `src/service/tableObserver.ts` — One instance per BGA table. **HTTP polling, no browser.**
   - Uses `axios` to fetch table info (`/table/table/tableinfos.html`) and active-player turn info (`POST /tablemanager/tablemanager/tableinfos.html` with `playerfilter=<playerId>&turninfo=true&matchmakingtables=false`) directly from BGA, authenticated with the shared cookie + a CSRF token scraped from the page. Because BGA now redirects anonymous requests to the game page to login, active players are read from tablemanager turninfo's `myturn` field instead of scraping `gamestate`.
   - Polls every `POLL_INTERVAL_MS` (60s) once `ready`. The session (cookie + CSRF token) lives in the observer and is re-fetched by `ensureSession()` once it is older than `SESSION_TTL_MS` (2h) — it is no longer frozen in the polling closure.
   - Transient HTTP 5xx/429 and known network/connection timeout errors retry during initialization and polling; the ordinary backoff base caps at 15 minutes with ±10% jitter, while a valid `Retry-After` is honored even beyond that cap. A separate reminder timer reports prolonged outages every 30 minutes without triggering a request. Successful full rounds reset the failure count. HTTP 200 bodies are validated by `src/helper/bgaResponse.ts`, which throws a typed `BgaResponseError`: `session_expired` (code 806 / "Invalid session information") and `bga_unavailable` (maintenance) and `invalid_response` (empty/HTML/missing data, players, token, turninfo or gamestate) are retryable and force a fresh handshake; explicit BGA business errors (`bga_error`, with `applicationCode`) pause. A top-level `status` other than 1 fails even with `data`. Other HTTP 4xx and any non-typed error (`unexpected_error`, i.e. program bugs) emit `paused` and retain the subscription for manual `ob <tableId>` recovery. Failure logs use `describeErrorSafely()` (whitelisted error name, typed metadata, first code frame) and never include messages, bodies, cookies or tokens.
   - A single-shot timer schedules polling/retries, preventing overlap. Every request shares the current AbortSignal; close/end aborts in-flight work and prevents late results from emitting events or updating the shared cookie.
   - Emits: `ready`, `newPlayerMove` (with new active-player list), `retrying` (sanitized retry status/deadline), `recovered`, `paused`, `end` (with result payload).
   - Final scores come from `tableinfos.html` → `data.result.player`; `gamestate` parsing only remains as a fallback for finished-table results.
   - Updates the shared cookie via an `onCookieUpdate` callback when a fresh `set-cookie` comes back.
4. `src/service/playerClient.ts` — Player-level BGA queries, **anonymous, no login needed**.
   - `findPlayerByName()` → `GET /player/player/findplayer.html?q=<name>`. This is a *prefix* search, so `pickExactPlayer()` keeps only **case-sensitive exact** matches; several matches means it reports the candidates and subscribes to nobody.
   - `listArkNovaTables()` → `POST /tablemanager/tablemanager/tableinfos.html` with body `playerfilter=<id>&turninfo=false&matchmakingtables=false`. Returns every game's tables, so `arkNovaTablesFromPlayerTables()` filters on `game_name === 'arknova'`. The response also carries `data.player.player_fullname`, which is how subscribing by id can still echo a name.
   - The endpoint needs the same scraped `X-Request-Token` as the table endpoints (806 without it). **A tokenless request poisons the whole session** — subsequent correctly-tokened calls also fail with 806 — so failures must drop the session and re-handshake.
   - `UnknownPlayerError` separates "no such player" (BGA code 100) from session failures, so a typo'd id does not look like an outage.
5. `src/config.ts` — Loads and validates env vars; exports `config` (with `token`, `alarmReceiver`, `playerMap`).
6. `src/helper/logger.ts` — Thin wrapper over Wechaty's `log` that prefixes log lines with the module name.
7. `src/helper/util.ts` — `stateRegulator()`: collapses whitespace/newlines in BGA state strings.
8. `src/helper/command.ts` — `parseCommand()` and `looksLikePlayerId()`. Pure, so it is unit-tested; `RoomWorker` cannot be constructed in a test because its constructor registers bot listeners and fires a network prefetch.
9. `src/helper/cookie.ts` — `mergeCookies()`: name-keyed cookie merge, incoming wins.
10. `src/helper/bgaSession.ts` — `handshake()`: fetch a page, merge cookies, scrape the 64-hex `requestToken` (a page without one throws a retryable `BgaResponseError`). Shared by `TableObserver` and `PlayerClient`. `src/helper/bgaResponse.ts` holds the typed validators for tableinfos, turninfo, the game page `gamestate`, and the token.
11. `src/helper/bgaPayload.ts` — pure readers over BGA payloads: `resultFromTableInfo()`, `getExpectedPlayers()`, `arkNovaTablesFromPlayerTables()`, `pickExactPlayer()`.
12. `src/helper/obState.ts` — `parseObState()`: the persisted-state schema and its migration.

**State file format:** v1 was a bare `PersistedTable[]`; v2 is `{ tables, players }`. `parseObState()` still accepts the v1 array — a running instance has one on disk, and rejecting it would drop every observed table on upgrade.

**Key design detail:** `TableObserver` only knows BGA player names. `RoomWorker` is the layer that resolves them to WeChat contacts (via `config.playerMap`) when formatting the @-mention message.

## Dependencies

`@grpc/grpc-js` is pinned to `1.8.x` and must stay below `1.10`. The `wechaty-token` resolver used by `@juzi/wechaty-puppet-service` calls `listener.onSuccessfulResolution(addresses)` with plain `{ host, port }` addresses. grpc-js 1.10 switched that list to `Endpoint[]`, and 1.14 removed the method. On 1.14.7 the puppet never connects (`"callback" argument must be of type function` from `resolver-wechaty.js`, then `starting puppet ... timeout`). Unit tests do not exercise the puppet, so they will not catch this.

## Docker

The `Dockerfile` is based on `node:20-alpine`. It swaps Alpine's package mirror to USTC, installs a native-build toolchain (`gcc`, `g++`, `make`, `python3`, plus `libsodium`, `ffmpeg`, font/SSL libs), then runs `npm install && npm run dist`. Entrypoint is `node ./dist/index.js`. No Puppeteer / Chromium setup — the current implementation does not use a browser.
