# Online Play

**English** · [Español](Juego-en-línea)

Playing the [Game Table](Game-Table) with other people. The game itself is **peer to peer** over [iroh](https://www.iroh.computer/) (QUIC addressed by public key, direct path with relay fallback): one app is the **host** and orders every event; the others are **guests**. A small **room server** (Node + TypeScript, a separate repository cloned at `server/`) only brings people together: identity without accounts, playgroups, invitations, rooms, signalling, choosing the host by latency and naming another one if it drops. There is also a **direct code** (`PB1-…`) that works with no server at all.

Source: `src-tauri/src/red/` (network), `src-tauri/src/red/servidor/` (room-server client), `src-tauri/src/commands/{red,salas}.rs`, `src/features/mesa/red/` (direct code and network status on the table), `src/features/salas/` (playgroups and rooms), `src/stores/{red-store,salas-store}.ts`, and the server in `server/` (`src/`, `docs/protocolo.md`, `docs/despliegue.md`).

## Topology and trust

```mermaid
flowchart LR
  subgraph Partida["Game (P2P, iroh)"]
    H["Host app<br/>orders events"]
    G1["Guest"]
    G2["Guest"]
    S["Spectator"]
    G1 -- "intentions" --> H
    G2 -- "intentions" --> H
    H -- "events + hash every 50" --> G1
    H -- "events + hash every 50" --> G2
    H -- "spectator view + patches" --> S
  end
  SRV["Room server<br/>(WebSocket, SQLite)"]
  R["iroh-relay<br/>(own, with callout)"]
  H -.-> SRV
  G1 -.-> SRV
  G2 -.-> SRV
  R -. "may this key relay?" .-> SRV
  H <-. "only if no direct path" .-> R
```

- **Star around the host.** Guests send *intentions* (`Accion` with an id); the host resolves them with the engine (permissions, randomness), applies them and broadcasts the resulting *events* in `seq` order. There is no client prediction: with 20–100 ms between friends it is not noticeable, dragging is local anyway, and prediction would complicate randomness and undo.
- **Every player keeps the whole game**, hidden zones included; Rust only shows the screen what that player may see (`mesa::vista` with `Mirador::Jugador`). That makes host migration trivial (anyone can carry on) and keeps one code path. Cheating is out of scope: a player could read their own copy. **Spectators** never receive the game, only their view (`Mirador::Espectador`) and its patches: hidden identities never travel to them.
- **The server is not in the game path.** If it goes down, games continue; only host migration waits until it is back.
- **Identity = the installation's iroh key** (`app_data_dir/identidad/clave`, ed25519). The same key identifies the player in P2P and on the server; nickname and avatar go in `app_settings` (`red.apodo`, `red.avatar`).

## The node (`red/nodo.rs`, `red/mod.rs`)

`Red` (in `AppState`) holds the key, the lazily started `Endpoint`, the current P2P role (`Sala::Anfitrion` / `Sala::Invitado`), the room-server client and the current server room (`Salon`). ALPNs:

| ALPN | Use |
|---|---|
| `proxy-builder/mesa/1` | the game protocol (one bidirectional stream per connection; further streams are image requests) |
| `proxy-builder/img/1` | images, for a direct connection (the mesh) |
| `proxy-builder/ping/1` | the room mesh: a light connection only to measure latency and path |

Relays: `Relay::N0` (n0's public relays), `Relay::Propio(url)` (`RELE_PROPIO` in production once there is a domain) or `Relay::Ninguno` (LAN/tests). Relay certificates are verified with the system's roots (`CaTlsConfig::system()`, feature `platform-verifier`), as reqwest and the server client do. In debug, `PB_RELAY` overrides it (`none` or a URL).

## The game protocol (`red/protocolo.rs`)

Frames are a `u32` big-endian length plus JSON (decision: JSON is small enough, debuggable, and the same shapes serve fixtures and saved replays). Limits are checked **before** reading: 4 KiB for the `Hola` (which must be first, within 5 s), 64 KiB in general, 2 MiB for a `Preparacion` (a prepared deck, validated by `validar_deck`), 4 MiB for whole-game messages. Datagrams (≤ 1,200 bytes) are defined for latency and live drag (`Latido`, `Eco`, `Fantasma`, `Senal`) but not used yet.

- To the host (`AlHost`): `Hola {protocolo, version_app, version_catalogo, rol, apodo, secreto, ultimo_seq, epoch}`, `Preparacion {deck}`, `Intencion {id, accion}`, `Pide {desde_seq}`, `Adios`.
- From the host (`DelHost`): `Sala {jugadores}`, `Bienvenida {epoch, yo, partida, nodos}`, `Evento {epoch, evento, confirma, huella}`, `Rechazo {id, motivo}`, `VistaEspectador`, `ParcheEspectador`, `Cerrada`.

Example messages for other clients are generated to `src-tauri/src/red/fixtures/` (`PB_FIXTURES=1`). App and catalogue versions must match exactly or the host answers `Rechazo {motivo: "version"}`.

A detail that bit: the engine's ids (`IdCarta`, `IdJugador`, `IdEquipo`) are map keys inside the `Partida`; inside an internally tagged enum (`DelHost`, `Cambio::Restaurar`) serde buffers the JSON and those keys arrive as strings. The ids therefore deserialize from a number **or** a numeric string (`mesa::ids`, test `de_clave_de_un_mapa_dentro_de_un_enum_etiquetado`); the format does not change.

## Host and guest (`red/anfitrion.rs`, `red/invitado.rs`, `mesa/sesion.rs`)

- **Host** (`Anfitrion`): admits whoever brings the secret (direct code) or whose node is in the server room (`permitir_solo`); keeps the room (nickname, role, deck); limits intentions to 30 per second and drops repeated ids; `difundir` sends each event to players (with `confirma` for the sender's intention and the state hash every 50 events) and its patch to spectators (the whole view after an undo). The host is player 0 and its session is a normal one with `ModoDeshacer::UltimaPropia` (undo only your own last action, if nobody acted after).
- **Guest** (`Invitado`): keeps the whole game from the `Bienvenida` and applies events in `seq` order (`Sesion::recibir`): a gap asks for the missing events (`Pide`), an event that does not fit or a different hash asks for the whole game. Pending intentions are resent after reconnecting (the host drops the ones it already applied). If the connection drops it retries 5 times (1, 2, 4, 8, 16 s) and the screen shows «Reconectando…»; it does not save the game (the host does).
- **Spectator** (`red/mirada.rs`, `AppState.mirada`): no session, only the view and its patches; `mesa_accion` answers `Rejected {motivo: "espectador"}`.

The screen does not know whether it is local or online: it subscribes to the same channel (`MensajeMesa`), plus `Rechazo {motivo}` for an intention the host refused. Network notices (`AvisoRed`: lobby, started, reconnecting, connected, lost, closed, rejected) arrive as `red://aviso`.

## Images (`red/imagenes.rs`)

- **Own images** (uploaded, edited or designed cards, playmats, custom backs) travel by SHA-256. A guest asks the host over the same connection (one stream per image); the host, if it lacks it, asks the owner and keeps a copy. Nobody needs anyone's address but the host's.
- **Scryfall images** do not travel: each app downloads them from `cards.scryfall.io` (added to `fuentes::PERMITIDOS`), up to 4 at a time.
- They are fetched **when the screen asks** for `pbimg://…/m/…` and the file is missing (the protocol handler calls `imagenes::asegurar`), so what is visible comes first.
- On arrival: size cap (4 MiB a card, 8 MiB a playmat), the hash, then sanitising with `fuentes::limpiar_imagen_con` (keeps the aspect ratio, always JPEG 85; 745 × 1040 for cards, 2560 × 1600 for playmats). The sanitised image goes where the own one would (`app_cache_dir/mesa/<2 hex>/<sha256>.jpg`) and the received bytes to `app_cache_dir/mesa/r/` (they are the ones whose hash matches, to pass on). Only images of the current game are served.

## Direct code (no server)

«En red…» in the «Jugar» entry (`red-dialog.tsx`): create a game (`red_crear`) and share the code, or paste one to play or watch (`red_unirse`, a job that prepares the deck first). The code `PB1-<base64url>` carries the host's `EndpointAddr` and a 16-byte secret (`red/codigo.rs`, constant-time comparison). The host starts with those who sent a deck (`red_empezar`; players without a deck are rejected with `sin_deck`; sparring is off online). Leaving the table leaves the game; when the host leaves, it closes for everyone.

## The room server

Separate repository `proxy-builder-server`, cloned inside the app checkout at `server/` and ignored by the app (`.gitignore`): its pushes do not trigger the app's CI. Node ≥ 22.13 (`node:sqlite`), `ws`, `zod`; SQLite in one file for players, playgroups and invitations; rooms live in memory. Protocol in `server/docs/protocolo.md`: one WebSocket `/v1/ws`, one JSON object per message with its type in `t`, `id`/`re` to pair requests and answers, 16 KiB per message, 20 messages per second, three malformed messages in a row close the connection.

- **Identity without accounts:** the server sends a 32-byte `reto`; the app signs `proxy-builder/v1/<nonce>` with its iroh key (`hola`). At most 3 connections per key.
- **Playgroups**, invitation only: owner, admins and members; owner and admins invite (7 days by default, with optional use cap) and kick; the owner hands the role over before leaving (the last one leaving deletes the group). Limits: 100 members, 50 playgroups per key, 20 live invitations. Codes are 10 Crockford base32 characters (case, dashes, `I/L/O` forgiven).
- **Rooms:** created from a playgroup (members join by id) or loose (only by a room invitation); up to 10 players and 10 spectators; each member sends its iroh address (`sala_direccion`) and the name of its prepared deck (`sala_deck`), and everyone receives `sala_estado`.
- **Choosing the host** (`eleccion.ts`, pure): each candidate's cost is its **worst** RTT to the others; relay paths ×1.5, missing pairs 1,000 ms, mobile ×3. Lowest cost wins; ties by mean, then by arrival. It runs when the creator starts, with every latency row or 5 s later.
- **Host migration** (`salas.ts`): only the server raises the `epoch`. The host changes if (a) its WebSocket closes and does not come back within 4 s; (b) at least half of the other players report `sala_host_caido` for the current epoch and the host does not answer a probe within 3 s; (c) that half keeps reporting for 10 s although the host answers the server (it lost iroh but not its WebSocket). The next online player in the succession becomes host; the old one goes to the end.
- **Restarts:** rooms are re-registered by the apps (`sala_unirse` with `registro`), and the server adopts the highest `epoch` brought, never lowering it.
- **Relay callout:** `POST /relay/permitir` (local only, with the relay's bearer token if `PB_RELAY_TOKEN` is set) answers `200 true` when the key has an open connection or is in a live room.

Contract tests keep both sides aligned: the app writes its client messages to `src-tauri/src/red/servidor/fixtures/al-servidor.json` (`PB_FIXTURES=1`) and the server validates them with its zod schemas; the app reads the server's examples (`server/test/ejemplos/del-servidor.json`) and checks it understands them. Each side skips the other's check if it is not there.

## Rooms in the app (`red/servidor/`, `commands/salas.rs`, `features/salas/`)

- `cliente.rs`: the WebSocket (tokio-tungstenite with rustls and the system verifier), the signed challenge, reconnection (1, 2, 4… up to 30 s), a `ping` every 20 s (nginx cuts 120 s of silence), `pedir` with a 10 s timeout (server errors as `ErrorCode::Server` with `params.code`, no connection as `ErrorCode::Network` `sin_servidor`) and `al_volver` (what to resend after reconnecting: re-register the room, address, deck).
- `sala.rs` (`Salon`): while in a room the node runs its own **acceptor** (mesh, images and, if host, the game), a **mesh** task that every 10 s opens a light `ping` connection with each other member and reports RTT and path (`sala_latencias`, and `salas://enlaces` to the screen), and a **watcher** that, while the guest has lost the host, sends `sala_host_caido` every 2 s.
- On `sala_host`: the elected host opens the `Anfitrion` (only the room's nodes may enter) and starts the game when every player is connected with a deck, or after 20 s; the others connect to it with their deck. With a game already running (a new `epoch`), the new host continues with its copy (`Anfitrion::desde` with the players' nodes) and the others reconnect with their last `seq`. Known limit: if the old host had sent an event to some players only, the new host's copy wins.
- Screen: «Con amigos…» opens «Jugar con amigos» (`salas-dialog.tsx`): playgroups with online dots, invite, join with a code, new room; the lobby (`sala-espera.tsx`) shows each member's deck and this app's link to them (ms, direct or relay). Events: `salas://conexion`, `salas://playgroups`, `salas://sala`, `salas://host`, `salas://fuera`, `salas://enlaces`.
- Server URL: `red::servidor::url()`: `PRODUCCION` (none yet: the dialog says there is no server and points to the direct code); in debug `PB_SERVIDOR` overrides it.

On the table, the player chips (`estado-red.tsx::SelectorTablero`) switch between boards (`mesa-store.mirando`, `tableroDe`); a rival's hand shows as backs. The bar hides sparring, and restart/finish for non-hosts; spectators only get the log, shortcuts, full screen and exit.

## Deployment

`server/docs/despliegue.md` (tested locally with nginx, a test CA and `iroh-relay` 1.4.1): systemd units for the server (127.0.0.1:8787) and the relay (127.0.0.1:3340, HTTP; nginx terminates TLS), nginx for `juego.DOMINIO` (`/v1/ws`, `/healthz`, `/relay/` denied) and `relay.DOMINIO`, the shared callout token, firewall (80/443 only) and a daily SQLite backup timer. QUIC address discovery (needs TLS on the relay) stays off.

## Several instances on one machine

Debug only: `PB_PERFIL=<name>` gives the instance its own data (`app_data_dir/perfiles/<name>`), cache, webview data and identity, no window-state, and the profile in the window title. With `PB_RELAY=none` (LAN) and, for rooms, the local server (`cd server && pnpm dev`) plus `PB_SERVIDOR=ws://127.0.0.1:8787/v1/ws`. See [Development Setup](Development-Setup).

## Not done yet

- Live drag ghosts, cursors and pings (E7), and latency/clock offset for the turn timer (E10): the datagrams exist in the protocol, nothing sends them.
- «Originals in my language» for an opponent's Scryfall cards (E9.2–3).
- Full mesh image requests between guests (they go through the host).

## See also

- [Game Table](Game-Table)
- [Game Engine](Game-Engine)
- [Rust App Layer](Rust-App-Layer)
- [Storage and Blobs](Storage-and-Blobs)
- [IPC and Error Handling](IPC-and-Error-Handling)
- [Development Setup](Development-Setup)
- [Testing and CI](Testing-and-CI)
- [File Index](File-Index)
