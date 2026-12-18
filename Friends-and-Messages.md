# Friends and Messages

**English** · [Español](Amigos-y-mensajes)

«Friends» lets two Tapete installations become friends, write to each other with end-to-end encryption and send each other invitations to an online game. It is the only feature that identifies the player to the Tapete server (the combos of a deck are asked for without saying who asks: [Commander Bracket and Combos](Commander-Bracket-and-Combos)). The game itself never goes through that server: it stays peer to peer over iroh with the direct code (see [Online Play](Online-Play)). The server stores public keys, who is friends with whom, and message bytes it cannot read.

Where it lives:

| Part | Files |
|---|---|
| Rust logic | `src-tauri/src/friends/` (`mod.rs`, `signature.rs`, `encryption.rs`, `client.rs`, `sync_now.rs`, `live.rs`, `presence.rs`, `notifications.rs`, `background.rs`, `server_tests.rs`, `vectors/*.json`) |
| Android, app closed | `FriendNotificationsWorker.kt` (the WorkManager `Worker`) and `NativeBridge.kt` in `src-tauri/plugins/android-extra/android/src/main/java/com/estigio/tapete/extra/`, `android::friend_notifications`, `android::request_notification_permission` |
| Local storage | `src-tauri/src/store/friends.rs`, migrations `src-tauri/src/store/migrations/0010_amigos.sql` and `0011_amigos_alias.sql` (renamed to English by `0013_english_names.sql`) |
| Commands | `src-tauri/src/commands/friends.rs` (`friends_*`), plus `deep_link_invitation`, `deep_link_friend` in `src-tauri/src/deep_link.rs` |
| Screen | `src/features/friends/` (`friends-dialog.tsx`, `consent.tsx`, `friend-list.tsx`, `conversation.tsx`, `names.tsx`, `my-status.tsx`, `presence.tsx`, `activity.ts`, `security.tsx`, `friends-button.tsx`, `links.ts`, `last-seen.ts`), `src/stores/friends-store.ts` |
| Server | A separate Next.js + SurrealDB project. Its contract is its `docs/api.md` (API v1, routes under `/api/v1/`). |

## Consent first

