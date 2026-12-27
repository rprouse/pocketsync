# PocketBook Cloud sync for CrossPoint: build spec

## Goal

Read the same EPUB on an Xteink X4 (CrossPoint firmware) and a PocketBook Verse Pro Color (built-in reader), and have the reading position follow in both directions.

Working well means:

- A book in PocketBook Cloud can be downloaded on the X4 without a computer.
- A position saved on either device appears on the other after both have synced.
- No sync ever moves a reader backwards to an older position.

## Design

```
PocketBook reader <--built-in sync--> PocketBook Cloud <--connector--> crosspoint-sync (Unraid) <--KOSync--> Xteink X4
                                             |                                                                  ^
                                             +------------------ download plugin (device.json) -----------------+
```

| Part | What it is | Where it lives |
|---|---|---|
| Probe | Scripts that confirm how the cloud API behaves | This repo, `probe/` |
| Download plugin | Declarative CrossPoint plugin: browse and download | This repo, `plugin/pocketbook/` |
| Connector | Two-way progress sync | Fork of `crosspoint-reader/crosspoint-sync` |
| Uploader (optional) | Copies chosen Calibre-Web Automated books to PocketBook Cloud | This repo, `uploader/` |

### Decisions already made

- **No firmware changes.** CrossPoint's `SCOPE.md` currently closes new network connectors.
- **The connector is the only thing that writes progress.** A plugin can also push progress through `events`, but two writers would race. Do not add `events` to the plugin.
- **TypeScript on Node 22.13 or newer**, to match crosspoint-sync.
- **EPUB only.** Skip PDFs, audiobooks and DRM-protected files.

### Not in scope

Highlights, bookmarks, reading stats, collections, and deleting anything from PocketBook Cloud.

## Rules for Claude Code

- Do the phases in order. Stop at each **Checkpoint** and wait for Rob.
- PocketBook's API is unofficial. Where this spec and a live response disagree, trust the response, then update `docs/api-notes.md`.
- Never call a delete endpoint. Never write to a book other than the scratch test book until the connector phase's final checkpoint.
- Credentials come from environment variables or an untracked `.env`. Never log or commit passwords, tokens, signed links or the account email. Redact them from fixtures.
- orbitkit is AGPL-3.0 and crosspoint-sync is MIT. Use orbitkit to learn how the API behaves. Do not copy or closely adapt its code.
- In the crosspoint-sync fork, follow its `AGENTS.md`: smallest diff, no new setting, table or dependency unless needed.
- Do not push, open a pull request or comment upstream unless Rob asks.

## Reference material

Read these before starting:

| Source | Use it for |
|---|---|
| `crosspoint-reader/crosspoint-reader`: `docs/sd-plugins.md` | `device.json` and `plugin.js` contract |
| `crosspoint-reader/crosspoint-reader`: `docs/plugin-events.md` | The `<book>.meta.json` sidecar |
| `crosspoint-reader/crosspoint-sync`: `AGENTS.md`, `docs/API.md` | Repo rules, server API |
| `crosspoint-reader/crosspoint-sync`: `src/connectors/types.ts` | The `Connector` interface |
| `crosspoint-reader/crosspoint-sync`: `src/connectors/bookorbit.ts` | Closest existing two-way connector |
| `PaddeK/orbitkit`: `src/pocketbook-sync/pocketbook.ts` | Login, listing, download, upload (AGPL) |
| `aliefe04/pocketbook-tui`: `internal/api/native.go` | Reading and writing positions (check its license before reusing code) |
| `ourostack/anyhoo` issue 371 | Position write failures since November 2026 |

## PocketBook Cloud API

Gathered from the projects above. **Nothing here has been tested on Rob's account.** The probe phase does that.

Base URL: `https://cloud.pocketbook.digital/api/v1.0`

| Action | Request | Notes |
|---|---|---|
| Find login providers | `GET /auth/login?username=&client_id=&client_secret=` | Returns `providers[]` with `alias`, `name`, `shop_id` |
| Log in | `POST /auth/login/{alias}`, form-encoded | `shop_id`, `username`, `password`, `client_id`, `client_secret`, `grant_type=password`, `language=en` |
| Renew token | `POST /auth/renew-token`, form-encoded | Old access token as bearer, plus `grant_type=refresh_token` and `refresh_token` |
| List books | `GET /books?limit=&offset=` | Returns `total` and `items[]` |
| Download | `GET` the item's `link` | Signed URL |
| Upload | `PUT /files/{name}?source=`, raw bytes | 409 already there, 415 bad format, 507 storage full |
| Read position | `GET /reader/documentInformation?fast_hash=` | `position`: `pointer`, `pointer_pb`, `percent`, `updated` |
| Write position | `POST /books/read-position?fast_hash=`, JSON | `offs` (whole percent), `pointer`, `pointer_pb` |

