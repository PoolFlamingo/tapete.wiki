# Bracket y combos de Commander

[English](Commander-Bracket-and-Combos) · **Español**

La pestaña «Bracket» de las [Estadísticas](Estadísticas) dice en qué bracket oficial de Commander está un mazo, qué lo decide (sus combos incluidos), qué habría que quitar para estar en uno más bajo, cómo de fuerte juega y en qué turno gana. El bracket sale solo de las reglas oficiales; la nota de potencia y los turnos son estimaciones de la app y nunca lo cambian.

## Arquitectura

```mermaid
flowchart LR
    UI["BracketTab"] -->|"deck_stats(…, combos)"| ST["commands/stats.rs: with_combos"]
    ST --> LOOK["combos::look"]
    LOOK -->|"lo guardado"| DB[("deck_combos")]
    LOOK -->|"lo que falta"| Q["combos::queue (de uno en uno)"]
    Q -->|"POST /api/v1/combos"| SRV["Servidor de Tapete: lib/combos"]
    Q -.->|"si no responde"| SB["Commander Spellbook: estimate-bracket"]
    CS["Fichero de Commander Spellbook"] -->|"cada día a las 00:00 UTC, o a mano"| SRV
    Q -->|"combos://updated"| UI
    ST --> CORE["tapete-core::stats::{bracket, combos}"]
    UI -->|"deck_bracket_report"| REP["tapete-core::stats::{goldfish, power}"]
```

| Ruta | Qué |
|---|---|
| `src-tauri/crates/tapete-core/src/stats/bracket.rs` | Los límites de cada bracket, los motivos y los cortes (`assess`); el bracket propio de cada carta (`card_bracket`) |
| `…/stats/combos.rs` | Qué consigue un combo y qué significa para el bracket |
| `…/stats/goldfish.rs` | Mil partidas sin rivales que estorben: en qué turno gana |
| `…/stats/power.rs` | La nota, su margen y lo segura que es |
| `src-tauri/src/combos/` | Preguntar (`client`), la cola en segundo plano (`queue`) y lo que se sabe de un mazo (`look`, `leaders`) |
| `src-tauri/src/store/combos.rs` | Lo guardado (migración 17) |
| `src/features/stats/bracket/` | La pestaña |

## Qué combos cuentan

Las reglas oficiales prohíben los «combos de dos cartas» en los brackets 1 a 3 sin definirlos, y dicen que se trata de los intencionados. Por eso hay tres pesos (`ComboWeight`), que se calculan igual venga de donde venga el combo:

| Peso | Cuándo | Qué hace |
|---|---|---|
| `Counts` | Dos cartas, sin necesitar nada más, y con la etiqueta más fuerte de Commander Spellbook (`R`) o un resultado que basta por sí solo (`S`) y que gana, hace un bucle o bloquea | El mazo es bracket 4 como mínimo |
| `Doubtful` | Cualquier otro de dos cartas (un bucle infinito que por sí solo no hace nada, un bloqueo parcial, «a sacrifice outlet»…); uno que exige un comandante concreto cuando el mazo no dice quién lo lidera; uno claro del comandante y **dos** cartas más | Se avisa, sin subir el bracket |
| `Larger` | Tres cartas o más | Solo se enseña: las reglas no dicen nada de ellos |

- La velocidad del combo no importa: las reglas oficiales la quitaron.
- El comandante es una de las dos cartas. Commander Spellbook no lo cuenta; aquí, el comandante con dos cartas más es solo un aviso.
- **«No es intencionado»** saca de la cuenta un combo claro. Se guarda con el mazo (`deck_dismissed_combos`, sin tocar `updated_at`), se copia al duplicarlo y viaja en el `.tapdeck` (`library.dismissedCombos`). El texto para la mesa lo sigue nombrando: los demás tienen que saberlo.
- Un combo que niega tierras en masa se señala, porque solo el bracket 5 lo admite; cuenta como combo y no como negación de tierras, porque la definición oficial es de cartas.
- La estimación del mazo que hace Commander Spellbook no se usa nunca: el resultado tiene que ser el mismo desde las dos fuentes.

## Motivos y cortes

`Bracket.reasons` son todas las reglas que dejan al mazo fuera del bracket de debajo, no solo la primera. `Bracket.cuts` dice, para cada bracket inferior, qué tiene que salir (`remove`) y qué se puede elegir (`choose`: N cualesquiera de estas). Para los combos es el menor conjunto de cartas que los rompe todos (exacto hasta 12 combos, de una en una por encima), prefiriendo una carta que otra regla ya quiera fuera y nunca el comandante si hay otra manera. Un test comprueba en 200 mazos al azar que hacer lo que dice un corte deja siempre el bracket prometido. La app nunca quita una carta por su cuenta: las selecciona en el mazo.

## De dónde salen los combos

