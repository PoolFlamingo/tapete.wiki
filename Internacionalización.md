# Internacionalización

[English](Internationalization) · **Español**

La interfaz está en 15 idiomas. El código está escrito en inglés: toda cadena visible para el usuario pasa por `t("<cadena fuente en inglés>")`, y cada idioma es un diccionario cuya clave es esa misma cadena en inglés. No hay ninguna librería de i18n en ejecución; todo el mecanismo es la tabla de idiomas `src/lib/languages.ts`, `src/components/language-provider.tsx`, las funciones puras de `src/i18n/translate.ts`, los diccionarios de `src/i18n/<código>/` (los carga `src/i18n/load.ts`) y la comprobación `scripts/check-translations.mjs`, que se impone en CI.

## Tres «idiomas» distintos (no los confundas)

| Nombre | Dónde vive | Qué controla |
|---|---|---|
| **Idioma de la interfaz** | `LanguageProvider`, clave de `localStorage` `proxybuilder.lang` (cualquier código de `LANGS`) | Todo el texto de la UI, el formato de números y fechas y los mensajes de error de Rust tal como los ve el usuario. |
| **Idioma de las cartas** | `useUi().lang` (`src/stores/ui-store.ts`), clave dentro de `proxybuilder.preferencias` | En qué idioma se pide a Scryfall la impresión de una carta. Las opciones salen de `SCRYFALL_LANGUAGES` (`en es fr de it pt ja ko ru zhs zht`, con su nombre propio). Se elige en «Opciones» del panel de la lista («Idioma de las cartas»). |
| **Idioma del diseño** | `PrintSettings.designLang`, `DesignLang` (Rust) | En qué idioma pinta el texto el **diseñador** de cartas; véase [Visión general del diseñador](Visión-general-del-diseñador). |

Esta página trata sobre todo del primero. Los tres comparten los mismos códigos a propósito (siguiente sección).

## La tabla de idiomas: `src/lib/languages.ts`

Una sola tabla sirve para la interfaz y para los idiomas de diseño:

| Export | Propósito |
|---|---|
| `LANGS` | Los 15 códigos, en el orden de la tabla: `es`, `en` (la fuente), `fr`, `de`, `it`, `pt` (Brasil), `ro`, `pl`, `nl`, `ru`, `uk`, `ja`, `ko`, `zhs`, `zht`. De ahí sale `type Lang` (que `language-provider.tsx` vuelve a exportar). |
| `LANGUAGES` | Un `Language` por código: `code`, `native` (el nombre en su propio idioma, nunca traducido, para que se reconozca en un selector), `country` (país ISO de su bandera), `locale` (BCP-47) e `printed` (si Scryfall tiene cartas impresas en él; falso en `ro`, `pl`, `nl`, `uk`). |
| `isLang(x)` | Guarda de tipo: si `x` es uno de los códigos. |
| `languageInfo(code)` | El `Language` de un código; uno desconocido devuelve el inglés. |
| `localeOf(lang)` | El locale BCP-47 (`es-ES`, `en-GB`, `pt-BR`, `zh-Hans-CN`, `zh-Hant-TW`…). |
| `SCRYFALL_LANGUAGES` | Los 11 idiomas con impresiones en Scryfall, en el orden de sus listas (el inglés primero), con el portugués llamado solo «Português», como en las cartas. Sustituye a tres listas que antes estaban escritas a mano (panel de la lista, filtros de variantes, biblioteca). |

Por qué los códigos de Scryfall (`pt`, `zhs`, `zht`) y no BCP-47: así el idioma de la interfaz, el idioma de diseño de una carta (`DesignLang` en Rust usa los mismos códigos en el mismo orden) y el idioma de un deck son la misma clave en todas partes, sin tabla de equivalencias. El BCP-47 vive solo en `locale`, para `Intl` y `<html lang>`.

## Política del idioma por defecto

