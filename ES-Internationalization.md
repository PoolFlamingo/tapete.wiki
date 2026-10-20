# Internacionalización

[English](Internationalization) · **Español**

La interfaz es bilingüe (inglés y español). El código está escrito en español: toda cadena visible para el usuario pasa por `t("<cadena fuente en español>")`, y la traducción al inglés vive en un diccionario cuya clave es esa misma cadena en español. No hay ninguna librería en ejecución; todo el mecanismo es `src/components/language-provider.tsx`, los diccionarios de `src/i18n/en/` y la comprobación `scripts/idiomas.mjs`, que se impone en CI.

## Tres «idiomas» distintos (no los confundas)

| Nombre | Dónde vive | Qué controla |
|---|---|---|
| **Idioma de la interfaz** | `LanguageProvider`, clave de `localStorage` `proxybuilder.lang` (`"es"` o `"en"`) | Todo el texto de la UI y los mensajes de error de Rust tal como los ve el usuario. |
| **Idioma de las cartas** | `useUi().lang` (`src/stores/ui-store.ts`), clave dentro de `proxybuilder.preferencias` | En qué idioma se pide a Scryfall la impresión de una carta (`en es fr de it pt ja ko ru zhs zht`). Se elige en «Opciones» del panel de la lista («Idioma de las cartas»). |
| **Idioma del diseño** | `PrintSettings.designLang`, `DesignLang` (Rust) | En qué idioma pinta el texto el **diseñador** de cartas; véase [Visión general del diseñador](ES-Designer-Overview). |

Esta página trata solo del primero.

## Política del idioma por defecto

Decisión: el idioma de fábrica de la interfaz es el **inglés**; el español se elige en Ajustes y se recuerda. Implementación: `leerIdioma()` en `language-provider.tsx` devuelve `"es"` solo cuando `localStorage["proxybuilder.lang"] === "es"`; cualquier otra cosa (ausente, corrupta, almacenamiento bloqueado) devuelve `"en"`. `index.html` también incluye `<html lang="en">`, y el proveedor mantiene sincronizado `document.documentElement.lang`. El README principal y las notas de las releases de GitHub también están en inglés (`README.es.md` es la copia en español); Deducido: el inglés es el idioma por defecto porque el proyecto apunta a un público más amplio que el de su código fuente en español, mientras que el español sigue siendo de primera clase porque es el idioma en el que se escriben las cadenas.

## Cómo funciona `t()`

`src/components/language-provider.tsx` exporta:

| Export | Propósito |
|---|---|
| `LanguageProvider` | Proveedor de contexto; estado `lang`, persistido en `setLang`. |
| `useLang()` | Devuelve `{ lang, setLang, t, mensaje }`. Lanza un error si se usa fuera del proveedor. |
| `t(es, vars?)` | `lang === "en" ? (EN[es] ?? es) : es`, y después interpolación de `{name}`. |
| `mensaje(e)` | Cualquier error (normalmente un `AppError`) como una frase en el idioma actual. |
| `paraTraducir(es)` | Función identidad que marca una cadena como «traducir más tarde, en otro sitio». Para texto guardado en tablas de datos (p. ej. `MARCAS` en `src/lib/cartas.ts`, `FASES` en `src/features/decklist/acciones.ts`, `TEXTOS` en `src/lib/errores.ts`) que luego se renderiza mediante `t(variable)`. El script de comprobación ve los literales de `paraTraducir("...")`. |
| `traduccionSuelta(es)` | `t()` sin el proveedor (lee `proxybuilder.lang` directamente). Lo usa solo `LimiteError`, que debe envolver al proveedor para que un fallo dentro del proveedor siga mostrando una pantalla de recuperación traducida. |
| `type Lang = "es" \| "en"` | |

Comportamientos clave:

