# Còmic per a l'aula / Cómic para el aula

Cómo convertir un relato breve en una viñeta de cómic para clase, con **texto real montado sobre el dibujo** en lugar de texto dibujado por la IA.

Nace de un taller real: un PDF didáctico de catalán («Anem a casa»), un cuento propio («El cyborg y el hada») y las lecciones aprendidas intentando que una IA leyera un cómic: los números de página que no ve, el orden de las viñetas que no acierta, el diálogo y el pensamiento que confunde.

**La regla que gobierna todo:** la IA dibuja; el texto lo pone un script. Un modelo de imagen no escribe: dibuja formas que parecen letras. Pierde acentos, rompe la «l·l», inventa palabras, y como el texto son píxeles pegados al dibujo, corregir una coma obliga a regenerar la imagen entera y a pagarla otra vez.

---

## Índice

| Apartado | Qué contiene |
|---|---|
| [`docs/01-proceso.md`](docs/01-proceso.md) | El flujo completo, paso a paso, con costes |
| [`docs/02-orden-de-lectura.md`](docs/02-orden-de-lectura.md) | Reglas para leer y reconstruir un cómic: viñetas, globos, pensamientos, páginas |
| [`docs/03-texto-y-bocadillos.md`](docs/03-texto-y-bocadillos.md) | Cómo se monta el texto: bocadillos, colas, tipografía |
| [`docs/04-material-de-clase.md`](docs/04-material-de-clase.md) | El documento de texto (transcripción, vocabulario, expresiones) y la hoja del alumno |
| [`docs/05-idiomas.md`](docs/05-idiomas.md) | Cualquier idioma: fuentes, acentos, escritura de derecha a izquierda |
| [`guia-para-el-agente/SKILL.md`](guia-para-el-agente/SKILL.md) | La guía lista para instalar en un agente (Hermes / Taller) |
| [`scripts/comic_panel.py`](scripts/comic_panel.py) | El script que monta los bocadillos con texto real |
| [`ejemplos/`](ejemplos/) | La viñeta de prueba, la página, la hoja de alumno y el documento de texto |

---

## Ejemplo incluido

Fragmento de *El cyborg y el hada* (capítulo 6): al Grobic le cae una piña en la cabeza y cree que el bosque se desmorona.

- `ejemplos/vineta_prueba.png` — viñeta terminada, con bocadillos de texto real
- `ejemplos/pagina_prueba.png` — la viñeta a tamaño de cuarto de página A4
- `ejemplos/vineta_bocadillos_vacios.png` — la misma viñeta sin texto
- `ejemplos/pagina_alumno.pdf` — hoja para que el alumno escriba los diálogos
- `ejemplos/texto_vineta1.docx` / `.pdf` — el texto del cómic como material de clase

---

## Inicio rápido

```bash
# 1. Fuente para los bocadillos (una vez)
mkdir -p fonts && curl -sL -o fonts/ComicNeue-Bold.ttf \
  https://github.com/google/fonts/raw/main/ofl/comicneue/ComicNeue-Bold.ttf

# 2. Genera la viñeta SIN texto con tu generador de imágenes
#    (ver docs/01-proceso.md para el prompt)

# 3. Monta los bocadillos
python3 scripts/comic_panel.py viñeta.png salida.png spec.json
```

`spec.json`:

```json
{
  "font": "fonts/ComicNeue-Bold.ttf",
  "size": 44,
  "bubbles": [
    {"box": [55, 30, 540, 250],
     "tail": [[300, 248], [345, 248], [330, 455]],
     "text": "¡El bosque se desmorona!"}
  ]
}
```

`box` es el rectángulo del bocadillo en píxeles; `tail` son los dos puntos de la base y la punta que señala a quien habla. Se puede forzar `"shape": "cloud"` para un globo de pensamiento.

---

## Licencia

Código bajo MIT. Textos, guías y ejemplos bajo CC BY-SA 4.0. Ver [`LICENSE.md`](LICENSE.md).