Decisión: el idioma de fábrica de la interfaz es el **inglés**; cualquier otro se elige en Ajustes y se recuerda. Implementación: `readLanguage()` (exportada desde `language-provider.tsx`) devuelve el código guardado cuando `isLang` lo acepta, y `"en"` en cualquier otro caso (ausente, desconocido, almacenamiento bloqueado). `index.html` incluye `<html lang="en">`. El README principal y las notas de las releases de GitHub también están en inglés (`README.es.md` es la copia en español). Deducido: el inglés es el de fábrica porque el proyecto apunta a un público amplio; el inglés es además el idioma en que se escriben las cadenas, así que no necesita ningún paso de traducción.

## Cómo funciona `t()`

`src/components/language-provider.tsx` exporta:

| Export | Propósito |
|---|---|
| `LanguageProvider` | Proveedor de contexto; estado `lang`. |
| `useLang()` | Devuelve `{ lang, setLang, t, message }`. Lanza un error si se usa fuera del proveedor. |
| `readLanguage()` | El idioma guardado, o `"en"`. También la usa `src/main.tsx`. |
| `markForTranslation(source)` | Función identidad que marca una cadena como «traducir más tarde, en otro sitio». Para texto guardado en tablas de datos (p. ej. `MARKS` en `src/lib/cards.ts`, `PHASES` en `src/features/decklist/actions.ts`, `TEXTS` en `src/lib/errors.ts`) que luego se pinta mediante `t(variable)`. El script de comprobación ve los literales de `markForTranslation("...")`. |
| `standaloneTranslation(source, vars?)` | `t()` sin el proveedor (lee `proxybuilder.lang` directamente; usa el diccionario de ese idioma si ya está cargado y, si no, el inglés). Lo usa solo `ErrorBoundary`, que debe envolver al proveedor para que un fallo dentro del proveedor siga mostrando una pantalla de recuperación traducida. |
| `type Lang` | Reexportación del tipo de `src/lib/languages.ts`. |

`t(source, vars)` es `translate(source, lang, vars, dict, EN)` de `src/i18n/translate.ts`, un módulo puro (sin React) para poder probarlo solo:

- **Cadena de respaldo: idioma → diccionario inglés → la propia clave.** Una clave que le falta, por ejemplo, al diccionario polaco muestra la entrada inglesa, que es la cadena fuente (el diccionario inglés solo añade formas de plural); si ni eso la tiene, se muestra la propia clave. Nunca una cadena vacía ni una clave técnica. Esa red de seguridad también oculta las traducciones que faltan mientras se desarrolla, y por eso existe el script de comprobación.
- **Sufijo de contexto.** Una clave puede acabar en `##contexto` (`Storage##counter`) para distinguir dos usos del mismo texto inglés; `sourceText` lo quita, así que nunca se muestra.
- **Plurales.** Un valor del diccionario es una cadena o un objeto `Plural` (`src/i18n/types.ts`: `zero?`, `one?`, `two?`, `few?`, `many?`, `other`; `Translation = string | Plural`, `Dictionary = Record<string, Translation>`). La forma se elige por `vars.n` con `Intl.PluralRules(locale)` (en caché por locale); si falta la forma, o si `n` no es un número finito, se usa `other`. Cuando el valor vino del respaldo inglés, elige la forma la regla de plural del inglés. **El inglés también tiene plurales**: una cadena fuente no puede decir por sí sola «1 card» frente a «2 cards», así que cada cadena que cuenta (`{n}`) tiene sus formas en `en/`, donde `other` es la propia cadena fuente.
- **Interpolación.** Los marcadores `\{(\w+)\}` se sustituyen desde `vars`; un marcador sin valor (o con `null`/`undefined`) se deja como `{name}` en lugar de imprimirse como `undefined`. Los valores numéricos se escriben con el `Intl.NumberFormat` del idioma de la **interfaz** (siempre, aunque el texto haya caído al inglés). De ahí la regla: los recuentos que se pasan a `t()` son números, nunca formateados antes con `toLocaleString`/`toFixed`.
- El formato de números, fechas, moneda y tiempo relativo fuera de `t()` usa `localeOf(lang)`: `currencyFormat` en `src/features/stats/texts.ts`, las fechas de `src/features/stats/types.tsx`, las fechas, tiempos relativos y precios de `src/features/library/parts.tsx` y la fecha de los símbolos en `src/features/design/resources-dialog.tsx`.
- La función `t` solo se recrea cuando cambia `lang` (`useMemo([lang])`), por lo que es segura en listas de dependencias; los componentes se vuelven a pintar al cambiar el idioma porque cambia el valor del contexto.

