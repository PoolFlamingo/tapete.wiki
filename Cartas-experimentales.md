# Cartas experimentales

[English](Experimental-Cards) · **Español**

Para probar cartas que aún no han salido (una filtración, un adelanto, una inventada), que Scryfall no tiene. Un deck se marca como **experimental** en sus propiedades, y entonces la persona puede decir qué carta es cada imagen sin vincular (nombre, coste, tipo, texto de reglas, fuerza y resistencia…) o crear cartas desde cero. A partir de ahí esa carta cuenta en las estadísticas, se puede diseñar como proxy y se juega en la mesa con sus datos.

## La marca y los datos son dos cosas

- **La marca** es `decks.experimental` (migración `0019_experimental_decks.sql`), aparte del deck como su formato o su idioma: no toca `updated_at`, no se deshace con Ctrl+Z, se copia al duplicar el deck y viaja en el `.tapdeck` (`Library.experimental`, que solo se aplica a un deck que llega nuevo). `deck_experimental_set(decks, experimental)`, `deck_experimental_get(id)`. En pantalla: el diálogo de propiedades y el menú del deck en la [Biblioteca de mazos](Biblioteca-de-mazos), un matraz junto al nombre, y `stores/experimental-store.ts` para el deck abierto.
- **Los datos** son `DeckCard.own_data` (`ownData`), un `CardData` como el que usa el diseñador. Es un campo de la carta y no parte de su diseño, porque una foto subida puede seguir siendo la imagen sin ningún diseño.

La marca solo abre la puerta a escribir. Quitarla no borra nada: las cartas ya escritas siguen contando y se pueden seguir editando.

`DeckCard::own()` da los datos **solo si la carta es propia y no está vinculada a nada**. Un vínculo siempre gana: lo que es una carta real sale de Scryfall.

## La ficha de datos

`features/own-card/own-card-dialog.tsx` (diálogo `ownCard`). Todo es texto (`OwnSheet` → `OwnFace`), y lo entiende Rust (`tapete_core::design::own_card`):

| Qué | Cómo |
|---|---|
| Coste | `normalize_cost`: `1GWU` o `{1}{G}{W}{U}`; de él salen el valor de maná y los colores. Un híbrido se escribe en el orden en que lo imprimen las cartas (`{U/G}` → `{G/U}`), también en el texto de reglas: Scryfall solo tiene dibujo para ese |
| Tipo | Botones con las palabras en inglés (`type-line.ts`) y un campo para los subtipos. Una línea pegada en cualquier idioma de diseño se pasa a inglés (`language_types::english_type_line`), que es lo que entienden las estadísticas y la mesa |
| Color | Solo se pide si no hay coste (una ficha, una cara trasera) |
| Fuerza/resistencia, lealtad, defensa | Solo las que tiene ese tipo |
| Maquetación | Normal, dos caras, modal de dos caras, aventura o partida |
| Todo lo demás | Lo deduce `build`: identidad de color, habilidades, la maquetación de una saga, una clase o una ficha… |

`own_card_summary` dice mientras se escribe qué se ha entendido (valor de maná, identidad de color, habilidades), así que un error se ve antes de guardar.

Hay tres maneras de rellenarla, que se pueden mezclar (`sheet.ts::fill`: lo que una lectura no encuentra se queda como estaba):

1. **A mano.**
2. **Pegando el texto** de un spoiler (`own_card_parse`): nombre con su coste, tipo, reglas, fuerza y resistencia; dos caras separadas por una línea.
3. **Leyendo la imagen** (`own_card_read_image`, el OCR de [Identificación de cartas y OCR](Identificación-de-cartas-y-OCR)). El coste de maná nunca se lee: sus símbolos son dibujos.