The client ID and secret are the public ones shipped in PocketBook's web app. The orbitkit source shows the current values. Supply them as `PB_CLIENT_ID` and `PB_CLIENT_SECRET`.

Fields seen on a book item: `id`, `title`, `format`, `fast_hash`, `md5_hash`, `bytes`, `read_percent`, `read_status`, `mtime`, `isAudioBook`, `metadata.title`, `metadata.authors`, `link`.

### Known traps

- **`fast_hash` is PocketBook's own ID.** How it is computed is undocumented. Treat it as opaque and URL-encode it.
- **`md5_hash` is no longer a reliable checksum.** Since November 2026 it usually holds the `fast_hash`.
- **Some position writes return 422 `position: File not found.`** This was reported for some older books. A wrong hash gives 404 instead.
- **A 200 on a position write does not prove it was saved.** Read it back.
- **Two pointer formats.** `pointer` looks like `#epubcfi(...)`. `pointer_pb` has been seen both as the same value and with a prefix such as `pbr:/external##epubcfi(...)`.

## Phase: Probe

Purpose: find out whether two-way sync is possible before building it.

### Steps

1. Create the repo with `probe/`, `plugin/`, `docs/`, `.env.example` and a `.gitignore` that covers `.env`, `*.epub` and raw captures.
2. Write a small API client: provider lookup, login, token renewal, one retry on 401, list, download, read position, write position. Refuse to send the bearer token to any host other than the API's.
3. Write these commands. All are read-only except `write`.

   | Command | Does |
   |---|---|
   | `probe login` | Prints provider aliases and shop IDs |
   | `probe list` | Prints title, format, percent and `fast_hash` for each book |
   | `probe position <fast_hash>` | Prints the position object |
   | `probe download <fast_hash> [original.epub]` | Downloads the book, compares its size and MD5 with the original, and tests whether the link works without the bearer token |
   | `probe write <fast_hash> <percent> <cfi> --yes` | Shows the old position, writes the new one, reads it back |

4. Limit `write` to the hash in `PB_SCRATCH_HASH`.
5. Record findings in `docs/api-notes.md`, and save redacted responses as fixtures in `probe/fixtures/`.

### Rob's part

1. On the PocketBook, open **Settings → Accounts and Synchronization → PocketBook Cloud**, sign in, and turn on **Autosync** and **Auto-upload**.
2. Sideload a public-domain EPUB as the scratch book. Keep the original file.
3. Read a few pages, sync, then run `probe list` and `probe position`.
4. After `probe write`, sync the PocketBook and open the book.

### Questions to answer

- [ ] Does login work, and which provider alias and shop ID apply?
- [ ] Is the downloaded file byte-identical to the original?
- [ ] Does the download link need the bearer token?
- [ ] What do `pointer` and `pointer_pb` look like when the device wrote them?
- [ ] What time zone and format does `updated` use? Does it change only when the position changes?
- [ ] Does a write with a CFI return 200 and read back correctly?
- [ ] **Does the PocketBook open at the written position?** Test with the book closed, and with it already open.
- [ ] Which `pointer_pb` format does the device accept?
- [ ] Does a percentage-only write (`offs` with no pointer) move the device?
- [ ] Do older books in the account accept writes? Test only with Rob's approval, by writing back the position the book already has.

### Checkpoint

Report the answers to Rob and recommend one path:

| Result | Path |
|---|---|
| The device follows a written position | Continue as planned |
| Writes succeed but the device ignores them | Build the connector as pull-only (PocketBook to X4) |
| Positions cannot be read | Stop. Fall back to KOReader on the PocketBook |

## Phase: Download plugin

Purpose: browse PocketBook Cloud on the X4, download a book, and record its cloud ID.

### Files

```
plugin/pocketbook/
    manifest.json    title, description, version
    device.json      on-device catalog
    plugin.js        browser settings card
    README.md        setup steps, shown on the device
```

### Steps

1. Write `device.json`:
   - `token`: file `token.json`, path `access_token`.
   - `config`: file `config.json`.
   - `auth`: type `password`. The request is the login call, with `Content-Type: application/x-www-form-urlencoded`.
   - `browse`: `GET {base}/books?offset={offset}&limit={limit}` with the bearer header, `items` set to `items`, and `page_size` 8.
   - `browse.fields`: `title`, `author` from `metadata.authors`, `url` from `link`, and **`id` from `fast_hash`**.
   - `download`: URL `{url}`, destination `/PocketBook`, filename `{title}.epub`. Add the bearer header only if the probe showed it is needed.
   - `download.sidecar`: path `{dest}.meta.json`, body `{"pocketbook_id":"{id}"}`.