### Cambiar de idioma

`setLang(l)` guarda el código en `localStorage` (si el almacenamiento falla, se ignora: el idioma vive solo en esta sesión), **carga primero el diccionario** (`loadDictionary`) y solo después cambia el estado. Mientras carga se queda en pantalla el idioma anterior, sin parpadeo de textos a medio traducir. Una ref (`requested`) recuerda el último idioma pedido: si se piden dos seguidos, gana el último aunque el diccionario del primero llegue después.

`<html lang>` recibe el locale completo (`localeOf(lang)`, p. ej. `ja-JP`, `zh-Hant-TW`) y no solo el código: WebKit lo usa para elegir las formas japonesas o chinas de los ideogramas que comparten ambas escrituras.

## Diccionarios y carga perezosa

Cada idioma tiene `src/i18n/<código>/` con un **JSON** por área (las mismas 20 áreas que el inglés). Cada fichero es un objeto plano `{ "cadena fuente en inglés": "traducción", ... }`, formateado por Biome con tabuladores. El inglés es la fuente, así que `en/` da a cada cadena su propio texto, salvo las que cuentan, cuyo valor es un objeto de plural cuyo `other` es la cadena fuente; `pnpm i18n` comprueba las dos cosas. El español es un idioma como los demás: `es/` tiene sus traducciones (la 4.1 lo tenía al revés, con el español de fuente y un fichero aparte para los plurales del español). Los diccionarios son datos, no código: no hay TypeScript en el que equivocarse y el script de comprobación los lee sin transpilar. No hay `index.ts`: `load.ts` funde todos los ficheros de área de un idioma, así que un área nueva solo necesita su fichero. Las claves van siempre entre comillas, como exige JSON. Dos cosas que antes rechazaba la compilación de TypeScript ahora las cubre `pnpm i18n`: una clave repetida dentro de un fichero (`JSON.parse` se quedaría en silencio con la última) y una clave presente en dos áreas. Los nombres de los ficheros de área siguen siendo los españoles.

| Fichero | Área |
|---|---|
| `common.json` | Cadenas compartidas; empieza con los mensajes de `ErrorCode` de `src/lib/errors.ts`. |
| `settings.json` | Diálogo de Ajustes (apariencia, actualizaciones, temas de tweakcn). |
| `shell.json` | Barra superior, títulos de paneles, indicador de guardado, botón y toasts de actualización. |
| `decklist.json` | Panel de la lista, fases de resolución, marcas de carta. |
| `preview.json` | Páginas de la vista previa, barra de herramientas, menú de carta, diálogo «mover a». |
| `export.json` | Panel de exportación, presets, alineación. |
| `library.json` | Biblioteca de mazos. |
| `cards.json` | Diálogos de añadir carta, variantes y editor de carta. |
| `variants.json` | Una cadena de la búsqueda de «Añadir carta». |
| `search.json` | La pantalla Buscar y sus filtros ([Búsqueda de cartas](Búsqueda-de-cartas)). |
| `recognize.json` | Identificar por foto ([Identificar por foto](Identificar-por-foto)). |
| `extras.json` | Puntos de entrada de las estadísticas y explorador de sets. |
| `link.json` | Vincular cartas propias con Scryfall; zoom con la rueda; escala de la UI. |
| `stats.json` | Diálogo de estadísticas. |
| `design.json` | La vista del diseñador (el fichero más grande). |
| `tutorial.json` | Los tutoriales de las pantallas: el botón de ayuda, el contador de pasos y el título y el texto de cada paso ([Tutoriales](Tutoriales)). |
| `table.json` | La mesa de juego: la entrada, el tablero, los menús, los diálogos, los atajos, las frases del registro de la partida y Ajustes > «Mesa de juego» ([Mesa de juego](Mesa-de-juego)). |
| `rooms.json` | Unas pocas cadenas del juego en red que quedan del servidor de salas retirado y se siguen usando: «Con amigos…», «Expulsar», la ficha de enlace («{ms} ms · directo», «{ms} ms · por relé»), «Empezar» y dos frases de error del servidor ([Juego en línea](Juego-en-línea)). |
| `friends.json` | Amigos y mensajes: el consentimiento, la lista, las solicitudes, la conversación, el número de seguridad, las denuncias, salir, las plantillas de los avisos ([Amigos y mensajes](Amigos-y-mensajes)). |
| `transfer.json` | Pasar decks entre equipos: enviar y recibir, el código y el QR, los equipos cerca, la oferta y qué hacer con cada deck, las imágenes que faltan después ([Pasar decks](Pasar-decks)). |

