# 01 · El proceso

Siete pasos. Los cinco primeros son gratis; solo el cuarto cuesta créditos.

## 1. Elegir el fragmento

Dos o tres frases, con **una acción visible** y como mucho dos personajes. No hace falta que sea el principio del relato: funciona mejor un momento con conflicto o humor (una piña en la cabeza vale más que un párrafo descriptivo).

Criterio para niños y para aprendices de idioma: que la escena se entienda sin leer.

## 2. Escribir el guion en texto y aprobarlo

Antes de dibujar nada, se escribe la viñeta en texto:

```
Viñeta 1
Escena: el cyborg sentado bajo una encina, piña en la cabeza, alarmado;
        la ninfa se ríe a su lado.
Grobic (diálogo): "¡El bosque se desmorona!"
Liria (diálogo): "Es solo una piña. Dentro guarda vida."
```

Esto se le muestra a la persona que encarga el cómic. Aquí se corrige el texto, el orden y quién habla. Corregir aquí no cuesta nada; corregir después de dibujar cuesta una imagen.

## 3. Ficha de personajes

Tres o cuatro rasgos distintivos, siempre los mismos en cada viñeta:

- **Grobic**: robot redondeado, plateado, ojos azules grandes, antena, juntas simples.
- **Liria**: hada pequeña, pelo dorado, vestido verde hoja, alas translúcidas, risa fácil.

Con dibujo plano no hace falta imagen de referencia ni repeticiones: los rasgos bastan. En estilo realista sí hace falta referencia, y entonces cada viñeta se repite dos o tres veces.

## 4. Generar la imagen (una por viñeta)

Prompt, en el idioma que mejor entienda el modelo de imagen (normalmente inglés):

```
Comic book panel illustration for children. Flat vector cartoon style, thick clean
black outlines, bright warm colors, simple shapes. ABSOLUTELY NO TEXT, no letters,
no speech balloons, no captions. Scene: <escena, personajes con sus 3-4 rasgos>.
Characters centered, generous empty space at the top left and top right reserved for
speech balloons, nothing important near the edges.
```

Claves:

- **Aspecto horizontal** (`landscape`). Luego se recorta al formato de la celda.
- **Sin texto**, dicho dos veces (en la frase y dentro de la propia descripción).
- **Espacio libre arriba** a izquierda y derecha: ahí van los bocadillos.
- **Nada importante en los bordes**: el montaje recorta los lados.
- Estilo plano y contorno grueso: perdona defectos y se lee mejor en pequeño.

Coste: una imagen por viñeta. **No repetir por gusto**: se entrega el primer resultado y solo se regenera si se pide.

## 5. Montar los bocadillos

Con `scripts/comic_panel.py`. El texto se compone con tipografía real, se ajusta el ancho, se centra el bloque y el bocadillo se pinta con su cola como una sola forma (ver `03-texto-y-bocadillos.md`).

## 6. Montar la página

- A4 a **300 dpi** (2480 × 3508 px), márgenes de **15 mm**.
- Una viñeta de **cuarto de página** = 105 × 74 mm.
- Números de página, títulos y rótulos: los pone el montaje, nunca el modelo.

## 7. Entregar

- PNG de cada viñeta.
- PNG/PDF de la página.
- El **texto del cómic** en documento aparte (material de clase).
- Opcional, sin coste: la **versión con bocadillos vacíos** y la hoja del alumno.

## Prueba antes de producir

Una prueba = **una viñeta**, no una página. Se mira, se corrige el estilo y solo entonces se hace el resto. Así el gasto se controla desde el principio.