`own_card::from_lines` recompone lo que da el OCR, que llega en trozos sueltos y en cualquier orden (por eso `OcrLine` dice dónde empieza cada uno, `x`): los trozos a la misma altura son una fila, de izquierda a derecha. El nombre es el trozo más largo de la primera fila (los símbolos del coste se leen como una palabra del tipo «OcO»); la línea de tipo se reconoce sin su raya y con el símbolo del set como unas letras sueltas al final; los párrafos del texto de reglas se distinguen por el espacio entre líneas; y el texto de ambientación entre comillas se deja fuera (sin comillas no se distingue de una regla). El resultado siempre lo revisa la persona.

Guardar (`own_card_write`) se aplica a la carta y a sus copias: las que tienen el mismo nombre o, la primera vez, la misma imagen. Una foto se conserva; a una carta que no la tiene se le pinta su proxy. Si ya tenía un diseño, el diseño sigue a los datos nuevos y conserva lo que se eligió a mano. Un nombre nuevo se cambia también en la lista escrita, porque por él se sabe la sección de una carta (comandante, compañero).

## De dónde salen las cartas

- **De una imagen que ya está en el deck**: clic derecho › «Datos de la carta…».
- **De cero** (`own_card_create`): en el panel de la lista, en «Añadir carta» y en el menú de una casilla vacía.
- **De la lista**: en un deck experimental, `loadList` convierte lo que Scryfall no encuentra del mazo principal, el comandante y el compañero en proxies solo con su nombre (`own_cards_from_list`), una por copia. El resto se anota como en cualquier deck. Van en el orden de la lista. Los decks cargados antes de marcarlos tienen un botón para los nombres que se anotaron entonces (`deck_missing_names`).

🛑 **Volver a cargar la lista no vacía lo escrito**: un nombre que no se encuentra pero que ya era una carta experimental del deck sigue siendo esa carta, con sus datos, su diseño y su imagen (`proxiesForList`), aunque se haya quitado la marca.

Los comandos que pintan una proxy se aseguran antes de que los símbolos de maná estén descargados (`painting`, en `commands/own_cards.rs`): si no, a quien nunca hubiera abierto el diseñador le saldrían círculos grises.

Una carta solo con su nombre dice «SIN DATOS» en su hoja; con un tipo, «EXPERIMENTAL». Esa insignia va debajo del título y no encima: el nombre es lo que dice qué carta es.

Una proxy hecha de cero no tiene más imagen que su diseño (`designIsItsImage`), así que en ella no se ofrece «Quitar diseño». Ponerle una imagen sustituye al diseño.

## En el resto de la app

- **[Estadísticas](Estadísticas)**: cuenta con sus datos (curva, colores, tipos, funciones). No tiene precio ni se inventa ninguno, y queda fuera de la legalidad de los formatos; `DeckStats.unreleased` tiene los nombres, y el resumen lo dice.
- **[Diseñador](Interfaz-del-diseñador)**: se diseña como cualquier otra carta. Sus copias se agrupan por el nombre, y la pestaña «Carta» deja editar sus datos.
- **[Mesa de juego](Mesa-de-juego)**: solo se juega si la partida tiene «Permitir cartas experimentales», **apagado por defecto**. El editor de listas para jugar las ofrece siempre, y «Permitirlas», junto a los botones de empezar, enciende la opción.

## Cuando salen

«¿Ya han salido?» (`released-dialog.tsx`, `own_cards_released`) pregunta a Scryfall por los nombres exactos de las cartas experimentales: no se adivina nada. Las que tiene se pueden:

- **vincular conservando la imagen o el diseño** (`own_card_release`): el diseño recibe los datos oficiales y los escritos se quitan;
- **cambiar por la carta oficial**, como con «Cambiar carta».

Vincular una a mano («Vincular con una carta…») hace lo mismo que lo primero.

## Véase también

- [Mesa de juego](Mesa-de-juego)
- [Panel de la lista del mazo](Panel-de-la-lista-del-mazo)
- [Interfaz del diseñador](Interfaz-del-diseñador)
- [Modelo del mazo](Modelo-del-mazo)