Un `src/i18n/<código>/identical.json` opcional lista las claves en inglés cuya traducción es, con razón, idéntica a la inglesa en ese idioma (p. ej. «Deck» en alemán); véase el script de comprobación.

`src/i18n/load.ts`:

- **El inglés va en el paquete principal** (`EN`): es el respaldo de todos los idiomas, así que tiene que estar siempre.
- Los demás son **perezosos**: `import.meta.glob(["./*/*.json", "!./en/*.json", "!./*/identical.json"], { import: "default" })` crea un módulo perezoso por fichero de área. `loadDictionary` carga juntos los ficheros del idioma elegido y los funde, así que el arranque no lleva los otros 14 diccionarios.
- `loadDictionary(lang)` carga un idioma una sola vez y lo guarda (el inglés ya está); un idioma sin diccionario, o cuyo trozo no se puede cargar, se resuelve a `undefined` y sus textos caen al inglés.
- `loadedDictionary(lang)` devuelve el diccionario guardado, si lo hay.

`src/main.tsx` espera a `loadDictionary(readLanguage())` antes de montar (`.finally(() => mount(root))`, así que monta aunque falle la carga), para que la app nunca salga un instante en otro idioma; la ventana se enseña en paralelo (`showWindow()`).

### Glosario y tratamiento

`src/i18n/GLOSSARY.md` fija la terminología de cada idioma para que los términos que se repiten salgan como en las cartas oficiales y siempre igual:

- En los idiomas con cartas impresas (`fr`, `de`, `it`, `pt`, `ru`, `ja`, `ko`, `zhs`, `zht`) los términos de juego salen de cartas reales en Scryfall, con la carta de referencia anotada.
- `ro`, `pl`, `nl` y `uk` no tienen cartas impresas: los términos siguen el uso de su comunidad y van marcados como sin fuente oficial.
- Lista lo que nunca se traduce (nombres de productos, entre ellos el de la propia app, «Tapete», formatos de fichero, `.pbdeck`, atajos de teclado, marcadores `{x}`) y el tratamiento de cada idioma (p. ej. `vous` en francés, `du` en alemán, formas impersonales en polaco, です／ます en japonés).
- Una última tabla, «Game table terms», fija las acciones de juego de `table.json` en cada idioma: los términos de las reglas oficiales donde hay cartas impresas y lo habitual en la comunidad (a menudo el inglés) en `ro`, `pl`, `nl` y `uk`; con `*`, los no confirmados en una carta oficial. Ahí «playmat» es el nombre común y se traduce (en español, «tapete»); el nombre de la app, «Tapete», no.

## Añadir o cambiar una cadena

