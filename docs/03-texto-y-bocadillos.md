# 03 · Texto y bocadillos

## Por qué el texto no va dentro de la imagen

Un modelo de imagen no escribe: **dibuja formas que parecen letras**. No conoce la ortografía. Con una palabra corta y grande en inglés suele acertar; con catalán o español acentuado y en cuerpo pequeño falla:

- pierde acentos: «sóc» → «soc»
- la «ç» se convierte en «c»
- la «l·l» desaparece
- una palabra de ocho letras sale con una letra cambiada o inventada

Y como el texto son píxeles pegados al dibujo, **no se puede corregir**: cambiar una coma obliga a regenerar la viñeta entera, con lo que el personaje cambia de cara y se paga otra imagen.

Ventajas del texto montado aparte:

- ortografía exacta, con acentos y cedillas
- se corrige en un segundo sin tocar el dibujo
- se puede agrandar la letra para quien lee con dificultad
- el texto se puede copiar, buscar y reutilizar en el material de clase
- no cuesta un crédito más

## El bocadillo

Se pinta **como una sola forma**: la elipse (o nube) y la cola se unen en una máscara, y el contorno se calcula dilatando esa máscara. Así el borde nunca atraviesa el interior, que es el error clásico de dibujar la cola como un triángulo con contorno propio.

```python
mask = Image.new("L", img.size, 0)
md = ImageDraw.Draw(mask)
md.rounded_rectangle(box, radius=(y1 - y0) // 2, fill=255)
md.polygon([base1, base2, tip], fill=255)
outer = mask.filter(ImageFilter.MaxFilter(stroke * 2 + 1))
img.paste(Image.new("RGB", img.size, ink), (0, 0), outer)   # contorno
img.paste(Image.new("RGB", img.size, "white"), (0, 0), mask) # relleno
```

- Diálogo: elipse con cola. Pensamiento: nube (`"shape": "cloud"`).
- La cola sale de la parte del bocadillo más cercana a la boca del personaje.
- El bocadillo no tapa la cara ni el detalle del chiste.

## El texto

- Tipografía **Comic Neue Bold** (gratis, OFL). Alternativa: Bangers para títulos, DejaVu Sans Bold como último recurso.
- Se ajusta por palabras al ancho interior del bocadillo, con relleno de ~28 px.
- Bloque **centrado vertical y horizontalmente**; interlineado = alto de fuente + 4 px.
- Tamaño mínimo pensado para leerse en un cuarto de página impreso: no bajar de 36 px sobre una imagen de 1536 px de ancho.

## Hueco para escribir a mano

Si la viñeta va a usarse como hoja de alumno, el bocadillo vacío tiene que ser **más grande** que el de la versión con texto. Tres líneas de escribir debajo del dibujo funcionan mejor que un bocadillo pequeño cuando los alumnos son niños.
