# OddsRabbit Apps SDK

The SDK for building games and apps on [OddsRabbit](https://www.oddsrabbit.com).

- **Full developer guide:** [oddsrabbit.com/developers/games](https://www.oddsrabbit.com/developers/games/)
- **Multiplayer game:** [`examples/match/`](./examples/match/) — turn-based Connect Four in one HTML file: invites, join links, finding an opponent, rematches and chat.
- **Starter game:** [`examples/starter/`](./examples/starter/) — one HTML file wiring up storage, a leaderboard, sign-in, haptics, sharing and lifecycle.
- **Example game:** [`2048/`](./2048/) — a complete game on the SDK: synced saves, a best-score leaderboard, sharing and swipe input that works on Android.
- **Porting an existing game:** [oddsrabbit.com/developers/games/porting](https://www.oddsrabbit.com/developers/games/porting/), with guides for Phaser, PixiJS, Three.js, Godot, Unity, Construct 3, GameMaker and Defold. They use [`examples/adapter/`](./examples/adapter/), one file that lets the same build run on OddsRabbit and anywhere else.
- **Play the live games:** [oddsrabbit.com/games](https://www.oddsrabbit.com/games/)

## Hello world

```html
<!doctype html>
<script src="https://apps.oddsrabbit.com/sdk-v1.js"></script>
<h1>Hello!</h1>
<script>
  OddsRabbit.whenReady().then(() => {
    document.querySelector('h1').textContent = OddsRabbit.user
      ? `Hi ${OddsRabbit.user.username}!`
      : 'Welcome, guest!';
    OddsRabbit.ready(); // hides the host's loading skeleton
  });
</script>
```

## Install

Load the SDK from our CDN. It isn't published to npm, and always loading the hosted file means your game gets bridge fixes without a rebuild.

```html
<script src="https://apps.oddsrabbit.com/sdk-v1.js"></script>
```

The shared leaderboard UI is hosted the same way, at `https://apps.oddsrabbit.com/leaderboard-v1.js` and `leaderboard-v1.css`.

**TypeScript:** the types live in this repo. Clone it, run `npm install && npm run build`, and add `/// <reference path="path/to/apps-sdk/dist/sdk-v1.d.ts" />` to your project. That types the `window.OddsRabbit` global the CDN script creates. It's typed as optional, so start with `const OR = window.OddsRabbit!;`.

## Local development

Test your game without registering it. Serve it from your machine, then open the **playground** with its URL:

```bash
npx serve . -l 3000
```

```
https://apps.oddsrabbit.com/playground/?gameUrl=http://localhost:3000/&app=my-game
```

The playground runs your game inside the real OddsRabbit host and stands in for the rest of OddsRabbit around it. Everything the SDK asks for is answered with test data that follows the same rules as the live server: saves and the 64 KB cap, one score per round, made-up players on the leaderboards, reminders, gifts, visits, submissions and a clover wallet with a catalog you type in. From the side panel you can:

- switch between a signed-in player and a guest, light and dark, and the web or mobile-app host (which changes `OR.capabilities`)
- preview the game in an iPhone or Android frame, with the app's status bar, back button and home indicator
- untick a manifest scope to see its `*/forbidden` error, or force any verb to fail with the code of your choice
- play a match from both sides: open a second tab as another player (Data > Matches), and both tabs share it
- receive a gift or a visit, deliver a reminder and open the game from it, and see what your game submitted
- send `pause` / `resume` / `terminating`, add network delay, and read a log of every call and its result

Nothing reaches OddsRabbit, and the session token is unsigned, so a backend that verifies it as described below rejects it.

Chrome may ask to let apps.oddsrabbit.com reach devices on your local network; allow it. If your browser blocks a `localhost` game inside an https page, run the playground locally instead:

```bash
npm install && npm run playground   # then open http://localhost:4400/playground/
```

To try your game on a real phone, open the playground in the phone's browser and use an https tunnel to your machine (`cloudflared`, `ngrok`) as the game URL.

## What you get

Everything available on `window.OddsRabbit` once `await OR.whenReady()` resolves:

- **`OR.user`** — the signed-in user's profile, or `null` for guests:
  - `uuid` — stable platform UUID. Treat as opaque.
  - `username` — display handle (1–64 chars).
  - `avatar` — absolute avatar URL, or `null` if the user has no avatar set or the host doesn't populate it. Fall back to initials from `username` when null.
  - `createdAt` — ISO datetime the account was created, or `null` if the host doesn't expose it. Useful for "OG player" badges and onboarding branches.
  - `supporter` — `true` when the user holds the platform Supporter tier, so a game can thank them. `false` on hosts that predate the field.
- **`OR.sessionToken`** — short-lived JWT for verifying the user on your backend.
- **`OR.colorScheme`** — the host's `'light'` or `'dark'` theme.
- **`OR.storage.get/set/delete`** — per-user key/value store. Syncs across the user's mobile and web sessions; falls back to local browser storage for guests. Each value is at most 16 KB (`STORAGE_VALUE_MAX_BYTES`, rejected before sending), and all of a user's keys for your game together at most 64 KB in UTF-8 bytes (`STORAGE_TOTAL_MAX_BYTES`, enforced by the server with `storage/tuple-size-exceeded`). A refused write rejects its promise: handle it, or the player's progress quietly stops saving.
- **`OR.scores.submit` / `OR.scores.friends` / `OR.scores.distribution` / `OR.scores.top`** — per-round leaderboards. `submit` records `{ score, metadata }` once per `(round, user)`, or pass `keepBest: true` under a constant round key for a rising all-time best; `friends` returns the people you follow for a round; `distribution` returns the community score histogram (`[{ score, count }]`) for a round, derived from the scores themselves so it always matches the recorded results; `top` returns the global top-N for a round (`order: 'top'` by score, `'first'` by earliest submission, `'latest'` newest first, `'likes'` most liked first; pass `latest`/`likes` only when `capabilities.has('scores.like')`, since an older host drops an order it doesn't know and quietly ranks by score) and is public, so guests see the board. The three read methods resolve to `[]` rather than rejecting when the host doesn't support them.
- **`OR.scores.season`** — the monthly board: every player's daily rows across one calendar month, aggregated server-side into one ranked number. Public. Takes `{ period: 'YYYY-MM', metric?, limit? }` — no `roundKey`, since a season spans a month of them and only the server can expand `period` into the app's actual key list. `period` is a **UTC** month; use `OddsRabbitUI.currentPeriod()` rather than building it from local date parts, or players east of UTC jump to next month's empty board hours early. `metric` is `'sum'` (total points), `'max'` (best single score), or `'qualified_avg'` (play `qualifyingDays` of `puzzleDays` to qualify, then rank by mean); omit it to take the app's server-side default. Resolves to a `{ period, metric, puzzleDays, qualifyingDays, entries }` envelope — the extra fields exist so the UI can state the rule it's ranking by — or **`null`** (not `[]`) on a host without the verb, so a game can tell "no season board here" from "the season board is empty" and hide the tab rather than show an empty one. A malformed board **rejects** rather than resolving `null`: a broken response should reach the player as an error, not as a month nobody played. Treat the returned `metric` as an open string — the platform can add aggregations without a client release, and a board captioned generically still ranks correctly.
- **`OR.scores.like` / `OR.scores.myLikes`**: likes on another player's row, for a gallery where each row is something to look at (a daily drawing gallery, say). `like({ roundKey, uuid, liked })` is idempotent both ways and resolves `{ liked, likes }`; it rejects `scores/own-entry` for your own row and `scores/not-found` when that player has no row in the round. Every `top` and `friends` row carries its `likes` count (0 from older hosts), and `top({ order: 'likes' })` sorts by it. `myLikes({ roundKey })` returns the uuids the viewer has liked, to fill hearts; it resolves `[]` signed out or on a host without it, and rejects on any other failure. Gate the hearts, and the `latest`/`likes` orders, on `capabilities.has('scores.like')`.
- **`OR.scores.rank` / `OR.scores.seasonRank`** — where the *viewer* placed, for the pinned `…  #412 @you` row under a board they didn't make. `rank` takes `{ roundKey, order? }` and `seasonRank` takes `{ period, metric? }`; pass the same `order`/`metric` as the board, or the rank describes a different ordering than the rows above it. Both are **authenticated** companions to the public boards rather than flags on them, so `scores.top` and `scores.season` stay guest-readable and server-cached. Both resolve **`null`** when there is nothing to pin — no session, no rank verb on this host, or (for `rank`) the viewer hasn't played that round; a caller does the same thing with all of those. `seasonRank` still resolves an envelope when the viewer played no day this month (`rank`/`entry` null, but `puzzleDays`/`qualifyingDays` populated), because the qualifier is exactly what such a player needs to be told. Prefer wiring these through the shared panel's `loadPinned` / `createSeasonTab({ loadRank })` hooks rather than `Promise.all`-ing them with the board: the panel loads the pinned row in its own chain, so a rank failure costs one row instead of the whole board.
- **`OR.capabilities.has(verb)` / `OR.capabilities.all()`** — which bridge verbs *this host* implements, e.g. `OR.capabilities.has('scores.top')`. Gate optional UI on this, **not** on `typeof OR.scores.top === 'function'`: every SDK bundle exposes every method, while hosts differ (the mobile app has no `actions.requestSignIn`, and a native host can trail the SDK by an App Store review). **Read it only after `await OR.whenReady()`** — the host's answer arrives with `init`, so a call before that quietly returns the pre-handshake baseline instead of this host's real answer. Hosts that predate the handshake don't declare capabilities; the SDK then assumes that baseline and narrows it as verbs are actually rejected, so a `has()` call after a failed attempt still tells the truth.
- **`OR.content.daily`** — fetch server-authored, date-gated content for a round (e.g. the day's puzzle or answer), so apps don't bundle every future answer into the client where it's trivially readable. Public (works for guests). The server only serves rounds whose publish time has passed — a future round resolves to `null`. Returns `{ roundKey, content }` where `content` is your app-specific shape; resolves `null` on an unsupported host or unavailable round so you can fall back to bundled content.
- **`OR.content.submit`** — send something the player made to the platform's review queue, to be added for everyone if a person approves it (Rabbit Paint: a player's picture becoming a coloring page). Nothing is published by the call. `submit({ kind, title, image, rights: true })`: `kind` is your word (`[a-z0-9-]{1,32}`, e.g. `'coloring-page'`), `title` 1–40 characters, `image` a PNG or JPEG data URL as for `chat.sharePicture`, and `rights` must be `true` (the player confirmed they made it or may share it; ask them). Resolves `{ id }`. Needs the `bridge:submit` scope and a signed-in user; a few per player per day. Rejects with a `content/*` code (`CONTENT_ERROR_CODES`: `unauthorized`, `invalid` for a kind, title or `rights` the server refused, `invalid-image`, `too-many`, `forbidden`), which never retires the capability. Gate the UI on `OR.capabilities.has('content.submit')`.
- **`OR.matches.create` / `join` / `list` / `get` / `move` / `resign` / `nudge` / `claim` / `watch`** — async turn-based multiplayer for 2–4 players. Declare the `bridge:matches` scope and open `'open'` matches, where we keep the turns and your game keeps the rules: see [Turn-based multiplayer](#turn-based-multiplayer). Without the scope every call rejects `match/not-allowed` and the verbs are missing from `capabilities`. All authenticated. Every read is **per-viewer**: the server's rules class for the match's `game` filters `view` to what the requesting seat may see, so a client never holds an opponent's hidden information and there is no raw-state verb. A `move` is an *action* (`{ col: 3 }`), never a board — the server applies it to its own state and answers with the new view, or rejects with a `match/*` code (`MATCH_ERROR_CODES`): `version-conflict` when the `version` you sent is behind (refetch and let the player decide again), `not-your-turn`, or `illegal-move` with the reason in `message`. Those codes describe one call, not the host, and never retire a capability. For a stalled turn, a waiting player can `nudge({ matchUuid })` (a push to the seat on turn, resolving `{ nudgedAt }`; allowed once the turn is a day old and once a day per sender) and, after 14 days without a move, `claim({ matchUuid })`, which resolves the resulting view: with two players left the match finishes scored as it stands (a tie is a draw), with three or four the idle seat is forfeited and the rest play on. To leave a table that hasn't started, pass `resign({ matchUuid, onlyIfLobby: true })`: if it starts first, nothing changes and you get the live view back. Older hosts ignore the field and resign, so check the match's `status` first too. Either rejects `match/too-soon` earlier, with a `message` saying when; every summary carries `turnStartedAt` so a game can show those buttons only when they'd be accepted. Gate each on `OR.capabilities.has('matches.nudge')` / `('matches.claim')`. `list` resolves `[]` when signed out or on a host without the verb; everything else rejects. `watch(matchUuid, onChange)` polls `get` every 5 s while the page is visible and the match is unfinished, pauses on `lifecycle` pause and hidden tabs, and stops itself after delivering a `finished` view; pass `{ followRematch: true }` to keep an end card polling (every 15 s, for up to 30 min) while a rematch is undecided and the viewer has asked or the game just ended. After a finished two-player match, `rematch({ matchUuid, want })` says the viewer is up for another game (`want: false` takes it back): nobody is asked or turned down, the other player's view shows `rematch.theirs`, and once both say yes the server starts the next match and the call resolves `{ match, next }`. Read the state, and the head-to-head `series`, from `view.rematch` (null on anything else); gate the button on `OR.capabilities.has('matches.rematch')`. Gate the whole multiplayer entry point on `OR.capabilities.has('matches.get')` — the mobile host ships these behind App Store review.
- **`OR.time.now()`** — the server's clock as epoch ms. Use it instead of `Date.now()` for anything that measures real elapsed time, since the device clock is the player's to change. The first call makes one round trip and corrects for its latency; later calls answer from a cached offset, refreshed every 10 minutes and whenever the page returns from the background. Public (works for guests). Never rejects: on a host without the verb or when the request fails it resolves `Date.now()`, so still clamp elapsed times that come out negative or huge.
- **`OR.notifications.schedule` / `cancel` / `list` / `status`** — reminders delivered later as a push on mobile and a bell notification everywhere, e.g. "Clover is awake" when a nap timer ends. `schedule({ key, fireAt, title, body })` creates or **replaces** the reminder under `key` (a lowercase slug such as `'nap-done'`), so you can move one forward on every visit without piling them up; the SDK adds the device time zone. **The platform decides what goes out, not the game:** pushes only for users with game notifications on, at most 5 pending per app, `fireAt` between a minute and 14 days out. There is **no daily cap** while every game is first-party, so keep reminders rare yourself: every game shares the OddsRabbit app's one notification permission. There are **no quiet hours**: a reminder goes out at `fireAt` whatever the local time, so don't schedule for the small hours unless the player set that time in motion (a timer they started). The result's `deliverAt` is kept for compatibility and always equals `fireAt`. Needs the `bridge:notifications` scope and a signed-in user. `schedule`/`cancel` reject with a `notifications/*` code (`NOTIFICATION_ERROR_CODES`), which never retires a capability; `list` resolves `[]` when signed out or unsupported. `status()` resolves `{ push }`: whether a reminder push would reach the viewer right now (their Games and Game reminders settings are on and they have a phone); when it's false the reminder still lands in the bell, and it resolves `null` when it can't say. Players can mute reminders on their own with the Game reminders setting, separately from daily results. A tapped reminder opens the game with `initialState.target === 'play'` (web also passes `reminderKey`). Gate the UI on `OR.capabilities.has('notifications.schedule')` — the mobile host ships these behind App Store review.
- **`OR.showcase.publish` / `friends` / `get`** — a small JSON snapshot of the game that the viewer's friends can look at (a pet's name, coat and burrow, say). "Friends" means people the viewer follows or who follow them, with no block between them. `publish(data)` creates or **replaces** the viewer's snapshot: an object of at most 8 KB of JSON, rate-limited to 30 a minute, so publish on meaningful changes. `friends({ limit? })` resolves friends' snapshots, most recently updated first (default 50, max 100); only people who have published appear. `get(userUuid)` resolves one person's snapshot or `null` if they haven't published, and rejects `social/not-connected` for someone the viewer isn't connected to. The platform never reads `data`; validate your own shape. Needs the `bridge:social` scope and a signed-in user. `publish` rejects with a `social/*` code (`SOCIAL_ERROR_CODES`); `friends` resolves `[]` when signed out or unsupported, and `get` resolves `null`. Rows are parsed one at a time, so a bad row drops itself.
- **`OR.gifts.send` / `inbox` / `claim` / `sentToday`** — small gifts between friends (same follow-graph rule as showcases). The platform only carries them: `kind` is your word (`[a-z0-9-]{1,32}`, e.g. `'clover'`) and you pay out on claim. `send({ toUserUuid, kind, message? })` (message: one line, up to 80 characters) allows **one gift per friend per UTC day and 10 a day in all**; the recipient gets a bell notification (and a push if their game reminders are on) that opens the game with `initialState.target === 'play'`. `inbox()` resolves unclaimed gifts from the last 7 days, newest first (at most 50); older ones vanish. Each row's `counts` says whether the sender's email is verified: the server's say on whether it may earn the recipient anything (`true` from hosts that predate the field). `claim(giftUuid)` resolves `{ giftUuid, kind, claimedAt }` once and rejects `gifts/claimed` after that, so pay out on the resolve. `sentToday()` resolves the uuids the viewer has already gifted today, to grey out the button. Needs the `bridge:social` scope and a signed-in user. `send`/`claim` reject with a `gifts/*` code (`GIFT_ERROR_CODES`), which never retires a capability; `inbox` and `sentToday` resolve `[]` when signed out or unsupported. Gate the UI on `OR.capabilities.has('gifts.send')`.
- **`OR.visits.record` / `inbox` / `seen` / `sentToday`** — visits to friends' homes (same follow-graph rule as showcases). A sibling of gifts with its **own** slot: **one visit per friend per UTC day and 10 a day in all**, whatever gifts were sent. `record({ toUserUuid, kind })` resolves `{ visitUuid, visitedAt }`; `kind` is your word (`[a-z0-9-]{1,32}`, e.g. `'snack'`). The friend gets a bell notification (and a push if their game reminders are on) whose line comes from your manifest's `social.visitLines`, a map from `kind` to one line with a single `{username}` placeholder (at most 16 kinds, 80 characters each), e.g. `{ "snack": "{username} came by and left a snack." }`; an unknown kind or no map gets "{username} came to visit.". Nothing the game sends at runtime reaches the push. `inbox()` resolves visits from the last 7 days, **seen and unseen**, newest first (at most 50): `{ visitUuid, kind, visitedAt, seenAt, from, showcase, counts }`, where `showcase` is the visitor's current snapshot for your game (or `null`; validate it like any `showcase.get` data) and `counts` is whether the visitor's email is verified. `seen(visitUuids)` (at most 50) resolves `{ seen, seenAt }` where `seen` lists only the uuids **this call** moved from unseen to seen, so pay out for exactly those and two devices can't both pay. An empty list resolves `{ seen: [] }` without a host call. `sentToday()` resolves the uuids the viewer has visited today. Needs the `bridge:social` scope and a signed-in user. `record`/`seen` reject with a `visits/*` code (`VISIT_ERROR_CODES`), which never retires a capability; `inbox` and `sentToday` resolve `[]` when signed out or unsupported. Gate the UI on `OR.capabilities.has('visits.record')`.
- **`OR.visits.canWriteNote` / `writeNote` / `deleteNote` / `reportNote` / `notes` / `setPinned` / `pinnedNotes` / `noteSettings` / `setNotesOpen`** — a short note in the visitor's own words on a visit. The text lives on the server, which moderates it like gallery comments and refuses any link; never copy it into a save or a showcase, and render it as plain text. `canWriteNote(toUserUuid)` is a hint for the UI: `{ ok }`, or `{ ok: false, reason }` with `'closed'` (the friend turned notes off), `'not-mutual'` (notes need a follow both ways; a block reads the same) or `'unverified'` (the visitor's email); it resolves `{ ok: false }` signed out, unsupported or on failure. `writeNote({ visitUuid, text })` writes on a visit the viewer recorded **today (UTC)**, replacing one already there, and resolves `{ visitUuid, text, writtenAt }` with the cleaned text (whitespace collapsed, 1–100 characters, `VISIT_NOTE_MAX_CHARS`); a refusal rejects with `visits/note-refused` and a `message` to show the player. Record the visit first: a refused note never undoes it. `notes(visitUuids)` (at most 60) resolves the notes on visits to the viewer by uuid; a uuid left out has nothing to show (deleted, reported, removed, a block, or notes off), and it **rejects** on failure so you can tell "gone" from "couldn't load". Inbox rows carry `note` (or `null`) too. The host can `deleteNote`, `reportNote(visitUuid, reason)` (`inappropriate`, `spam`, `other`; hides it for everyone) and `setPinned(visitUuid, pinned)` to their corkboard (at most 4, `VISIT_PINS_MAX`; pinning a fifth rejects, so unpin first), which resolves the pinned uuids in order; the first pin tells the writer with a fixed platform line. `pinnedNotes(ownerUuid)` resolves a person's pinned notes, oldest pin first, for them or anyone connected to them; a viewer's own report from there hides that note for them only. `noteSettings()` / `setNotesOpen(open)` read and set the viewer's own switch (on by default). Errors are `visits/note-refused`, `visits/notes-closed`, `visits/note-not-allowed`, `visits/not-found` and `visits/rate-limited` (after 5 refused notes in a UTC day). Gate the UI on `OR.capabilities.has('visits.writeNote')`.
- **`OR.notifications.mutedKinds` / `setKindMuted`** — let a player turn off one *kind* of your game's pushes without muting the whole game (Rabbit Draw: `'friends'` when a friend posts, `'comments'` on their drawing). `mutedKinds()` resolves the muted kinds, or `null` when it can't say; `setKindMuted(kind, muted)` resolves them as they now stand and rejects on failure. Call it only from the player's own tap. The game's own mute (`notifications.setMuted`) still silences everything. Gate the switches on `OR.capabilities.has('notifications.setKindMuted')`.
- **`OR.gallery.*`** — pictures players make, posted to a round for everyone to see, with comments and reports (Rabbit Draw: a day's drawing). A post is also the player's score row in that round, so `scores.top`, `scores.friends` and `scores.like` list and heart it, with the picture's public URL in `metadata.image`. An entry is named by its round and its owner's uuid. `post({ roundKey, image, data?, metadata? })` takes a PNG or JPEG data URL as for `chat.sharePicture`, your own `data` string behind it (at most 48K characters, e.g. packed strokes for a replay; `GALLERY_DATA_MAX_CHARS`) and up to 1 KB of `metadata`; one post per player per round, then `gallery/already-posted`. It's public at once; moderation is by hand, from reports. `data(roundKey, uuid)` fetches the `data` behind one entry; `remove(roundKey)` deletes the viewer's own, with its likes and comments; `report(roundKey, uuid, reason)` (`'inappropriate' | 'spam' | 'other'`) hides it from the reporter at once. `hidden(roundKey)` resolves the owners whose entries the viewer shouldn't see (blocks either way, their own reports): drop those from the board, which stays public. Comments: `comments(roundKey, uuid, before?)` pages oldest first, 50 at a time (`more` says there are older ones; pass the first id as `before`); `comment({ roundKey, uuid, text, nonce? })` (1–280 characters) resolves the comment or rejects `gallery/comment-refused` with a `message` to show; `deleteComment(id)` for its author or the entry's owner (`canDelete` on each row); `reportComment(id, reason)`; `commentCounts(roundKey)` resolves counts by owner uuid for the cards. Pushes: the platform tells a player's followers when their entry goes up and the owner about comments, folded so nobody gets thirty, and opens the game with `initialState = { target: 'entry', roundKey, entry }` (an older mobile build drops `entry`, so fall back to the round). Needs the `bridge:gallery` scope; writes need a signed-in user and reject with a `gallery/*` code (`GALLERY_ERROR_CODES`) that never retires a capability. Gate each on `OR.capabilities.has(verb)`.
- **`OR.wallet.balance` / `items` / `spend`** — clover, the currency players earn across OddsRabbit games from Daily and Weekly Quests, spent on items your game sells. The platform's catalog holds each item's price and limit, never your game, and there is no verb to give clover: only quests make it. `balance()` resolves the player's clover. `items()` resolves `{ balance, items }`, one row per item your game sells: `{ item, name, kind, price, limit, remaining, owned }`, where `kind` is `'permanent'` (bought once, then `owned`) or `'consumable'`, `limit` is `{ count, per }` with `per` one of `'day'` (UTC), `'week'` (resets Monday 00:00 UTC, with Weekly Quests) or `'ever'`, or `null` when unlimited, and `remaining` is how many more this window (`null` when unlimited). `spend({ item, key })` buys one: `key` is your id for this one purchase (`[A-Za-z0-9._:-]{1,64}`). Make it before the first try and keep it for retries, since the server charges a key once and answers a repeat with `replayed: true`. Apply the item's effect from the result, once per key. A failure without a `wallet/*` code (a dropped answer) may still have charged, so retry with the same key before telling the player it failed. It resolves `{ balance, item, owned, remaining, replayed }`, where `owned` lists every permanent item the player owns in your game. Needs the `bridge:wallet` scope and a signed-in user. `balance` and `items` resolve `null` when there's nothing to show: signed out, unsupported, a failure, or a player clover hasn't reached yet (it opens to players in stages, and that looks the same as no wallet). `spend` rejects with a `wallet/*` code (`WALLET_ERROR_CODES`: `unauthorized`, `forbidden`, `unavailable`, `invalid`, `unknown-item`, `owned`, `limit`, `insufficient`, `key-reused`, `rate-limited`), which never retires the capability. Gate the shop on `OR.capabilities.has('wallet.spend')`, then on `items()` not being `null`.
- **`OR.actions.share`** — system share sheet on mobile, Web Share API on web.
- **`OR.chat.sharePicture`** — send a picture the player made to one of their chats. `sharePicture({ image, caption? })` takes a `data:image/png` or `data:image/jpeg` base64 URL of at most 2 MB decoded (`PICTURE_MAX_BYTES`; scale to 1600 px on the long side) and an optional caption up to 200 characters. The host shows its own chat picker, so the game never learns who it went to; resolves `{ sent }`, `false` when the player closed the picker. Needs the `bridge:share` scope and a signed-in user. Rejects with a `chat/*` code (`CHAT_ERROR_CODES`: `unauthorized`, `invalid-image`, `rate-limited`), which never retires the capability. Gate the button on `OR.capabilities.has('chat.sharePicture')`.
- **`OR.actions.haptic`** — `'light' | 'medium' | 'success' | 'error'`. No-op on web.
- **`OR.actions.requestSignIn`** — prompt the user to sign in at a natural friction moment.
- **`OR.actions.showGameInfo(section?)`** — open the platform's info sheet for your game: description, how to play, ratings and reviews, notification settings and Report. The host draws the sheet, so it is the same in every game; you choose where the button that opens it goes (a header action, a pause or settings menu; see `docs/game-header-guidelines.md`, rule 13). `section` is `'about'` (default) or `'rate'`. Resolves once the sheet is up; in the app the game gets `pause` while it is open and `resume` when it closes. Gate the button on `OR.capabilities.has('actions.showGameInfo')`.
- **`OR.lifecycle.on`** — `'pause' | 'resume' | 'terminating'` hooks for animations and state-flushing, and `'match-changed'` when a turn changes hands in one of the player's matches (`matches.watch` already uses it).
- <a id="play-active"></a>**`play.active`** (automatic, nothing to call) — the SDK tells OddsRabbit when a signed-in player is really playing, so your game can count toward their Daily and Weekly Quests. It counts taps, swipes and key presses on your page and sends one message, normally once a UTC day, when there have been a handful. The message says only that the player is active, never what they pressed or where. Guests and older hosts get nothing, and you'll see it in the playground's log.

Exact types for every method, payload and result, the manifest schema and every error-code map (`*_ERROR_CODES`) are in [`src/schemas/`](./src/schemas/) and [`src/sdk/sdk.ts`](./src/sdk/sdk.ts). Check `OR.user` before calling a verb that needs a signed-in player: the web host rejects a signed-out call with that area's `unauthorized` code (`gifts/unauthorized`, say), but the mobile app doesn't use the same code for every area yet. Reads, and `matches.move`, `matches.create` and `matches.chatSend`, reject with `bridge/timeout` when nothing answers (15 s for a read, 35 s for those three). It describes one call, so trying again is fine; a timed-out move or create is checked first, and resolves if it did land, and a chat message sent again with the same `nonce` is stored once. Other writes, `storage.*` and calls that wait on the player have no time limit. The [developer guide](https://www.oddsrabbit.com/developers/games/) covers the manifest, scopes, review rules and how to submit a game.

## Building for mobile

Games render in a WebView on iOS / Android and in an iframe on the desktop web. Most things "just work" on both — except touch gestures, which have an Android-specific footgun that doesn't reproduce in desktop Chrome devtools.

> ⚠️ **If your game uses swipe, drag, or any custom touch gesture, both rules below are required for Android.** Missing either one produces swipes that "only work in specific areas" — JS sees the gesture start but the WebView's compositor claims the rest of it for scroll/zoom.

**Touch gesture checklist:**

- [ ] **CSS: `touch-action: none`** on the element that receives the gesture (your `<canvas>`, board container, or `html, body` if gestures cover the whole screen). The Android compositor checks this *before* your JS runs to decide whether to scroll.
- [ ] **JS: `{ passive: false }`** on every `touchstart` / `touchmove` listener attached to `window`, `document`, or `body`. These listeners are passive-by-default since Chrome 56, which means `preventDefault()` is silently ignored without this flag.
- [ ] **CSS: `overscroll-behavior: none`** on `html, body` so the parent WebView's pull-to-refresh / edge-bounce can't claim drag-from-edge gestures.

```css
html, body { touch-action: none; overscroll-behavior: none; }
/* Or, if only part of the screen handles gestures: */
.game-canvas { touch-action: none; }
```

```js
el.addEventListener('touchstart', handler, { passive: false });
el.addEventListener('touchmove',  handler, { passive: false });
```

iOS has neither issue, so a swipe game that works on iOS Safari and desktop Chrome can be completely broken on Android. Always test on a real Android device before shipping. [`examples/starter/`](./examples/starter/) and [`2048/`](./2048/) apply all three.

**Header and safe areas.** The mobile app runs games full-screen with a floating back button in the top-left. Games never use `env(safe-area-inset-*)`. Declare `<meta name="oddsrabbit-chrome" content="edge">` (before the SDK script) to draw edge to edge — under the status bar and home indicator, so screens and overlays reach every edge — padding your content by the `--oddsrabbit-safe-*` variables the host hands you, with your header row laid out beside the back button. Without it the host insets the game itself. The `edge` and `inline` modes need the host to read your page, so they only apply to games served from apps.oddsrabbit.com. A game on its own domain always gets the host's insets, which is what the playground's phone frames show. See [`docs/game-header-guidelines.md`](./docs/game-header-guidelines.md) for the modes, the variables, the row size and the lane to keep clear.

## Turn-based multiplayer

Players take turns over minutes or days, and get a notification when it's theirs. You need no server: declare the `bridge:matches` scope, and OddsRabbit keeps the turns, the moves and the players. **Your game keeps the rules.** [`examples/match/`](./examples/match/) is a complete game.

**Start a match.** Offer whichever the host has:

```js
await OR.matches.invite({ seats: 2 });                                  // OddsRabbit's own window; null if they closed it
await OR.matches.create({ game: 'open', maxPlayers: 2, open: true });   // a table with a joinCode to share
await OR.matches.quick({ game: 'open' });                               // the next player who's also looking
```

Gate the first on `OR.capabilities.has('matches.invite')`; older app versions don't have it. Your game never sees who the player could invite, and an invited player appears as "Invited player" until they accept. Up to 4 can play. When your game opens from a link or a notification, `OR.initialState` is `{ target: 'join', joinCode }` or `{ target: 'match', matchUuid }`.

**Take a turn.**

```js
const { matchUuid, version } = match;
await OR.matches.move({ matchUuid, version, move: { data: JSON.stringify({ col: 3 }) } });
// data: your own text, up to 1 KB
// next: 'again'            the same player goes again
// end: { winner: 0 }       finish; the winning seat, or null for a draw
```

**Draw the board** by replaying `match.view.history`, which holds every move in order as `{ seat, move }`. An entry with `move.type === 'claim'` is ours: a player who went quiet was timed out. `match.view.seed` is a random number both players' games get, for a shuffle that comes out the same. `OR.matches.watch(matchUuid, render)` calls you whenever something changes. A match that reaches 500 moves, or 128 KB of `data`, ends as a draw.

**What to design around:**

- **We don't referee.** The other player's moves come from their device, so check each one as you replay it, and stop if one is illegal.
- **There are no secrets.** Both devices hold every move and the seed, so don't hide anything in them, such as a hand of cards. A game that needs secrets needs [its own server](#verifying-users-on-your-backend).
- **Results don't count on OddsRabbit.** Moves and wins in these matches earn no quest credit. Playing your game still can, as in any game ([`play.active`](#play-active)).
- **No free text between players.** Don't send typed messages in `data`; review checks for it. Preset phrases are fine. For chat, `OR.matches.openChat({ matchUuid })` opens the players' own conversation over your game. You can't read or send messages.
- **Treat names and `data` as untrusted.** Show them with `textContent`, never `innerHTML`.

Players can have 10 unfilled tables open per game (`match/too-many-tables`).

## Verifying users on your backend

If your app has its own server, verify `OR.sessionToken` rather than trusting client-supplied UUIDs:

```ts
// In your app:
fetch('https://api.example.com/play', {
  headers: { Authorization: `Bearer ${OddsRabbit.sessionToken}` },
});
```

Use a full URL: a hosted game is served from its own hostname, so a relative URL or `location.host` points there, not at your server. List each server on the submission form, including image, font and CDN hosts: a hosted game can reach only the servers it lists, and scripts must be in the build. Allow the game's hostname if your server checks `Origin` or sets CORS rules.

Browsers can't set headers on a WebSocket, so send the token as the first message and accept nothing else until it verifies:

```ts
const socket = new WebSocket('wss://api.example.com');
socket.addEventListener('open', () => {
  socket.send(JSON.stringify({ type: 'auth', token: OddsRabbit.sessionToken }));
});
```

On your backend, verify the JWT against our JWKS:

```
https://apps.oddsrabbit.com/.well-known/jwks.json
```

Standard RS256 verification — confirm `iss === 'https://oddsrabbit.com'`, `aud === your_app_uuid` (assigned at registration; not your manifest `id` slug), and `exp` is in the future. The `sub` claim is the OddsRabbit user UUID.

Guests have no token (`OR.sessionToken` is `null`), and there's no SDK call to renew one yet, so verify when a connection opens and treat a reconnect with an expired token as a guest. You can't test full verification before approval: the playground's token is unsigned and the app UUID comes with approval. Use a test setting on your server until then, and turn on full verification as soon as you have the UUID.

## What's in this repo

```
src/sdk/           The SDK loaded inside app iframes (sdk-v1.js)
src/schemas/       Zod schemas — single source of truth for the bridge
src/ui/            Shared leaderboard + season-board UI (leaderboard-v1.js)
src/host/          Sandbox host page that loads the game
src/playground/    Local-development playground (npm run playground)
examples/starter/  Starter game — copy this to begin
examples/match/    Turn-based multiplayer game, no server needed
examples/adapter/  oddsrabbit-adapter.js — one build for OddsRabbit and everywhere else
2048/              Example game — the 2048 port running on OddsRabbit
docs/              Header and safe-area guidelines
scripts/serve.mjs  Static server for dist/, used by npm run playground
```

`npm install && npm run build` produces `dist/`; `npm test` runs the unit tests.

## Contributing

**Issues welcome** — bugs, questions, feature requests.

**PRs by invitation.** The bridge has security boundaries we'd like to keep tight, so please file an issue first; if it's a fit we'll invite a PR. (Same model Stripe and several similar SDKs use — public source for trust and debuggability, controlled contribution for review capacity.)

## License

MIT — see [`LICENSE`](./LICENSE).