1. En el componente, escribe el texto visible a través del hook: `const { t } = useLang();` y luego `t("English text")`. Para texto fuera de React, en una tabla a nivel de módulo, envuélvelo en `markForTranslation("...")` y llama a `t(value)` donde se pinte.
2. Añade el par al diccionario del área correspondiente en **todos** los idiomas (`src/i18n/<código>/<área>.json`), siguiendo `src/i18n/GLOSSARY.md`; en `en/` el valor es la propia clave (`"English text": "English text"`). Reutiliza una clave existente cuando el texto en inglés sea idéntico **y** signifique lo mismo.
3. Para un recuento, usa `{n}` y pasa un número; en los idiomas con varias categorías de plural, escribe un objeto `Plural` con exactamente las categorías de ese idioma (ruso `one/few/many/other`, japonés solo `other`…). El inglés cuenta igual: sus formas (`one`, `other`) van en `en/`.
4. En vez de editar 15 ficheros a mano, pasa las cadenas nuevas por `python3 scripts/i18n-add.py <área>` (JSON por stdin: la cadena en inglés como clave y, por cada uno de los otros 14 idiomas, su traducción o su objeto de plural; para un plural, `"en"` da las formas inglesas). Añade a cada `src/i18n/<código>/<área>.json`, escribe el valor en inglés igual a su clave salvo que se diera `"en"`, no toca las claves que ya existen, rechaza una entrada a la que le falta un idioma y mantiene un cerrojo (`src/i18n/.lock`) para que varias personas o sesiones que añaden cadenas a la misma área a la vez no se pisen. El resultado va formateado con tabuladores como el resto.
5. Ejecuta `pnpm i18n` (también forma parte de `pnpm check`, del hook de pre-commit para los `.ts/.tsx` preparados y de CI).
6. Usa marcadores `{name}` para las partes dinámicas (`t("Downloading {version}…", { version })`); nunca concatenes fragmentos traducidos.

Regla de desambiguación: si la misma palabra en inglés necesita dos traducciones distintas en sitios diferentes, añade a la clave un sufijo de contexto (`Clear##empty`, `Kick##player`). Nunca se muestra. Nunca introduzcas un segundo diccionario.

Si cambias una cadena fuente en inglés existente, cambia también su clave en todos los diccionarios; si no, las entradas viejas quedan sin uso (un aviso) y la cadena nueva se reporta como que falta (un error).

## `scripts/check-translations.mjs` (`pnpm i18n`)

Qué hace:

1. **Cadenas pedidas** (`readRequested`). Recorre `src/` (saltándose `node_modules`, los directorios que empiezan por punto, `bindings`, `src/i18n/` y `*.test.ts(x)`) y recoge cada literal entre comillas dobles en `t("...")` y `markForTranslation("...")` (primer argumento; con los escapes `\"` y `\n` resueltos), con el fichero donde se vio cada una por primera vez.
2. **Idiomas.** Carga `src/lib/languages.ts` (`readLanguageTable`), que es código y por eso se sigue **transpilando con `typescript`** e importando. Luego lee cada directorio de diccionario (`readDictionaries`; se saltan los que empiezan por `_`): cada `<área>.json` se parsea con `JSON.parse`, y su texto en bruto se revisa por si una clave se repite en el mismo fichero, cosa que `JSON.parse` esconde sin avisar.
3. **Errores** (estado de salida 1):
   - un idioma de la tabla sin directorio `src/i18n/<código>/`, o un directorio que no es de ningún idioma de la tabla;
   - una cadena pedida que no está en el diccionario fundido;
   - una clave que está en dos áreas o repetida dentro de un mismo fichero;
   - un fichero de área del inglés que le falta al idioma;
   - marcadores `{x}` distintos de los de la clave fuente (también en cada forma de un plural);
   - un objeto de plural en una clave sin `{n}`, una categoría que el idioma no tiene o una categoría que falta (las del idioma son `Intl.PluralRules(locale).resolvedOptions().pluralCategories`);
   - un valor que no es ni una cadena ni un objeto de plural con `other`;
   - en el inglés, la fuente: un valor (o el `other` de un plural) que no es la clave sin su `##contexto`.
4. **Avisos** (no fallan): claves que ya no se piden, y valores idénticos al inglés (solo si tienen letras y no son una excepción permitida: la lista global `ALLOWED_IDENTICAL` del script o el `identical.json` del idioma).
5. Imprime una línea por idioma (`✓ <código>: N strings` más el número de avisos, o `✖ <código>: …` seguido de cada error). `--detail` lista además cada aviso.

`readRequested`, `readLanguageTable`, `readDictionaries` y `checkLanguage` se exportan para los tests de `scripts/__tests__/check-translations.test.mjs`.

Límites que conviene tener presentes:

