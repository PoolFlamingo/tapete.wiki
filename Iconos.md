# Iconos

[English](Icons) · **Español**

Todos los iconos de la app son iconos de [Iconify](https://iconify.design) que pinta un único componente, `<Icon icon="prefijo:nombre">`. Hay dos clases: los que el código escribe tal cual (van dentro de la app desde la compilación, se pintan al momento y sin red) y los que elige la persona con el selector de iconos (por ahora, el icono de una etiqueta de la biblioteca), que Rust baja una vez de la API de Iconify y guarda en disco para que se vean sin red.

La única excepción es `src/components/ui/`: las primitivas de shadcn/judlex son de solo lectura y siguen importando `lucide-react` (las flechas de los selectores y los menús, la cruz de cerrar de los diálogos, la marca de las casillas). Todo lo que está fuera de esa carpeta usa `<Icon>`.

## Ficheros

| Fichero | Responsabilidad |
|---|---|
| `src/components/icon.tsx` | `Icon({ icon, size, ... })`: un `<svg>` con el `viewBox` y el cuerpo del icono. Los incluidos salen de `BUNDLED`; cualquier otro id se pide con `useIcons().request(id)` y su hueco (24 px de fábrica, o la clase `size-*`) se guarda vacío hasta que llega, así nada salta. Un id vacío no pinta nada. |
| `src/lib/icons/bundled.ts` | **Generado** por `scripts/bundle-icons.mjs` (no se edita a mano, fuera de Biome): `BUNDLED: Record<id, { body, vb }>`, los datos de cada id de icono escrito tal cual en `src/`. |
| `scripts/bundle-icons.mjs` | Recorre `src/**/*.{ts,tsx}` (sin `node_modules`, `bindings`, `assets`, `__tests__` ni los ficheros de test), encuentra cada `prefijo:nombre` entre comillas, lo busca en las colecciones de `@iconify/json` (con los alias resueltos por `getIconData`/`iconToSVG` de `@iconify/utils`) y escribe `bundled.ts`. Las cadenas entre comillas que no son iconos (`16:9`, `tapimg:…`) se caen solas porque su prefijo no es una colección; un id cuya colección existe pero cuyo nombre no, es un error. `--check` falla si el fichero no está al día. |
| `src/components/icon-picker.tsx` | `IconPicker({ value, onChange, removable })`: el selector de iconos. |
| `src/stores/icons-store.ts` | `useIcons`: `data` (los iconos que Rust ya devolvió en esta sesión), `request(id)` (junta los ids pedidos en un mismo pintado, 16 ms, en un único `icons_data`; si falla, se pueden volver a pedir) y `receive`. |
| `src-tauri/src/icons.rs` | El cliente de Iconify: catálogo, búsqueda, datos de iconos, iconos elegidos, limpieza del SVG. |
| `src-tauri/src/commands/icons.rs` | Los cinco comandos de abajo. |

Dependencias: `@iconify/utils` (dependencia de ejecución, la usa el script) y `@iconify/json` (dependencia de desarrollo con todas las colecciones; en `ignoreDependencies` de `knip.json` porque solo la lee el script desde `node_modules`).

## Iconos incluidos (`pnpm icons`)

```mermaid
flowchart LR
    SRC["src/**/*.tsx<br/>&quot;game-icons:crown&quot;"] -->|pnpm icons| GEN["src/lib/icons/bundled.ts"]
    JSON["@iconify/json"] --> GEN
    GEN --> ICON["&lt;Icon&gt;"]
    ICON -->|id no incluido| STORE["useIcons.request"] -->|icons_data| RUST["icons.rs"]
```

Tras añadir o cambiar un id de icono en el código, `pnpm icons`. `pnpm check` ejecuta `pnpm check:icons` (`node scripts/bundle-icons.mjs --check`), así que olvidarse de regenerarlo falla en local y en el CI. Por qué generarlo en vez de importar icono a icono: un solo componente para las dos clases de icono (escritos y elegidos), sin red para los iconos propios de la app, y en el paquete solo entran los iconos que se usan.

Un id montado con una plantilla (`` `lucide:${x}` ``) no lo ve el script: hay que escribir los ids enteros en algún sitio del código (una tabla) para que entren. No incluido quiere decir bajado de la red al usarlo, y los iconos propios de la app nunca deben necesitarla.

Qué colección: `lucide:*` para los iconos generales de la interfaz (la misma familia que usaba la app antes), `game-icons:*` para los conceptos de juego de las pantallas de «Jugar» y del registro de la partida: veneno (frasco), monarca (corona), iniciativa (puerta de mazmorra), bendición de la ciudad (castillo), cementerio (lápida), el sol y la luna del día/noche, «no se endereza» (candado), fuera de fase (portal), notas temporales (reloj de arena), etc. Deducido: otras colecciones valen cuando encajan, siempre que el id se escriba tal cual.

## Iconos elegidos (el selector)

`IconPicker` es un botón con el icono actual (o un hueco) que abre un popover, como el IconPicker de la web del proyecto, pero cada petición pasa por Rust porque la vista web nunca sale a internet:

- **Elegir colección**: todas las colecciones visibles de Iconify (`icons_collections`, por categoría y nombre, con cuántos iconos tiene cada una) más «Todas las colecciones», que busca por nombre en todas (`icons_search`). Se abre en la colección del icono actual, o en `game-icons` si no hay.
- **Filtro**: dentro de una colección, un filtro local sobre sus nombres (`icons_names`); en «todas las colecciones», el texto de búsqueda («Buscar en todas (2 letras o más)…»: dos letras como mínimo).
- **Páginas**: 240 iconos cada vez (`PAGE_SIZE`) y un botón «Mostrar más» para los siguientes; los que se ven se piden juntos por `useIcons`.
- **Elegir** llama a `icons_choose(id)`, que guarda los datos del icono para verlo sin red, y devuelve el id entero (`game-icons:crown`) a `onChange`. Con `removable`, «Sin icono» lo quita.

Las colecciones, nombres y búsquedas ya cargados se guardan además en variables del módulo durante el resto de la sesión.

## Lado de Rust (`icons.rs`)

| Comando | Hace |
|---|---|
| `icons_collections()` | `GET api.iconify.design/collections` → `Vec<IconCollection { prefix, name, total, category }>`, sin las colecciones ocultas ni los prefijos raros. |
| `icons_names(prefix)` | `GET /collection?prefix=…` → todos los nombres (con y sin categoría), ordenados. |
| `icons_search(text)` | `GET /search?query=…&limit=999` (el máximo de la API); el texto va en minúsculas, cortado a 40 caracteres, solo letras, cifras, espacios y guiones. Los resultados se guardan en memoria por búsqueda. |
| `icons_data(ids)` | `BTreeMap<id, IconData { body, vb }>`, de memoria, de los elegidos en disco o de `GET /<prefijo>.json?icons=a,b,…` (120 por petición, como mucho 2.000 ids por llamada). |
| `icons_choose(id)` | Como `icons_data` con un id, y luego lo escribe en el fichero de elegidos. `NotFound` si el icono no existe. |

- **Red**: por `sources::ExternalFetcher` con la entrada nueva de la lista de permitidos `("api.iconify.design", "/")`, así cada redirección se vuelve a comprobar y las respuestas tienen tope de tamaño (8 MiB de JSON, `MAX_JSON`). Véase [Fuentes externas](Fuentes-externas).
- **Ids**: `split_id` solo acepta `prefijo:nombre` con letras ASCII minúsculas, cifras, `-` y `_`, hasta 64 caracteres cada parte; a una URL nunca llega nada más (`odd_ids_never_reach_the_url`). `valid_id` lo usa la biblioteca para rechazar un icono de etiqueta malo.
- **Alias**: `resolve` sigue hasta 6 saltos de alias, hereda la medida y suma giros y volteos; `to_svg` hace lo mismo que `iconToSVG` de `@iconify/utils` (las transformaciones en un `<g>`, ancho y alto cambiados a 90°/270°), así los incluidos y los bajados se ven igual.
- **Limpieza** (`is_safe`): el cuerpo se mete en la página tal cual (`dangerouslySetInnerHTML`), así que pasa por una **lista de permitidos, no de prohibidos**: tiene que ser XML bien formado y sin DTD, cada elemento y atributo tiene que estar en la lista, cada referencia tiene que ser un `#id` local, y una animación no puede apuntar a un enlace ni a un manejador (`dangerous_svg_is_rejected`). Las listas salieron de `@iconify/json` entero, y `whole_iconify_collection_passes` (a mano, `--ignored`) comprueba que los 429.227 iconos siguen pasando. Ninguno usa `<script>`, `<style>`, `<image>`, `<a>` ni `<text>`. Los incluidos salen de `@iconify/json` al compilar y son de fiar.
- **Dónde se guarda**: el catálogo (la lista de colecciones y los nombres de cada una) en la caché, `app_cache_dir/iconos/` (`colecciones.json`, `<prefijo>.json`), renovado a los 7 días (`REFRESH_AFTER`); se puede borrar. Los datos de los iconos vistos en el selector, solo en memoria. Los **elegidos**, a los que apunta algo guardado, van a `app_data_dir/icons/chosen.json` (escrito de forma atómica), así el icono de una etiqueta se ve sin red o tras borrar la caché. Véase [Almacenamiento y blobs](Almacenamiento-y-blobs).

## Dónde se usan los iconos elegidos

- **Etiquetas de la biblioteca**: `tags.icon` (migración `0007_icono_etiqueta.sql`), `Tag.icon`, `tag_icon_set`, y viajan en el `.tapdeck`. Véanse [Biblioteca de mazos](Biblioteca-de-mazos) y [Formato del paquete de mazo](Formato-del-paquete-de-mazo).

## Tests

- Rust: `icons::tests` (se rechazan los ids que podrían romper una URL, se rechaza el SVG peligroso y no `url(#a)` ni los nombres que contienen «on», un alias hereda de su padre y se voltea).
- `pnpm check:icons` mantiene `bundled.ts` al día con el código.

## Véase también

- [Arquitectura del frontend](Arquitectura-del-frontend)
- [Convenciones](Convenciones)
- [Fuentes externas](Fuentes-externas)
- [Biblioteca de mazos](Biblioteca-de-mazos)
- [Almacenamiento y blobs](Almacenamiento-y-blobs)
- [IPC y manejo de errores](IPC-y-manejo-de-errores)
- [Tests y CI](Tests-y-CI)
- [Índice de ficheros](Índice-de-ficheros)