2. Keep the sidecar key as `pocketbook_id`. crosspoint-sync (`src/routes/kosync.ts`) maps a `<service>_id` field to the connector with that ID, so this gives an exact match with no title search. The connector's `id` must therefore be `pocketbook`.
3. Write `plugin.js`, a settings card that:
   - takes the email and password,
   - looks up providers through `api.relay` and lets Rob choose one if there are several,
   - stores the alias, shop ID and credentials in `config.json`, using `api.dir` for the folder.
4. **Store form values already URL-encoded.** The firmware inserts `{cfg.*}` values unchanged, so a password containing `&`, `+` or `%` would otherwise break the login.
5. Handle non-EPUB items. JSON catalogs have no format filter, so check whether the API can filter by format. If not, show the format in the row and explain the limit in the README.
6. Validate both JSON files, and check that the manifest stays under 8 KB and the config and token files under 2 KB.

### Checkpoint

Rob copies the folder to `/.crosspoint/plugins/pocketbook/`, enables **Settings → Connectivity → Plugins**, and confirms:

- [ ] The book list loads and pages correctly.
- [ ] A downloaded EPUB opens.
- [ ] Its MD5 matches the original scratch file.
- [ ] `<book>.epub.meta.json` contains the right `fast_hash`.
- [ ] Browsing still works after the token has expired.

The README must say that the PocketBook password is stored in plain text on the SD card, and that a password used nowhere else is advisable.

## Phase: Server setup

Purpose: get plain X4 sync working before adding PocketBook.

### Steps

1. Write a compose file for Unraid that runs `ghcr.io/crosspoint-reader/crosspoint-sync:main` with a persistent `/data` volume.
2. Set `TOKEN_ENC_KEY` from `openssl rand -hex 32`. Linking services is disabled without it, and changing it later makes saved logins unreadable.
3. Provide HTTPS through Tailscale. Credentials cannot be linked over plain HTTP. Behind a proxy, set `TRUST_PROXY=true` and make sure the container cannot be reached directly.
4. Create Rob's account, then set `REGISTRATION_DISABLED=true`.
5. On the X4, set the sync server URL and account, choose the CrossPoint server type, set document matching to **Binary**, and turn on **Send book metadata**. The sidecar ID is only sent when that last setting is on.

### Checkpoint

- [ ] A progress push from the X4 appears in the crosspoint-sync web app.
- [ ] The uploaded metadata includes `pocketbook_id`. The server only stores it as a match once the connector exists, so check the request itself, then push progress again after the connector is installed.
- [ ] The X4 can reach the server away from home through the travel router.

## Phase: Connector

Purpose: two-way progress sync between crosspoint-sync and PocketBook Cloud.

Work on a branch of the crosspoint-sync fork. Read `bookorbit.ts`, `fanin.ts`, `fanout.ts`, `refresh.ts` and `runner.ts` first.

### Steps

1. **Add `src/connectors/pocketbook.ts`** and register it in `registry.ts`:
   - `id: 'pocketbook'`, `beta: true`
   - `capabilities: { read: true, write: true }`, with `write` false if the probe led to pull-only
   - `carries: ['progress', 'finished']`
   - `credentialKind`: reuse an existing kind if its form fits
2. **Login.** Implement `validate`, with a clear error for an unknown email, a wrong password, or several shops. Keep tokens through `SAVE_CREDENTIAL` so a restart does not force a new login. Renew before expiry and retry once on 401.
3. **Matching.** Use the `fast_hash` as `externalId`.
   - Prefer the sidecar ID.
   - Otherwise use the existing title and author matching (`matching.ts`) against the cloud's book list, EPUBs only.
   - If two cloud books match equally well, leave the book unmatched for a manual choice.
   - Cache the book list briefly in memory.
4. **Pull.** Implement `pullProgress`:
   - Read the position and return null unless `updated` is newer than `sinceMs`.
   - Convert the CFI to a KOReader XPath with the existing `epubXPath` and `withEpubMap` helpers in `bookfusion-epub.ts`. Check what CFI form they expect and strip PocketBook's prefix.
   - If conversion fails, return the percentage alone. CrossPoint falls back to it.