Nothing is sent to the server until the person opens «Friends» and accepts. `consent.tsx` lists what is sent (nickname, the device's public key, platform and app version, the friendship graph and «last seen», the status and the type of game, the encrypted messages) and what is not (message text, invitations in clear, decks, cards, what happens in the games, real name, e-mail, contacts), with a link to the server's privacy policy (`friends_privacy` opens `<server>/privacy` in the system browser, because the webview never goes online).

Accepting calls `friends_enable`, which writes the setting `friends.active = "1"` (`app_settings`), starts the sync loop and runs a first sync. Every other command that touches the server checks `require_enabled` and fails with `InvalidInput`, `reason: friends_off` while it is off. **Why:** the rest of the app (decks, PDF, the game table, even online play) works with no account and no central server; a friends list is opt-in, not a precondition.

## Identity: one key for everything

There is no account and no password. The identity is the ed25519 secret key of the iroh node (`AppState.net.key()`, stored in `app_data_dir/identity/key`, sealed with the Android Keystore on Android; 4.1 kept it in `identidad/clave`, and the folder is moved at start-up, see [Online Play](Online-Play)). The same key:

- **signs every request** to the server, and
- **derives the encryption key** for messages.

**Why one key:** exporting and importing the identity (`net_identity_export`/`net_identity_import`) carries everything, and on Android the existing Keystore sealing already protects the encryption key; there is no second secret to store, back up or seal.

### Signed requests

Every route except `GET /healthz` carries four headers (`signature.rs`):

| Header | Value |
|---|---|
| `X-Tapete-Key` | ed25519 public key, 32 bytes, lowercase hex |
| `X-Tapete-Timestamp` | Unix seconds, decimal |
| `X-Tapete-Nonce` | 16 random bytes, lowercase hex, new for each request |
| `X-Tapete-Signature` | ed25519 signature (64 bytes), lowercase hex |

The signed string is UTF-8, lines joined by `\n`, with no trailing newline (`signature.rs`):

```text
TAPETE-v1
<METHOD in upper case>
<path?query exactly as it travels, e.g. /api/v1/sync?since=…>
<timestamp>
<nonce>
<sha256 hex of the raw body (of the empty string when there is no body)>
```

The server accepts a timestamp within ±300 s (`clock_skew` otherwise, which the screen explains as «set the clock right») and remembers each nonce for 24 h (`replayed_nonce`). If the system has no randomness, `sign` still sends the request with a zero nonce: a server refusal is better than silently reusing a nonce.

### The encryption key

`encryption::secret` derives an X25519 secret from the ed25519 seed with HKDF-SHA256 (empty salt, `info = "tapete/cifrado/v1"`, 32 bytes). Its public half is published in `POST /hello` together with an ed25519 signature over

```text
TAPETE-v1-cifrado
<x25519 public key, lowercase hex>
```

The server checks that signature before storing it, and the app checks it **again** (`encryption::friend_key`) before encrypting to a friend or decrypting from them: a server that swapped the key would need the friend's identity key to sign the swap. A friend whose key does not verify is shown with `keyValid = false` and cannot be written to (`bad_encryption_key`).

## Messages on the wire

Each message is `crypto_box` (X25519 + XSalsa20-Poly1305, libsodium's box) between my derived secret and the friend's X25519 key, with a fresh random 24-byte nonce (`encryption::close`). The bytes are:

```text
[version = 1][nonce: 24 bytes][box]
```

sent as standard base64 in `ciphertext`. Inside the box is a small JSON `Letter`: `{ "type": "text", "text": … }` or `{ "type": "invitation", "code": … }`, plus `sentAt` (milliseconds, sender's clock). Tapete 4.1 wrote these with Spanish names (`tipo`, `texto`, `invitacion`, `codigo`, `enviado`): they are still read. The reverse does not work: a 4.1 app cannot open a 4.1.2 message (it logs it, skips it and still acknowledges it). Text is limited to 2000 characters (`MAX_TEXT_LENGTH`, the same `MAX_MESSAGE` on screen) and the encrypted message to 4096 bytes (`MAX_CIPHERTEXT`, the server's `maxMessageBytes`). `encryption::open` returns `None` for a wrong version, a tampered box or a message from another key; the sync loop logs and skips it.

### What it does not protect

Stated plainly, as the code comment does:

- **No forward secrecy.** The box key is static per pair. Whoever steals a device's identity can decrypt any old message they recorded.
- **Metadata is visible to the server:** who is friends with whom, who writes to whom and when, message sizes, «last seen» (the real one, also when invisible), the status, its message and the type of game. Never what is said.
- **The country, not the IP.** On each `hello` and `sync` the server looks the connection's IP up in a local GeoIP database and keeps only the country code of the player, for a globe of players per country in its admin panel (counts only). The IP is never stored, the app sends nothing new for it, and friends never see the country. Details in the server's `docs/decisions.md`; the attribution and the explanation are on its privacy page, which the consent screen links to.

Messages are deleted from the server as soon as the recipient acknowledges them, and expire there after 30 days. A recipient can have at most 500 uncollected messages (`recipient_inbox_full`).

## Safety number and key changes

`encryption::safety_number_of` gives both sides the same 12 digits (`1234 5678 9012`): SHA-256 of `tapete/seguridad/v1\n<identity A>\n<encryption key A>\n<identity B>\n<encryption key B>` with the two pairs sorted by identity, first 8 bytes as a big-endian integer modulo 10¹². If the numbers match when compared in person or over another trusted channel, nobody is in the middle; the person marks the friend as verified (`friends_verify`, `security.tsx`).

The app remembers each friend's encryption key as last seen (`friend_keys.encryption_key`, `store::friends::record_key`). If a later sync brings a different key, the row gets `changed = 1` and loses `verified`, and the friend shows `keyChanged` until the person looks at it. **Why:** a changed key is either a legitimate identity import on the friend's side or an attack; only the person can tell, so the app flags it instead of deciding.

## The sync loop

`sync_now::start` runs one background task (guarded by `Friends.running`); `sync_now::sync_now` is one round, serialized by `Friends.turn` (the server allows only 3 concurrent requests per key).

Each round:

1. `POST /hello` only if the nickname, the app version, the encryption key or the server base URL changed since the last one (a fingerprint stored as `friends.hello`) or there is no friend code yet. The answer gives the friend code (`TAP-XXXX-XXXX`, stored as `friends.code`). The nickname is the device name used for online play (`transfer::device_name`, up to 32 characters, `Tapete` if empty).
2. Tell the server my status if it changed (`presence::announce_first`, [below](#status-what-my-friends-see)).
3. Retry my messages still `pending` (sent while offline), with the same `clientId` so the server does not duplicate them.
4. `GET /sync?since=<cursor>`: friends (with their keys, `online` = seen under 150 s, their status, `lastSeen`), requests in and out, blocked keys, server notices, new messages and delivery receipts. Each message is verified, decrypted and stored, then all ids are acknowledged with `POST /messages/ack` (the server deletes them). If the server says `moreMessages`, the round asks again, up to 10 pages.
5. Publish the whole state to the screen (`friends://state`) and, if anyone wrote, `friends://messages` with their keys and a system notification.

Timing:

| Situation | Next round |
|---|---|
| Something changed on the server (`cambio` over `/events`, see below) | Right away |
| Normal | 60 s (`NORMAL`) |
| A conversation is open (`friends_pace(true)`) and `/events` is not connected | 10 s (`WITH_CHAT`), and one round right away when it opens |
| App in the background (`lifecycle.rs` calls `set_background(true)`) | No calls at all; the loop just waits. Coming back triggers a round |
| Server or network failure | 60 s, 120 s, 240 s, 480 s, then 600 s (`MAX_BACKOFF`) for every further failure; the error is shown in the state and cleared by the next good round |

Actions such as sending, accepting a request or opening the dialog call `Friends::now_please()` to wake the loop immediately instead of waiting.

```mermaid
sequenceDiagram
    participant A as App A (Rust)
    participant S as Tapete server
    participant B as App B (Rust)
    Note over A: friends_send(key, text)
    A->>A: verify B's key signature, crypto_box, store as «pending»
    A->>S: POST /messages {to, ciphertext, clientId} (signed)
    S-->>A: 201 {id}
    A->>A: mark «sent»
    S-->>B: event: cambio (over /events)
    loop right away, and every 60 s as a safety net
        B->>S: GET /sync?since=cursor (signed)
        S-->>B: friends, requests, messages, receipts, cursor
        B->>B: verify A's key, open box, store, emit friends://messages
        B->>S: POST /messages/ack {ids}
        Note over S: messages deleted, receipt recorded for A
    end
    A->>S: GET /sync (next round)
    S-->>A: deliveries [clientId]
    A->>A: mark «delivered»
```

Message states (`friend_messages.status`): mine go `pending` → `sent` → `delivered`, or `failed` when the server refuses (not friends, inbox full…; network errors leave them `pending`). `friends_retry` resends a failed one with the same `clientId`. Received ones are `received`; the unique index on `server_id` stops duplicates when an `ack` was lost.

## Real time: `/events` (SSE)

While the app is in front it keeps one connection open to the server: `GET /events`, a Server-Sent Events stream (`friends/live.rs`). It is signed like every other request (the signature only opens it) and carries no data of its own:

| Event | What the app does |
|---|---|
| `hola` (on connect) | Wakes the sync loop to catch up (`Friends::now_please()`) |
| `cambio` | Wakes the sync loop: something of mine changed |
| `escribiendo` `{from}` | Emits `friends://typing` with that friend's key |
| `: latido` comment every 20 s | Nothing; it keeps proxies (Cloudflare cuts after 100 s of silence) and the app's 60 s read timeout happy |

The server sends `cambio` on a new message, a delivery receipt, a friend request (new, accepted, declined or withdrawn), a friend removing or blocking me or deleting their account, a friend's `hello` (new nickname or encryption key), a friend's status change, and a friend connecting (not an invisible one; so they show «online» at once: `online` is also true while their `/events` is open). **Why no data in the event:** everything still goes through `sync`, with its signatures, permissions and encryption; the stream only says *when* to look. That keeps the server's push path trivial and the app's logic in one place.

Details:

- One reader (`SseReader`, in `client.rs`) cuts the stream into events, tolerating chunks split anywhere and `\r\n`.
- `live_connected` is true while connected: then an open chat no longer speeds the loop up to 10 s. The 60 s round stays as a safety net (and refreshes «last seen»).
- Reconnection: 2 s, doubling up to 2 min; a connection that lasted over a minute resets the wait. A 404 that is **not** a JSON error from the API (an old server without the route) stops the listener, and only the periodic sync remains. A 404 with `{code}` (for example `not_registered`, when the stream races the first `hello`) is just retried.
- `Friends.cut_off` (`notify_waiters`, so no stale notice cuts the next connection) closes it when the app goes to the background on a phone, when friends are switched off and when the identity changes; the connection also checks on every chunk that it should still be open (app in front, friends on, same key).
- On the server the listeners live in the process memory (`lib/domain/events.ts`); the server runs as a single PM2 process. A client not connected gets nothing and finds out in its next `sync`.

## Typing

While I write in a conversation, `friends_typing(key)` sends `POST /typing {to}` at most every 3 s (only with text in the field; sending a message resets the timer). The server forwards it as `escribiendo` only if we are friends with no block, and stores nothing; its answer is the same either way. The screen keeps «Typing…» for 6 s after the last notice (`TYPING_MS`, `useTyping` in `friends-store.ts`), and clears it as soon as a message from that friend arrives. It shows under the name in the conversation and in the friend's row of the list.

## Status: what my friends see

«Your status» (`my-status.tsx`, second section of the list) sets three things, stored as JSON in the setting `friends.status` (`MyStatus`) and kept until changed:

| | What friends see |
|---|---|
| Status | «Online», «Away», «Do not disturb» or «Invisible» |
| Status message | One line of up to 80 characters under my name, when I am not in a game |
| «Show when I'm in a game» (on by default) | The type of game instead of the message: «Solo», «Local multiplayer» or «Online multiplayer», and how the players are split («1v1», «2v2», «3v3», «Teams», «Free-for-all») |

All of it is in `friends/presence.rs`:

- **Away by itself.** With «Online» chosen, 10 minutes without using the app show me as away (`IDLE_MS`, the usual value in this kind of app); the first use brings me back. The screen reports use at most every 30 s (`watchActivity` in `activity.ts` → `friends_activity`) and Rust counts the time. **Why:** a hidden or minimised web view slows its own timers down. WebKit repeats pointer moves with the mouse still when what is under it changes (another player's moves at the table): those do not count.
- **The game.** `Playing::of` reads it from the open `Session`. The replay of a game from the history is not playing, and neither is watching as a spectator. Only the usual splits are told, never how many play, with whom or which game.
- **Telling the server.** `announce` sends everything whole (`POST /presence`) only when it differs from what was last told. `presence::start` looks every 5 s, without network, at whether it changed, so the table knows nothing about friends.
- 🛑 **Before showing me as connected.** `sync` and `/events` are what make someone appear online, so `announce_first` goes before both. When invisible, if it fails, neither goes out: opening the app invisible must not show for an instant. With any other status a failure does not stop the messages.
- **Server without statuses** (404 without a `code`): everyone shows as online, as before, and «Invisible» is refused instead of pretending.

**Invisible cannot be told apart from offline.** The server does the hiding: friends get `offline`, no message, no game, no notice when I connect, no «typing…», and a «last seen» that stays at the last moment I was visible. What does give me away is what I do: writing, or receiving a message (its sender sees «Delivered»). The hint under the selector says so.

**Do not disturb** silences the system notifications, also with the app closed on Android: the worker reads `me.presence` in the same `sync` and marks the messages as notified, so they do not all come out on leaving it. Messages arrive and count as unread as always.

A friend's status comes as `FriendView.presence`, `statusText` and `game` (`FriendStatus` and `PresenceDot` in `presence.tsx`; each status has its own shape, not only its colour). The game is only shown while that friend's app is connected to `/events`: an app that closes does not say goodbye. My own sign is on the «Friends» button of the top bar. **The status message is not encrypted**, like the nickname.

## My name, and a friend's name and note

- **My name** («Your name», top of the list, `YourName` in `names.tsx`) is the same device name used to pass decks (`transfer_name`/`transfer_name_set`, setting `net.nickname`; empty = the device's own name). Saving it wakes the loop; the `hello` fingerprint changed, so the next round re-introduces itself and the server tells my friends at once.
- **A friend's name and note** («Name and note» in the friend's ⋯ menu, `NameAndNote`): a name only I see (up to 32 characters, `alias`) and a private note (up to 500, `note`), like the friend notes of some online games. Stored only on this device (`friend_aliases`, migration 0011) through `friends_personal(key, alias, note)`; empty clears each. The friend never sees them and the server does not know them. The name I gave is shown first everywhere (`friendName`: list, conversation, report dialog, system notifications), with their own name underneath; the note shows as a dashed bar at the top of the conversation (tap to edit) and as an icon in the list. Removing or blocking the friend, or leaving friends with local deletion, forgets them too.

## Notifications

`notifications::new_messages` shows a system notification only when the main window **does not have focus** (on Android pulling down the notification shade is enough) and I am not in «Do not disturb», and its body is only «Message from <nickname>» or «<nickname> invites you to a game», **never the message text**. Rust writes no prose: the screen sends the translated templates with `friends_texts` at startup and when the language changes (`FriendNoticeTexts` in `friends-dialog.tsx`), and Rust only replaces `{nickname}` (and `{apodo}` in a texts file written by 4.1). Without those texts nothing is shown.

On Android the sync loop stops while the app is in the background, so that path only fires on desktop (window open but not focused).

### With the app closed (Android)

```mermaid
sequenceDiagram
    participant W as WorkManager
    participant K as FriendNotificationsWorker.kt
    participant R as friends::background (Rust, JNI)
    participant S as Tapete server
    W->>K: every ~15 min, with network
    K->>K: app in front? no permission? → stop
    K->>K: read identity/key or unseal key.sealed (Vault)
    K->>R: NativeBridge.checkNotifications(dataDir, key)
    R->>S: GET /sync (no cursor, no ack)
    S-->>R: pending messages + friends
    R->>R: decrypt only to tell text from invitation; drop ids already in notified.json
    R-->>K: [{ friend, title, body }]
    K->>K: one notification per friend
```

- **It only looks.** `background::check` calls `GET /sync` without `since` and never sends `ack` nor touches the database. The messages stay on the server until the app opens and its own loop collects them as always, so a notification from here can never lose or duplicate a message in the conversation. It decrypts only to know whether the last new one from each friend is a message or an invitation; the body is the same «Message from <nickname>» / «<nickname> invites you to a game», never the text.
- **Texts.** On Android `friends_texts` also writes the templates to `app_data_dir/friends/notification-texts.json` (`background::save_texts`): the worker has no screen. Without that file nothing is shown.
- **No repeats.** `app_data_dir/friends/notified.json` keeps the ids already notified that are still on the server (`background::notifications_for` keeps only those, so the list never grows beyond what is pending). A message nobody collected does not notify again every 15 minutes.
- **The key.** The worker reads the identity like `net::identity::load_or_create` chooses it: the clear `identity/key` if present, otherwise `identity/key.sealed` opened with the same Keystore key (`Vault` object in `AndroidExtraPlugin.kt`, alias `proxy-builder-identidad`, shared with `vaultSeal`/`vaultOpen`). While the updated app has not moved the folder yet, it reads 4.1's `identidad/clave` and `clave.sellada`. 🛑 It never writes, renames or deletes identity files: sealing what is in clear is the app's job at start-up. The 32 bytes go to Rust through JNI and are zeroed on both sides afterwards.
- **Scheduling.** `sync_now::start` (when friends are on) calls `android::friend_notifications(Some(app_data_dir))`, which hands the data folder to Kotlin (`SharedPreferences`) and enqueues the unique periodic work `tapete-friend-notifications` with `KEEP` (scheduling it again does not duplicate it); `friends_disable` cancels it (`None`). Scheduling also cancels 4.1's job, `tapete-avisos-amigos`. The folder is passed rather than guessed so that `TAPETE_PERFIL` profiles work too.
- **Permission.** Android 13+ needs `POST_NOTIFICATIONS`. `friends_enable` asks for it (`android::request_notification_permission`, only while the state is still «prompt») at the moment the person accepts using the server, not before. Without it, or with notifications off, the worker does nothing.
- **Skipped when in front.** If the app process is in the foreground the worker returns at once: the open app already syncs every 60 s.
- **One look for every friends notification on Android.** `FriendNotificationsWorker.notifyFriend` (companion, also reachable from Rust as `android::notify_friend` → `friendNotification` in the plugin) is used both by the worker and by `notifications.rs` with the app open: `tauri-plugin-notification` would show its generic «ⓘ» icon and, on layers such as MIUI that show the notification expanded, an empty body. Ours sets `BigTextStyle` so the text is there expanded too, `CATEGORY_MESSAGE` and the green accent. On desktop the plugin is still used.
- Channel `default` (the same as `tauri-plugin-notification`, so both share the system settings), small monochrome icon `res/drawable/ic_tapete_notification.xml` in the plugin, one notification per friend (id = hash of the key, the next replaces the previous), tapping opens the app. `consumer-rules.pro` keeps `NativeBridge`, `FriendNotificationsWorker` and `AvisosAmigos` from R8. `AvisosAmigos` is an empty subclass under the class name 4.1 gave WorkManager, which stores it with the queued job: it must stay while a 4.1 installation may still update. Rust exports `Java_com_estigio_tapete_extra_NativeBridge_checkNotifications` (the `jni` crate, Android-only dependency, same version tao already uses).

**Why WorkManager and not a push service:** push (FCM) would need Google Play Services and a Firebase project, and would give a third party a token for every device. A 15-minute check is the minimum Android allows for periodic work and is enough for messages between friends; it costs one small signed request with network available and nothing otherwise.

Inferred: Android may delay the work further in battery saver or Doze, and on some manufacturers' builds a swiped-away app is treated as force-stopped (WorkManager then reschedules at the next start).

## Invitations to a game

Inviting works like on Steam: no code to copy.

- **From the waiting room** (host only), «Invite friends» (`features/table/net/invite-friends.tsx`) lists every friend whose key is valid, the available ones first (then away, do not disturb and offline), each with «Invite» (then «Invited»).
- **From a conversation**, «Invite to a game» is always there unless this app is already in a started game or is a guest in someone else's. With a waiting room of mine open it sends the invitation right away («Invite to your game»). Without one it sets `useFriends.inviteTo`, closes «Friends» and goes to «Play»: the entry opens «Play online», which **creates the game by itself** with the deck chosen there as soon as it is ready, and `InviteFriends` sends the invitation once the code exists (it reads and clears `inviteTo` from the store in one step, so an effect that runs twice does not send it twice). With no deck chosen, a notice asks for one.

Either way the message is of type `invitation` with the game's direct code. `friends_invite` passes the code through `net::code::relay_only`, which keeps only the relay address and drops the host's IP addresses (and fails with `reason: no_relay` if there is no relay). **Why:** the server and the friend's device should not learn the host's network addresses; the relay is enough to connect and iroh upgrades to a direct path on its own. The recipient's «Join» (`useFriends.requestJoin`) opens «Play online» and **joins at once as a player** with the deck and list chosen in «Play»: pressing «Join» on the invitation is already the person's own decision, so no second tap is asked for. Without a chosen deck the code stays in «Join with a code» with a notice to pick one.

## Links and the QR

| Link | Use |
|---|---|
| `https://tapete.zodhub.app/friend/<TAP-…>` (`deep_link_friend`) | Shared to be added as a friend. The QR of my own code (`friends_qr`) encodes this link, so any phone camera opens it |
| `https://tapete.zodhub.app/join/<code>` (`deep_link_invitation`) | Shared to invite to a game; built with `relay_only`, so without IPs. «Copy link» and «Share» in the online-play dialog use it |
| `tapete://amigo/<TAP-…>` | Deep link that opens «Friends» with the code in «Add» |
| `tapete://unirse/<code>` (and `proxybuilder://unirse/…`) | Deep link that opens «Play online» with the code filled in |

The shared links are the web ones because they work for everyone: the website opens the app with whichever scheme the installed version understands, or sends the person to download it. The `tapete://` links are what the website (or the OS) uses to open the app. A deep link never acts on its own: it only fills a field. «Add» accepts a bare code, a web link or a `tapete://amigo/` link (`deep_link::pasted_friend_code`, which also normalises Crockford look-alikes such as `O`→`0`); on mobile it can scan the QR with the camera (`lib/scanner.ts`). The join field (`features/table/net/code.ts`) also accepts the web `/join/` link.

«Last seen» is shown as relative time in the interface language (`last-seen.ts`, `Intl.RelativeTimeFormat`: «5 minutes ago»).

A friend's secondary actions (safety number, remove, block, report) are a dropdown on desktop and a sheet that slides up on a phone (`FriendMenu` in `conversation.tsx`), like every other phone menu. The dialog has a fixed height only with the list or a conversation (so it does not jump between them); the consent screen takes the height of its text. On a phone on its side with the keyboard open, the dialog title hides itself so the conversation keeps the ~150 dp that remain (see [Mobile](Mobile)).

## Changing identity

Importing another identity (`net_identity_import`) makes this device a different person for the server: different key, code, friends and cursor. `sync_now::key_replaced` waits for any running round, clears `friends.code`, `friends.cursor` and `friends.hello`, forgets the cached friend list, and triggers a new `hello`. Stored conversations stay on disk.

## Leaving

`friends_disable(deleteOnServer, deleteLocal)` (the «leave» section at the bottom of `friend-list.tsx`):

- `deleteOnServer`: `DELETE /me` first; the server deletes the key with its friendships, blocks, messages and receipts (`not_registered` is accepted as already done). The local code, cursor and fingerprint are cleared.
- `deleteLocal`: `store::friends::delete_all` deletes the conversations and key records on this device.
- Always: `friends.active = "0"`, and the loop stops at its next wake-up.

Removing or blocking a friend (`friends_remove`, `friends_block`) also forgets that conversation locally (`store::friends::forget`). A block is invisible to the blocked person: for them your code «does not exist». `friends_report` sends a report with a reason and an optional note, never messages. `friends_new_code` replaces the friend code; the old one stops working.

## Local storage

Migration `0010_amigos.sql` creates the tables; `0013_english_names.sql` gives tables, columns and stored values their English names (below):

- `friend_messages`: the decrypted conversation (`friend` = friend's identity hex, `mine`, `kind`, `body`, `sent` = sender's clock, `received_order` = this device's clock, which orders the conversation, `status`, `client_id`, `server_id`).
- `friend_keys`: per friend, the last seen encryption key, `verified`, `changed` and `read_up_to` (unread counts).

Migration `0011_amigos_alias.sql`: `friend_aliases` (`friend`, `alias`, `note`), what I note about a friend, only for me. A separate table because a `friend_keys` row is born with the friend's encryption key, and these can be set before; a row with neither is deleted.

Settings in `app_settings`: `friends.active`, `friends.cursor`, `friends.hello`, `friends.code`, `friends.status` (4.1's `amigos.activo`, `amigos.cursor`, `amigos.hola` and `amigos.codigo`, renamed by migration `0014_english_settings.sql`).

## Errors

Server errors (`{ code, params }`) reach the screen as `ErrorCode::Server` with `params.code` set to the server's code; `src/lib/errors.ts` has a sentence for each (`clock_skew`, `friend_code_not_found`, `not_friends`, `recipient_inbox_full`, `app_outdated`, `maintenance`…). Network failures go through `error::network_error`/`error::http_status_error` like every other HTTP client, and the client comes from `tls.rs`.

## Server address

`client::PRODUCTION` is `https://tapete.zodhub.app`. In debug builds `TAPETE_SERVER` overrides it (for example a local server on port 1530), read at start-up or, since an Android app never sees the variables of whoever launches it, at compile time (`TAPETE_SERVER=http://10.0.2.2:1530 pnpm tauri android dev` reaches the host's server from the emulator).

## Tests

- `signature.rs` and `encryption.rs` check the shared vectors `src-tauri/src/friends/vectors/signature-v1.json` and `encryption-key-v1.json`. **They are an exact copy of the server's `tests/vectors/`** (same file names): if either side changes them, both must change, or the app and the server stop understanding each other.
- `server_tests.rs` (`#[ignore]`) runs two fresh identities against a real server: register, befriend, exchange an encrypted message and an invitation, acknowledge, and see the delivery receipt. Run with `TAPETE_SERVER=http://127.0.0.1:1530 cargo test --lib friends::server_tests -- --ignored`.
- `server_tests.rs` also checks the background path against the real server: one notification with the nickname, none on the next round, and the message still pending for the app.
- `background.rs` checks one notification per friend without the text, no repeats, ids collected by the app dropped, undecryptable messages ignored, and nothing without the screen's texts.
- `client.rs` reads an SSE stream split anywhere; `store/friends.rs` sets, clears and forgets a friend's name and note; `background.rs` uses the name I gave in the notification.
- On the server, `lib/domain/events.test.ts` (who gets each notice) and `tests/api/live.test.ts` (request, acceptance, message and typing arrive over `/events`; typing only from a friend; online while connected).
- `notifications.rs` checks that a notification carries the nickname and never the text, also with the texts 4.1 saved; `src/features/friends/__tests__/last-seen.test.ts` covers the relative time.

## See also

- [Online Play](Online-Play)
- [Game Table](Game-Table)
- [Rust App Layer](Rust-App-Layer)
- [Storage and Blobs](Storage-and-Blobs)
- [IPC and Error Handling](IPC-and-Error-Handling)
- [Mobile](Mobile)
- [State Stores](State-Stores)