- Solo se ven los literales **entre comillas dobles** directamente dentro de `t(` / `markForTranslation(`. `t(variable)`, las cadenas con comillas simples, las plantillas literales o las concatenaciones son invisibles para la comprobación, así que lleva ese texto por `markForTranslation("...")` en su definición.
- El texto escrito en JSX sin `t()` no se detecta en absoluto.
- Los ficheros `.test.ts(x)` están excluidos.
- Una traducción equivocada pero bien formada no se puede detectar; el aviso de idénticas al inglés solo pilla las copias sin traducir.

## Errores: `useLang().message(e)`

Rust nunca escribe prosa para el usuario. Los comandos devuelven `Result<T, AppError>`, donde `AppError = { code: ErrorCode, params: { [key]: string } }` (`src/bindings/AppError.ts`, `ErrorCode.ts`; véase [IPC y manejo de errores](IPC-y-manejo-de-errores)). En la pantalla:

```ts
// src/lib/errors.ts
export function errorMessage(e: unknown, t): string {
	if (isAppError(e)) {
		const key = e.params.reason ?? e.params.code;
		const own = key ? REASONS[e.code]?.[key] : undefined;
		return t(own ?? TEXTS[e.code], e.params);
	}
	if (e instanceof Error) return e.message;
	return String(e);
}
```

`TEXTS` tiene una frase en inglés por cada `ErrorCode` (`Network`, `RateLimited`, `NotFound`, `Io`, `Db`, `InvalidInput`, `Cancelled`, `Pdf`, `Image`, `Unsupported`, `Busy`, `Internal`, `Rejected`, `Server`), cada una envuelta en `markForTranslation`. `REASONS` añade frases propias para los motivos conocidos de un código (`params.reason`, o `params.code` en el servidor de amigos): los rechazos de la mesa de juego (`Rejected`: `NotFound`, `NotPermitted`, `EmptyZone`, `OutOfTurn`, `Limit`, `NotAllowed` del motor, además de motivos de red y de repetición como `code`, `version`, `full`, `spectator`, `game_is_open`), la actualización rechazada con una partida abierta (`Busy` con `reason: game_open`), entrada inválida (`InvalidInput`: `missing_list`, `list`, `unnamed_list`, `code`, `deck`, `identity`), fallos de red (`Network`: `connection`, `timeout`, `response`, `refused`, `status`, `no_reply`, `disconnected`), `NotFound` con `no_room` y `no_rejoin`, `Unsupported` con `version`, `camera`, `camera_permission` e `install_permission` (Android: el permiso de instalar apps desconocidas para la actualización), `InvalidInput` también con `deck_code` (el código de «Recibir un deck» donde va el de una partida) y los códigos del servidor de amigos (`Server`); un motivo desconocido usa la frase general del código. `isAppError` acepta cualquier objeto cuyo `code` sea una clave de `TEXTS`, así que añadir un `ErrorCode` en Rust obliga a una entrada equivalente (el tipo `Record<ErrorCode, string>` hace fallar `tsc` si no). Los componentes llaman a `toast.error(message(e))`.

Los casos especiales los gestiona el componente que conoce el contexto, usando `params`: por ejemplo `TweakcnThemes` (`src/features/settings/tweakcn-themes.tsx`) comprueba `e.params.reason === "theme_link"` para mostrar «Eso no es un enlace ni un id de un tema de tweakcn.» en lugar del mensaje genérico de entrada inválida. `SaveIndicator` muestra `message(error)` en un tooltip cuando falla el autoguardado.

El registro de la mesa de juego sigue la misma regla: cada evento del motor llega a la pantalla como dato y `src/features/table/event-texts.ts` escribe su frase con `t()` (`PHRASES`, una por `Action`, y los cambios especiales), según quien mira, así las cartas ocultas nunca se nombran ([Mesa de juego](Mesa-de-juego)).

Los datos que vienen de Rust y se muestran (nombres de Scryfall, texto de reglas, notas de la release) se muestran tal cual: las notas de la release en el panel de actualización son Markdown en inglés de la release de GitHub. Los avisos del diseñador (`DesignWarning`) llevan un `kind` y parámetros (algunos, un `DesignLang`); la pantalla los redacta y nombra cada idioma por su nombre propio.

## Selector de idioma y banderas

