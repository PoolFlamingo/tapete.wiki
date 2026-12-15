# Rename to Tapete

**English** · [Español](Cambio-de-nombre-a-Tapete)

From version 4.0.0 the app is called **Tapete** (it was *Proxy Builder*). This page says what changed, what did not and why, for anyone who already used the app, or who finds an earlier name in an old file.

## What changes

- The name you see: window titles, the logo (the card on green cloth, from the website), Settings, dialogs, installers and release files (`Tapete_<version>_android-arm64.apk`).
- The interface texts, in all 15 languages, and the `User-Agent` of every request (`Tapete/<version>`).
- The links you share: `https://tapete.zodhub.app/join/<code>` and `https://tapete.zodhub.app/friend/<code>`, which open the app or take the person to download it. The app also opens `tapete://` links.
- The default colour theme is a green («Nature»), like the logo. Anyone who had chosen a theme keeps it.
- Everything Tapete prints or exports carries a «Tapete · Not for sale» stamp ([The Card Stamp](The-Card-Stamp)).
- The repositories, now `PoolFlamingo/tapete` and its wiki. GitHub redirects the old names, which is what lets old installed copies keep updating and downloading packs.

## The technical names (4.3)

4.0.0 left the technical names alone, so as not to break anything. 4.3 changes them too, and keeps **reading** the earlier ones:

| What | Up to 4.2 | Now | With an earlier version |
|---|---|---|---|
| Deck file | `.pbdeck`, format `proxy-builder-deck` | `.tapdeck`, format `tapete-deck` ([Deck Package Format](Deck-Package-Format)) | The old files still open. An app up to 4.2 does not open a `.tapdeck` |
| Game and deck codes | `PB1-`, `PBD1-` | `TP1-`, `TPD1-` | The old ones are still read. An app up to 4.2 does not read the new ones |
| Network protocols | `proxy-builder/{mesa,img,deck}/1` | `tapete/{table,img,deck}/1` | Both are offered and accepted ([Online Play](Online-Play)) |
| Nearby devices (mDNS) | `pbdeck` | `tapdeck` | Both are announced and searched |
| Exported identity | `kind` `proxy-builder-identidad` | `tapete-identity` | The old files are still imported |
| Preferences (`localStorage`) | `proxybuilder.*` | `tapete.*` | Moved once at startup ([State Stores](State-Stores)) |
| Program, crates and package | `proxy-builder`, `proxy_builder_lib`, `proxy-core` | `tapete`, `tapete_lib`, `tapete-core` | [Releases and Auto-Updates](Releases-and-Auto-Updates) |
| Log file | `proxy-builder.log` | `tapete.log` | Renamed at startup |
| Debug variables | `PB_*` | `TAPETE_*` (`PB_TAPETE` is `TAPETE_SERVER`) | |
| Image protocol of the screen | `pbimg://` | `tapimg://` | Nothing stored it |
| Frame packs path | `PoolFlamingo/proxy-builder-packs` | `PoolFlamingo/tapete-packs` | GitHub serves both |

What an app up to 4.2 cannot do is open a `.tapdeck` or read a `TP1-`/`TPD1-` code. Passing decks to a nearby device works with either version: the app sees the other one's and writes the format it reads.

## What does not change

Your decks, games, identity and settings carry over. These names stay for good, because changing them would lose something for people who already have the app:

| Kept | What would break |
|---|---|
| The application identifier `com.estigio.proxybuilder` and the data folders that come from it | Android would treat the new app as a different one (no update in place, and uninstalling deletes the library); on desktop the data folder would change and decks and identity would look lost |
| The signing keys of the updater and of the APK | Nobody would receive more updates |
| The Android Keystore alias that seals the identity, `proxy-builder-identidad` | The sealed identity could never be opened again |
| The `proxybuilder://` links, accepted beside `tapete://` | Links already sent would stop opening the app |
| The theme's preferences (`proxybuilder.theme` and the rest) | Nothing: they belong to `theme-provider.tsx`, a read-only file shared with another project |

The installers take care of the old copy: the `.deb` and `.rpm` declare that they replace `proxy-builder`, and the Windows installer silently uninstalls the old «Proxy Builder» (keeping the data). Details and caveats in [Releases and Auto-Updates](Releases-and-Auto-Updates).

4.1.2 moved the names inside the data, the files and the messages from Spanish to English, still reading everything 4.1 wrote; what 4.1.2 writes or sends, 4.1 cannot read (see [Releases and Auto-Updates](Releases-and-Auto-Updates)).

## Why

The old name described one function (proxies) and made the app look like a «proxy site» to the places where Magic players meet, when it has become a place to prepare, test and play decks. Printing remains a feature, with the stamp that says what the cards are.

## See also

- [Releases and Auto-Updates](Releases-and-Auto-Updates)
- [The Card Stamp](The-Card-Stamp)
- [Friends and Messages](Friends-and-Messages)
- [Conventions](Conventions)
- [License](License)
