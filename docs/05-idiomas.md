# 05 · Cualquier idioma

Sí: el proceso no depende del idioma. La imagen no lleva texto, así que el idioma solo afecta a **lo que se escribe en los bocadillos** y a la **fuente** con la que se dibuja.

## Lo que hay que comprobar

### 1. La fuente tiene los caracteres

Comic Neue cubre latín completo (acentos, ç, l·l, ñ, ü) y griego básico. **No** cubre cirílico, árabe, hebreo, chino, japonés ni devanagari.

| Idioma | Fuente sugerida |
|---|---|
| Español, catalán, francés, portugués, italiano, alemán | Comic Neue Bold |
| Ruso, ucraniano, búlgaro | Comic Neue no; usar DejaVu Sans Bold o una fuente cirílica redondeada |
| Griego | Comic Neue cubre lo básico; comprobar tildes |
| Árabe, hebreo, persa, urdú | Fuente con shaping y RTL (Noto Naskh Arabic, Noto Sans Hebrew) |
| Chino, japonés, coreano | Noto Sans CJK correspondiente; el cuerpo de letra debe subir |
| Hindi, bengalí, tamil | Noto Sans del script; comprobar conjuntos de consonantes |

### 2. El texto se compone, no se dibuja

El script mide con la propia fuente (`draw.textlength`), así que si la fuente tiene los glifos, el ajuste de líneas funciona igual.

### 3. Escritura de derecha a izquierda

Para árabe o hebreo, además de la fuente hace falta:

- dar la vuelta al orden de los bocadillos en la viñeta (derecha → izquierda)
- componer el texto con `arabic_reshaper` + `python-bidi`, o usar PIL con `libraqm` disponible
- y recordar que en un cómic RTL el primer globo está arriba a la **derecha**

Es el único caso donde el guion cambia, no solo el texto.

## Lo que no cambia

- El prompt de la imagen sigue en inglés: describe la escena, nunca el texto.
- La estructura del documento de clase es la misma (transcripción → vocabulario → expresiones), en el idioma del cómic.
- Los signos de puntuación propios (¿ ¡ en español, « » en catalán, ؟ en árabe) se escriben directamente; no hay que «traducirlos» a ASCII.

## Aviso práctico

Al cambiar de idioma, prueba con **una** viñeta y comprueba que la fuente no muestra cuadraditos (`□`) en lugar de letras. Ese cuadradito significa glifo ausente: hay que cambiar de fuente, no de proceso.