- **Una entrada que falta recurre a la cadena fuente en español**, nunca a una cadena vacía ni a una clave técnica. Esa red de seguridad también oculta las traducciones que faltan mientras se desarrolla en español, que es justo por lo que existe el script de comprobación.
- La expresión regular de interpolación es `\{(\w+)\}`; un marcador sin valor correspondiente (o con valor `null`/`undefined`) se deja como `{name}` en lugar de imprimirse como `undefined`. Los valores son `string | number`.
- No hay mecanismo de plurales. Cadenas como `"{n} cartas"` se corresponden con `"{n} cards"` con independencia de `n`; si un recuento de uno debe leerse bien, escribe cadenas fuente separadas. (Deducido: no existe código de pluralización; no encontré ningún uso de `Intl.PluralRules`.)
- El formato de números y fechas es independiente de `t()`: los puntos de llamada eligen una configuración regional a partir de `lang` (`lang === "en" ? "en-GB" : "es-ES"`, p. ej. `src/features/stats/textos.ts`, `src/features/library/piezas.tsx`).
- La función `t` solo se recrea cuando cambia `lang` (`useMemo([lang])`), por lo que es segura en listas de dependencias; los componentes se vuelven a renderizar al cambiar el idioma porque cambia el valor del contexto.

## Diccionarios

`src/i18n/en/index.ts` fusiona todas las áreas en `EN: Record<string, string>` con spread de objetos (las áreas posteriores ganan en silencio ante claves duplicadas, de ahí la comprobación de colisiones de más abajo).

| Fichero | Área (según su cabecera) |
|---|---|
| `comun.ts` | Cadenas compartidas; empieza con los mensajes de `ErrorCode` de `src/lib/errores.ts`. |
| `ajustes.ts` | Diálogo de Ajustes (apariencia, actualizaciones, temas de tweakcn). |
| `shell.ts` | Barra superior, títulos de paneles, indicador de guardado, botón y toasts de actualización. |
| `lista.ts` | Panel de la lista, fases de resolución, marcas de carta. |
| `vista.ts` | Páginas de la vista previa, barra de herramientas, menú de carta, diálogo «mover a». |
| `exportar.ts` | Panel de exportación, presets, alineación. |
| `biblioteca.ts` | Biblioteca de mazos. |
| `cartas.ts` | Diálogos de añadir carta, variantes y editor de carta. |
| `extras.ts` | Puntos de entrada de las estadísticas y explorador de sets. |
| `vincular.ts` | Vincular cartas propias con Scryfall; zoom con la rueda; escala de la UI. |
| `estadisticas.ts` | Diálogo de estadísticas. |
| `disenar.ts` | La vista del diseñador (el fichero más grande). |

Cada fichero es `export const NAME: Record<string, string> = { "Cadena fuente en español": "English", ... }` con indentación de tabuladores (Biome). Una clave puede ser un identificador sin comillas si es una sola palabra (`Ajustes: "Settings"`); si no, es una cadena entrecomillada.

## Añadir o cambiar una cadena

1. En el componente, escribe el texto visible a través del hook: `const { t } = useLang();` y luego `t("Texto en español")`. Para texto fuera de React, en una tabla a nivel de módulo, envuélvelo en `paraTraducir("...")` y llama a `t(value)` donde se renderice.
2. Añade el par al diccionario del área correspondiente en `src/i18n/en/<área>.ts`. Reutiliza una clave existente cuando el texto en español sea idéntico **y** signifique lo mismo.
3. Ejecuta `pnpm idiomas` (también forma parte de `pnpm check`, del hook de pre-commit para los `.ts/.tsx` preparados y de CI).
4. Usa marcadores `{name}` para las partes dinámicas (`t("Descargando la {version}…", { version })`); nunca concatenes fragmentos traducidos.

Regla de desambiguación: si la misma palabra en español necesita dos traducciones distintas al inglés en sitios diferentes, haz **más larga** la cadena fuente del caso menos genérico (p. ej. añadiendo palabras de contexto). Nunca introduzcas un segundo diccionario ni un argumento de contexto.

Si cambias una cadena fuente en español existente, cambia también su clave en el diccionario; si no, la entrada en inglés queda huérfana y la cadena nueva se reporta como sin traducir. El script no reporta entradas huérfanas del diccionario (claves sin uso), solo las que faltan.

## `scripts/idiomas.mjs` (`pnpm idiomas`)

Qué hace:

1. Lee cada `src/i18n/en/*.ts` excepto `index.ts` y extrae las claves con una expresión regular (líneas que empiezan con una cadena entrecomillada o un identificador sin comillas seguido de `:`). Una clave que aparece en dos ficheros es una **colisión** (error): de lo contrario `index.ts` dejaría ganar a la última en silencio.
2. Recorre `src/` (saltándose `node_modules`, los directorios que empiezan por punto, `bindings`, el directorio de diccionarios y `*.test.ts(x)`) y recoge cada literal entre comillas dobles en `t("...")` y `paraTraducir("...")` (primer argumento, con soporte para los escapes `\"` y `\n`).
3. Sale con estado 1, listando «N string(s) not translated to English» con el fichero donde se vio cada una por primera vez; imprime `idiomas: N cadenas, todas traducidas.` si todo va bien.

