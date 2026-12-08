# NOCTURNE — free streaming + free downloads, on a real Subsonic server

A mobile-first, Spotify-adjacent listening app where **every release is free to stream and
free to download**. The catalogue, artwork, audio, lyrics, stars, scrobbles and playlists are
served by a live **[gonic](https://github.com/sentriz/gonic)** instance through its Subsonic
API — not mocked fixtures.

Built by applying the two requested skills:

- **Material Design 3 UI skill** → semantic token layer, component/state discipline,
  adaptive navigation (bottom bar → rail), shape & elevation hierarchy, motion that
  explains state, accessibility treated as a release requirement.
- **Distinctive Frontend skill** → typography extremes (Bricolage Grotesque 800 against
  Instrument Sans 400, Instrument Serif italic, JetBrains Mono metadata), one committed
  ink-and-ember palette, orchestrated page-load reveals, mesh-gradient + grain atmosphere.

---

## 1. Architecture

```
┌────────────┐   /api/*      ┌───────────────────┐   signed Subsonic   ┌──────────┐
│  Browser   │ ────────────► │ Nocturne gateway  │ ──────────────────► │  gonic   │
│  (web/)    │  /gonic/rest  │ server/gateway.py │  salt + md5 token   │  :4747   │
└────────────┘               └───────────────────┘                     └──────────┘
                                     │ static site + Range-aware audio
                                     ▼
                              web/index.html …
```

**Why a gateway:** Subsonic authenticates with `u` + `t` (md5 of password + salt) + `s`.
Shipping those to a browser hands out the library password. The gateway owns the
credentials, signs every request, injects them into the `/gonic/rest/*` passthrough, and
normalises gonic's `application/octet-stream` responses into correct `audio/ogg` /
`image/jpeg` types. It keeps a small keep-alive connection pool to gonic (dead-socket
detection + one retry).

### Routes

| Route | Purpose |
|---|---|
| `GET /api/health` | gateway + gonic status, versions, scan state — **no secrets** |
| `GET /api/library` | **fast path** — one `getAlbumList2` call: albums, artists, covers, counts |
| `GET /api/album/<albumId>` | **detail path** — that release's songs, lyric sheet, credits |
| `GET /api/library/detail` | everything hydrated in parallel (tooling / tests) |
| `GET /api/artists` | artist index + their server artwork |
| `GET /api/album/<albumId>/pack` | download: `zip(master audio + metadata.json + LICENCE.txt + SLEEVE.txt)` |
| `GET /api/stream/<songId>` | audio for the `<audio>` element, Range-aware |
| `GET /api/cover/<id>?size=N` | cover art proxied from gonic |
| `GET /gonic/rest/<method>.view?…` | full Subsonic passthrough (credentials injected) |

## 2. Asynchronous by design

Nothing in the UI waits for the slow part:

1. **Wave 1 — `GET /api/library`** (single Subsonic round-trip, ~10–30 ms server side).
   Album cards paint with server cover art immediately; the shell, nav and dock are live.
2. **Wave 2 — `GET /api/album/<id>`** walked three-at-a-time in the background. Each release
   fills in its real song id, bitrate, suffix, duration and lyric sheet the moment it lands.
   `Gonic.state.phase` moves `idle → fast → hydrating → ready`.

A thin progress rule under the hero shows `Loading releases · n/10`, then settles to
`10 releases · NN ms first paint`. Cards carry `data-load="pending"` until their detail
arrives — no spinners, no layout shift, and the grid stays interactive throughout.

Measured on the bundled library: **fast wave ≈ 285 ms, fully hydrated ≈ 650 ms**, first
album cards on screen at ≈ 210 ms.

## 3. Real thumbnails, never placeholders

Every image in the app is a gonic `coverArt` id proxied through `/api/cover/<id>`:

- album cards, chart rows, download rows, dock artwork, full player, lyrics screen;
- artist cards use the artist's own `coverArt` from `getArtists` (falling back to monogram
  initials only if the server has no art for them — never a generated fake cover);
- the download sheet previews the same server artwork.

## 4. Lyrics at Spotify parity