`LanguagePicker` (`src/components/language-picker.tsx`) es un `Select` con los idiomas, su bandera y su nombre propio (cada opción lleva `lang={locale}`, para que su nombre salga con las letras adecuadas). Se usa para el idioma de la interfaz en `SettingsDialog` (`src/features/settings/settings-dialog.tsx`, llama a `setLang`) y para el idioma de diseño en el panel de exportación y en la vista previa de Diseñar (véase [Interfaz del diseñador](Interfaz-del-diseñador)). El cambio llega a todos los componentes montados en cuanto carga el diccionario; no hay recarga.

Las banderas las pinta `<Flag country>` de `src/components/emoji.tsx` con imágenes de Noto Color Emoji incluidas en `src/assets/emoji/`, no la letra de emoji del sistema: Segoe UI Emoji de Windows no tiene banderas y WebKit en macOS no pinta letras COLRv1. Véase [Arquitectura del frontend](Arquitectura-del-frontend).

## Tests y protecciones

- `pnpm i18n` / `scripts/check-translations.mjs` protege la completitud, los marcadores y las formas de plural. Su lógica se prueba en `scripts/__tests__/check-translations.test.mjs`: un diccionario completo pasa; una cadena que falta, un marcador cambiado y una forma de plural que falta fallan; un plural sin `{n}` o con una categoría que el idioma no tiene falla; las entradas sin uso o idénticas al inglés solo avisan; falla un fichero de área que falta, y también una cadena duplicada dentro de un fichero; en el inglés (`checkLanguage (English, the source)`), cada valor tiene que ser la cadena fuente o un plural cuyo `other` lo sea, y fallan un valor distinto, una cadena que falta o un área que falta, sin pedir a los demás idiomas que repitan la fuente.
- `src/i18n/__tests__/translate.test.ts`: respaldo idioma → inglés → clave, el plural ruso elegido por `n`, un `n` que no es número usa `other`, números con el formato de cada idioma y `loadDictionary` (el inglés ya está, el español se carga al pedirlo y un idioma sin diccionario no rompe).
- `src/lib/__tests__/languages.test.ts`: la tabla (15 códigos sin repetir en el orden de `LANGS`, locales BCP-47 canónicos, `SCRYFALL_LANGUAGES` son los 11 con cartas impresas, `isLang` y el respaldo inglés de `languageInfo`).
- `src/lib/__tests__/errors.test.ts` cubre `isAppError` y `errorMessage`.
- No cubierto: la calidad de las traducciones (se revisa contra `GLOSSARY.md`).

## Por dónde empezar para ampliarlo

- **Añadir un idioma de interfaz:** añádelo a `LANGS` y a `LANGUAGES` en `src/lib/languages.ts`; crea `src/i18n/<código>/` con un JSON por área (los 20 del inglés, traducidos); añade sus términos y su tratamiento a `src/i18n/GLOSSARY.md`; ejecuta `node scripts/emoji-noto.mjs` para copiar su bandera; ejecuta `pnpm i18n`. Si además tiene que ser idioma de diseño, `DesignLang` en Rust necesita el mismo código en la misma posición (véase [Motor del diseñador](Motor-del-diseñador)). Deducido: en la pantalla no hace falta cambiar nada más, porque todo lo que usa idiomas recorre la tabla.
- Traducir una feature nueva: véase «Añadir o cambiar una cadena» más arriba. Un área nueva (una feature con pantalla propia, como `transfer`) es un `<área>.json` más por idioma; `load.ts` fusiona lo que encuentre y `pnpm i18n` espera el mismo conjunto de ficheros de área en cada idioma.

## Véase también

- [Arquitectura del frontend](Arquitectura-del-frontend), [Ajustes y shell](Ajustes-y-shell)
- [IPC y manejo de errores](IPC-y-manejo-de-errores), [Convenciones](Convenciones)
- [Stores de estado](Stores-de-estado) (preferencia del idioma de las cartas)
- [Visión general del diseñador](Visión-general-del-diseñador) (idiomas de diseño), [Tests y CI](Tests-y-CI), [Tutoriales](Tutoriales), [Mesa de juego](Mesa-de-juego), [Juego en línea](Juego-en-línea), [Móvil](Móvil), [Pasar decks](Pasar-decks)