Límites que conviene tener presentes (todos se derivan de las expresiones regulares):

- Solo se ven los literales **entre comillas dobles** directamente dentro de `t(` / `paraTraducir(`. `t(variable)`, las cadenas con comillas simples, las plantillas literales o las concatenaciones son invisibles para la comprobación, así que lleva ese texto por `paraTraducir("...")` en su definición.
- El texto en español escrito en JSX sin `t()` no se detecta en absoluto.
- Los ficheros `.test.ts(x)` están excluidos.

## Errores: `useLang().mensaje(e)`

Rust nunca escribe prosa para el usuario. Los comandos devuelven `Result<T, AppError>`, donde `AppError = { code: ErrorCode, params: { [key]: string } }` (`src/bindings/AppError.ts`, `ErrorCode.ts`; véase [IPC y manejo de errores](ES-IPC-and-Error-Handling)). En la pantalla:

```ts
// src/lib/errores.ts
export function mensajeDeError(e: unknown, t): string {
	if (esAppError(e)) return t(TEXTOS[e.code], e.params);
	if (e instanceof Error) return e.message;
	return String(e);
}
```

`TEXTOS` tiene una frase en español por cada `ErrorCode` (`Network`, `RateLimited`, `NotFound`, `Io`, `Db`, `InvalidInput`, `Cancelled`, `Pdf`, `Image`, `Unsupported`, `Busy`, `Internal`), cada una envuelta en `paraTraducir`. `esAppError` acepta cualquier objeto cuyo `code` sea una clave de `TEXTOS`, así que añadir un `ErrorCode` en Rust obliga a una entrada equivalente (el tipo `Record<ErrorCode, string>` hace fallar `tsc` si no). Los componentes llaman a `toast.error(mensaje(e))`.

Los casos especiales los gestiona el componente que conoce el contexto, usando `params`: por ejemplo `TemasTweakcn` (`src/features/settings/temas-tweakcn.tsx`) comprueba `e.params.motivo === "tema_enlace"` para mostrar «Eso no es un enlace ni un id de un tema de tweakcn.» en lugar del mensaje genérico de entrada inválida. `SaveIndicator` muestra `mensaje(error)` en un tooltip cuando falla el autoguardado.

Los datos que vienen de Rust y se muestran (nombres de Scryfall, texto de reglas, notas de la release) se muestran tal cual: las notas de la release en el panel de actualización son Markdown en inglés de la release de GitHub.

## Interfaz para cambiar de idioma

`SettingsDialog` (`src/features/settings/settings-dialog.tsx`) renderiza un `ToggleGroup` con «Español» y «English» (sus propios nombres, sin traducir) y llama a `setLang`. El cambio es inmediato para todos los componentes montados; no hay recarga.

## Tests y protecciones

- `pnpm idiomas` / `scripts/idiomas.mjs` es la única protección de la completitud (no hay tests unitarios del script).
- `src/lib/__tests__/errores.test.ts` cubre `esAppError` y `mensajeDeError`.
- No cubierto: la pluralización, ni los marcadores que no coincidan entre las entradas en español y en inglés (el script no compara los `{marcadores}` entre idiomas; compruébalo a ojo).

## Por dónde empezar para ampliarlo

- Añadir un tercer idioma de interfaz: amplía `Lang`, añade diccionarios `src/i18n/<código>/` con las mismas claves, haz que `traducir()` elija el diccionario, amplía `leerIdioma()` y el selector de `SettingsDialog`, y generaliza `scripts/idiomas.mjs` (ahora mismo tiene fijado `src/i18n/en`). Deducido: esa es la lista completa; nada más lee `lang`, salvo los selectores de configuración regional mencionados arriba.
- Traducir una feature nueva: véase «Añadir o cambiar una cadena» más arriba.

## Véase también

- [Arquitectura del frontend](ES-Frontend-Architecture), [Ajustes y shell](ES-Settings-and-Shell)
- [IPC y manejo de errores](ES-IPC-and-Error-Handling), [Convenciones](ES-Conventions)
- [Stores de estado](ES-State-Stores) (preferencia del idioma de las cartas)