- Prominent **Open lyrics** entry in the full player, plus the compact sheet inside it.
- Full-height lyrics surface: artwork, title/artist, elapsed time, transport
  (prev / play / next), progress line, **Download free**.
- One dominant line at a time, active line in ember, past lines dimmed, auto-scroll that
  centres the current line (`cubic-bezier` easing, honours `prefers-reduced-motion`).
- **Tap any line to seek** there; the cursor keeps following playback afterwards.
- Timestamps from `getLyricsBySongId`; releases without a lyric sheet get an honest
  “Instrumental” state instead of fake words.

Lyric sheets ship with five of the ten releases (`*.lrc` beside the masters); the other five
are intentionally instrumental.

## 5. Free, everywhere

- Hero, feature card, chart, download sheet, library and account all say **free** —
  no prices, no cart, no checkout, no licence tiers.
- Download = one tap → `GET /api/album/<id>/pack` → real master file (the exact bytes the
  server streams) + `metadata.json` + `LICENCE.txt` + `SLEEVE.txt`.
- Offline (no server): the app falls back to the bundled catalogue and still builds WAV
  files in the browser, so downloads keep working.

## 6. Run it

```bash
./server/run.sh          # builds the gonic library if missing, starts gonic :4747 + gateway :8000
# → http://localhost:8000
```

Manual equivalent:

```bash
GONIC_MUSIC_PATH=$PWD/gonic/music GONIC_PODCAST_PATH=$PWD/gonic/podcasts \
GONIC_PLAYLISTS_PATH=$PWD/gonic/playlists GONIC_CACHE_PATH=$PWD/gonic/cache \
GONIC_DB_PATH=$PWD/gonic/db/gonic.db GONIC_LISTEN_ADDR=0.0.0.0:4747 \
./gonic/gonic -scan-at-start-enabled &

QUIET=1 python3 server/gateway.py
```

Env: `GONIC_URL` (default `http://127.0.0.1:4747`), `GONIC_USER`/`GONIC_PASS`
(default `admin`/`admin`), `PORT` (8000), `ROOT` (default `<repo>/web`).

## 7. Tests

```bash
python3 tests/e2e_gonic.py      # self-starting: spawns gonic + gateway if absent
```

**66/66 checks pass.** The suite drives a real Chromium (390×844, touch) and asserts on the
server side too — scrobbles, stars, playlists and audio bytes are verified in gonic:

| Section | What is proven |
|---|---|
| 1–2 | gateway online, Subsonic 1.16.1, signed server-side, UI counts match gonic |
| 3 | search + genre filtering against server data |
| 4 | playback through `/api/stream`, `Range` → `206` + `OggS` |
| 5 | `scrobble` now-playing registered on gonic |
| 6 | synced lyrics render, tap-to-seek |
| 7 | `star`/`unstar` round-trip visible to any Subsonic client |
| 8 | free download → valid zip, real audio master, metadata duration matches gonic, licence |
| 8b | free positioning: no `$` prices, no cart/checkout anywhere |
| 8c | async waves: cards at ~210 ms, `fast` then `ready`, every pending card resolved |
| 8d | every thumbnail is a `/api/cover/` URL, unique per album, real image bytes |
| 8e | lyrics screen: full height, all lines, active line, tap-to-seek, Esc closes |
| 9 | playlist write-back through Subsonic |
| 10 | scan status + offline fallback to the bundled catalogue |
| 11 | no horizontal overflow 320→1440, zero JS errors, zero failed requests |

## 8. Layout

```
web/            the app (index.html, css/, js/, assets/, tools/build_library.py)
server/         gateway.py + run.sh
tests/          e2e_gonic.py (Playwright)
gonic/music/    tagged masters (+ *.lrc lyric sheets) — the library source
```

## 9. Limits

- gonic lives at `:4747` with default `admin/admin`; change it before exposing the port.
  The browser never sees these credentials.
- Downloads are the server's Ogg Vorbis masters. A WAV transcode is included only when
  `oggdec` is on `PATH`; otherwise the zip ships the native master (honest, not a fake).
- The library is ten synthesised releases; rescans pick up anything dropped into
  `gonic/music/` and re-tagged with `web/tools/build_library.py`.