5. **Refresh on demand.** Add `pocketbook` to `PER_BOOK_PULLERS` in `refresh.ts` with `matchOnDemand: true`, so the X4 gets the latest position when it asks.
6. **Push.** Implement `push`:
   - Read the current cloud position first. If it is newer than the event, report success and write nothing.
   - Convert the XPath to a CFI with `epubPosition`.
   - Write using the `pointer_pb` format the probe confirmed, then read back to verify.
   - If conversion fails, send percentage only if the probe showed that it works. Otherwise skip the write and return a note.
7. **Prevent echoes.** PocketBook stores whole percentages, so a pushed 43.7% can come back as 43% or 44%. Make sure our own write is never treated as new reading. Check how `fanin.ts` already handles this before adding anything.
8. **Map errors:**

   | Response | Result |
   |---|---|
   | 401 after renewal and login both fail | Not retryable, needs sign-in |
   | 404 on a book | Not retryable, "book not in PocketBook Cloud" |
   | 422 `File not found` | Not retryable, with a note suggesting PocketBook is refusing this book |
   | 429 or 5xx | Retryable |

9. **Settings UI.** Add the sign-in form in `app/`, following how BookOrbit appears in `app/src/Settings.jsx`. Read `app/AGENTS.md` first.

### Server rule to respect

crosspoint-sync only lets a device move a book **forward**. A device position behind the current one is dropped, except when the device that finished a book starts it again. See `writeDeviceProgress` in `src/routes/kosync.ts`.

Find out how `fanin.ts` treats a pulled position that is newer but further back, write it down in `docs/api-notes.md`, and follow the existing behaviour. Do not add a separate rule for PocketBook.

### Tests

Use a fake `HttpTransport` and the redacted fixtures. Follow `test/bookorbit-pull.test.ts` and `test/bookorbit-progress.test.ts`.

- [ ] PocketBook newer than server, server newer than PocketBook, and equal timestamps
- [ ] A missing or unreadable `updated` value
- [ ] A push waiting in the queue while a newer PocketBook position arrives
- [ ] A new reader on page 1 does not reset the cloud position
- [ ] Our own rounded write does not come back as a change
- [ ] A CFI that cannot be converted falls back safely
- [ ] CFI to XPath and back lands in the same paragraph
- [ ] Token renewal, then full login when renewal fails
- [ ] Each row of the error table
- [ ] No secret appears in logs or error messages

Run `npx tsc --noEmit`, `npm test` and `npm test --prefix app`.

### Checkpoint

With the scratch book only:

- [ ] Read on the PocketBook, sync, then sync the X4. It opens on the same passage.
- [ ] Read on the X4, sync, then sync the PocketBook. It opens on the same passage.
- [ ] Read ahead on both while offline. Both devices settle on one position, with no ping-pong. Record which one won.
- [ ] Page backwards on the X4 and sync. The server should keep the further position (see below).
- [ ] Stop the server for one session. Both devices recover afterwards.

After Rob approves, enable it for the rest of the library.

## Phase: Uploader (optional)

Purpose: make Calibre-Web Automated the master library. Skip this if downloading everything from PocketBook Cloud is good enough.

### Steps

1. Read one Calibre-Web Automated shelf over OPDS on a schedule.
2. For each new EPUB, download it, record its SHA-256 in a small state file, and upload it to PocketBook Cloud. Treat 409 as already done.
3. **Check for changing files first.** Download the same book twice and compare. If the bytes differ, look for a setting that embeds metadata on download and turn it off, because binary matching depends on identical files.
4. If a book's bytes change after upload, log a warning. Do not re-upload, since that creates a second cloud book with its own position.
5. Default to a dry run. Require `UPLOAD_ENABLED=true` to upload.
6. Package it as a container for the Unraid stack.

### Checkpoint

- [ ] A book added to the shelf appears on the PocketBook after its next sync.
- [ ] The X4's copy from OPDS and the PocketBook Cloud copy have the same MD5.
- [ ] A second run uploads nothing.

## Risks

| Risk | Response |
|---|---|
| PocketBook changes the API | Fixtures and `api-notes.md` make the difference easy to spot. The X4 keeps syncing with the server |
| The device ignores written positions | The probe finds out before anything is built. Fall back to pull-only |
| Position conversion is wrong in unusual EPUBs | Fall back to percentage |
| Automated use breaks PocketBook's terms | Rob should read the terms. Keep request rates low |
| Upstream declines the connector | Keep it on the fork as one self-contained file with a small registration diff |

## Suggested first prompt

> Read pocketbook-sync-spec.md and the reference material it lists. Do only the Probe phase. Tell me what you need from me before running anything against my PocketBook account, and stop at the checkpoint.