- **El servidor de Tapete** (`POST /api/v1/combos`, en su `docs/api.md`) guarda los datos de Commander Spellbook y responde a todas las apps. Commander Spellbook pide copiar el fichero que publica en vez de pasar por su API, y que se le dé crédito con un enlace, que llevan la pestaña y la web. El servidor los renueva cada día a las 00:00 UTC, o a mano desde su panel. Si más del 1 % de los combos revisados (estado `OK`) no tiene la forma esperada, da por hecho que ha cambiado un campo, se queda con los datos anteriores y vuelve a probar cada media hora. Los demás (los ejemplos, `E`) se saltan antes de mirar su forma: vienen a medio rellenar y no se usan nunca, así que no deben parar una renovación.
- **Si no responde** (sin conexión, 404, 5xx o algo que no es el JSON esperado), la app pregunta por ese mazo a Commander Spellbook (`estimate-bracket`, que da solo los combos completos) y deja en paz al servidor diez minutos. Con un 429 espera; una petición mal hecha no va a ninguno. La biblioteca, que pregunta por todos los mazos, nunca pregunta a Commander Spellbook.
- 🛑 **Lo que sale** son los oracle ids de las cartas y cuáles lideran el mazo: nunca su nombre ni la identidad (la petición no va firmada y no necesita Amigos). «Buscar combos en internet» (`combos.online`) lo apaga; viene encendido porque un bracket sin combos engaña.
- **Lo guardado** (`deck_combos`) va por la huella de las cartas y los comandantes, así que los mazos iguales lo comparten. Vale hasta las siguientes 00:00 UTC (una semana para la biblioteca); mientras tanto cuenta lo viejo. Sin nada guardado, la pestaña dice «Sin comprobar: puede haber alguno», nunca que no hay.
- **Nadie espera a la red**: `deck_stats` cuenta con lo guardado, encola lo demás y el diálogo vuelve a contar con `combos://updated`. Un mazo por el que no se pudo preguntar se deja cinco minutos; si no, volver a contar lo encolaría para siempre. Un fallo en segundo plano no cuenta para una pantalla: la biblioteca solo pregunta a nuestro servidor, y una pantalla puede preguntar además a Commander Spellbook. Así que las estadísticas preguntan aunque la biblioteca acabe de fallar, y si llegan mientras la pregunta de la biblioteca está en marcha y esta falla, se repite para la pantalla (`queue.rs`, `failed` y `also_for_screen`).
- **Quién lidera el mazo** (`combos::leaders`): los comandantes de la lista para jugar que se mira; para el deck entero, los de su lista escrita y, si no hay, los de sus listas para jugar si coinciden todas.

El bracket es el mismo en la pestaña, el Resumen y la biblioteca porque los tres pasan por `with_combos`; los detalles guardados de la biblioteca se descartan para ese mazo (`DetailsCache::forget`) cuando cambian sus combos, su formato, sus listas para jugar o lo que no es intencionado.

## En qué turno gana (`goldfish.rs`)

Mil partidas de hasta 15 turnos. Siete cartas, un mulligan gratis y luego una carta menos, hasta cinco, quedándose con dos a cinco tierras. Cada turno juega una tierra, rampa, lo que necesita un combo, cartas que roban o buscan, el comandante y las criaturas que más pegan por su coste, y ataca con todo.

- Cuenta el combate (40 de vida cada uno), el daño de comandante (21), el veneno (10) y los combos ganadores del mazo. Un bucle infinito que no gana por sí solo (maná infinito) se da por ganador dos turnos después.
- Los muros solo pegan con algo que se lo permita (`by_toughness`: Arcades, High Alert).
- Lo que da es la partida mediana y la mejor de cada veinte. Las mismas cartas dan siempre los mismos números, en cualquier orden: la semilla sale de sus nombres ordenados.
- No juega bloqueos de mesa, equipos ni motores de varias cartas, y una fuerza desconocida (`*`) es 0; `unknownPower` y `unknownCards` dicen cuántas. Por eso 🛑 nunca decide el bracket.

## La nota de potencia (`power.rs`)

| Parte | Peso |
|---|---|
| Rapidez | 50 % |
| Interacción (proporción de las cartas que no son tierra) | 15 % |
| Rampa y maná rápido | 10 % |
| Tutores | 10 % |
| Robo | 10 % |
| Coste medio | 5 % |

Cada parte se lee de una tabla de puntos al principio del fichero. Son cifras propias de la app, ajustadas con los mazos de `tests/data/power.json` (las medias de EDHREC de cada bracket, preconstruidos y los de ejemplo): los preconstruidos caen entre 3,8 y 5,3, los medios entre 3,6 y 6,3 y las medias competitivas entre 7,3 y 8,9. `tests/power.rs` falla si uno se mueve más de 0,3; para verlos todos, `cargo test -p tapete-core --release --test power -- --ignored --nocapture`.

- `playsLike`: el bracket de esa nota (las fronteras son 3, 5, 7 y 9). «Bracket 4 por las reglas, juega como un 3» es la diferencia entre los dos.
- El margen crece con lo distintas que son las partidas, con las cartas que no conoce y con los combos sin comprobar.
- `confidence`: `low` sin los combos o con más de un 5 % de cartas sin datos; `borderline` si contar los combos dudosos subiría el bracket; `firm` si no.

## Por dónde empezar para ampliarlo

- **Una actualización oficial de los brackets**: los límites (`limits` en `bracket.rs`), la regla de los combos, `BY_TURN` en `power.rs`, los nombres y textos (`BRACKETS`), y las listas y `FAST_MANA` ([Estadísticas](Estadísticas)).
- **Algo que las partidas no siguen**: un campo en `Card` (`goldfish.rs`), leído en `Card::read` y usado en `cast` o `start_turn`, con su test; luego, mirar las notas.

## Tests

- Core: `combos.rs` (con nueve combos reales), `bracket.rs`, `goldfish.rs`, `power.rs` y `tests/power.rs`.
- App: `combos/` (`client` contra servidores locales, también que las dos fuentes dicen lo mismo de un mazo y que solo salen identificadores; `queue`; `mod`), `store/combos.rs`, y `the_combos_count_the_same_everywhere` en `commands/stats.rs`.
- Frontend: `src/features/stats/bracket/__tests__/texts.test.ts`.

## Véase también

- [Estadísticas](Estadísticas)
- [Integración con Scryfall](Integración-con-Scryfall)
- [Biblioteca de mazos](Biblioteca-de-mazos)
- [Formato del paquete de mazo](Formato-del-paquete-de-mazo)
- [Amigos y mensajes](Amigos-y-mensajes)
