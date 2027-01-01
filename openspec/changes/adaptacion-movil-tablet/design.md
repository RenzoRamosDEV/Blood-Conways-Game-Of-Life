# Design

## Context

- `petri.layout` decide la geometría e `index.html` la repite en CSS, donde `--u` es un punto a la escala actual. Los tests fijan ambas. Cada medida de aquí va en los dos sitios.
- Medidas en puntos a escala 1. Se reservan 0,62 em por carácter, aunque OpenMono ocupa 0,6, y 1,55 por línea.
- "Baja", "alta" y "ancha" son las composiciones de página actuales; este cambio añade "entera".
- Causas comprobadas en Chrome:
  - **Restos del toque**: no es el puntero, que el host ya retira. Al bajar el dedo se enfoca el control; al levantarlo, Petri mueve el foco por programa y `ui` siempre muestra el foco puesto así.
  - **Sir robin**: el dibujo de un patrón que no cabe usa el color de mancha, con contraste 1,21.
  - **Canvas 2D**: el coste es proporcional al número de trazos. El host guarda, ajusta y restaura el estado del canvas en cada uno.

## Goals / Non-Goals

**Goals:** una sola fuente para cada decisión de reparto, comprobable sin navegador, y ningún cambio visible en la composición ancha, salvo el icono de LinkedIn.

**Non-Goals:** detectar si hay dedo o ratón, y evitar los costes internos del host.

## Decisions

### D1. "Sin ratón" es toda composición que no sea la ancha

Ni `ui` ni `ui.web` dicen qué puntero hay. `page_arrangement != .Wide` decide, en las tres pantallas: sin letras de atajo (Empezar/Volver, Cerrar, Cargar), sin sección TECLAS y con nombres bajo los iconos. Atajos y etiquetas flotantes no cambian.

Alternativa descartada: recordar el último puntero; la interfaz cambiaría bajo el dedo. Consecuencia: una tableta tumbada de 1080x700 ve la composición ancha, con letras.

### D2. Mínimos y cortes

| Qué | Antes | Ahora |
|---|---|---|
| `min-height` de `main`, ventana < 560 de ancho | 480 | 440 |
| `min-height` de `main`, ventana ≥ 560 de ancho | 300 | 232 |
| `touch-action: pan-y` | alto ≤ 479 / ≤ 299 | alto ≤ 439 / ≤ 231 |
| Baja | alto < 460 | alto < 460 **y** ancho ≥ 560 |
| Referencia de escala de pie | 560 x 760 | 620 x 900 |

- Se conserva la guarda actual contra la barra de desplazamiento: `(min-width: 576px), (min-width: 560px) and (min-height: 232px)`.
- 440 deja 14 puntos de respiro bajo 454. A 232 no sobra nada: es el límite que admite el contenido.
- Por debajo de 560 de ancho la cabecera baja no cabe, así que siempre es alta. La consulta CSS de la baja para el vídeo pasa a `(height < 460px) and (min-width: 560px)`.
- La referencia 620 x 900 hace que toda ventana de pie ampliada tenga, en reposo, sitio para la composición entera. Los móviles siguen a escala 1.

### D3. Composición entera (tableta de pie)

`PageArrangement.Full`: no es ancha, alto ≥ ancho y, en reposo, ancho ≥ 620 y alto ≥ 900.

| Ventana | Escala | En reposo |
|---|---|---|
| 744x1059 | 1,171875 | 635 x 904 |
| 800x1208 | 1,28125 | 624 x 943 |
| 820x1106 | 1,21875 | 673 x 907 |

Una columna centrada de `min(ancho − 24, 640)`, con 16 entre piezas:

1. Logotipo de 180 de ancho.
2. Entradilla a 17, para que quepa en una línea.
3. QUÉ ES y CÓMO SE JUEGA, en dos columnas iguales separadas 24.
4. Recuadro de reglas con el aspecto "medio" de D4.
5. PRUEBA ESTO y CÓMO ESTÁ HECHO, también en dos columnas.
6. Hueco flexible, y Empezar junto a Ver vídeo, con el reparto de la alta.

El caso más justo, 620x900, deja unos 2 puntos además de esas separaciones. `video_link` y el CSS usan el ancho de columna de 640: `right: max(12u, 50cqw − 320u)`, `bottom: 64u`. El padre del botón en `start_id` es `CONTENT`. La galería usa aquí su composición alta, sin cambios.

Alternativa descartada: una sola columna de texto; deja menos de 12 puntos y líneas demasiado largas.

### D4. El contenido elige el aspecto más holgado que cabe

`body` prueba en orden y se queda con el primero cuyo alto cabe. El alto se calcula con las mismas funciones que dibujan.

Reglas:

| Aspecto | Título | Margen | Separación | Celda | Junto a la flecha | Letra |
|---|---|---|---|---|---|---|
| Amplio (`ROOMY`, hoy) | sí | 20 | 14 | 15 | 12 | 14 |
| Medio | sí | 16 | 10 | 13 | 10 | 14 |
| Cómodo | no | 12 | 8 | 12 | 10 | 14 |
| Ceñido (`TIGHT`, hoy) | no | 6 | 3 | 8 | 6 | 14 |
| Mínimo | no | 3 | 2 | 6 | 2 | 13 |
| Sin grupos | no | 4 | 3 | 7 | 4 | 13 |

"Sin grupos" quita los dos encabezados y antepone "viva:" o "vacía:" a cada regla. Mide 101 de los 104 disponibles a 560x232. La ancha usa siempre el amplio.

Textos de las pestañas, letra y separación: 14 y 12; 13 y 6; 13 y 6 sin el título PRUEBA ESTO; 13 y 2 sin ese título. El último deja 1,2 puntos en Jugar a 560x232.

Logotipo de la alta: `clamp(130 + (alto − 440) · 0,5; 130; 300)`.

### D5. Ocho sitios en la caja de iconos

Patrones, aleatorio, limpiar, tamaño, velocidad, ayuda, GitHub y LinkedIn. Sin separación entre sitios (`ICON_GAP` desaparece). `icon_spot` deja de dar sitios iguales.

**Enlaces**, los dos últimos: 44 de ancho, o 38 con menos de 364 de ventana.

**Nombres**: un tamaño `s` cabe si los seis iconos Blood disponen de la suma de `max(44; 0,62 · s · letras + 1,6)`: 281,9 a 9; 299 a 10; 319,5 a 11. Se usa el mayor que quepa. El sitio que sobra se reparte por igual entre los seis. Celda de 44 de alto: icono de 20, 3 de separación y nombre, centrados y en el color apagado.

| Composición | Caja | Iconos Blood |
|---|---|---|
| Filas (< 560) | Margen lateral 1 (antes 6) | `ancho − 2 − enlaces`; sin nombres, seis iguales |
| Esquinas, no ancha | Nombres al mayor tamaño que quepa con la marcha a 198; si ni 9 cabe, 9 y la marcha encoge | Suma del tamaño elegido, más 88 y 6 de margen |
| Esquinas, ancha | 358 | Seis de 44, sin nombres |

- En filas hay nombres desde 360 hasta 363 y desde 372. Entre 364 y 371 los enlaces recuperan los 44 obligatorios y no queda sitio; ningún móvil habitual mide eso.
- A 320 sin nombres, cada icono mide 40,3.
- **Marcha en esquinas**: `min(198; ancho − 28 − 8 − caja de iconos)`. Por debajo de 198, Paso mide 44 y Reproducir/Pausar pierde su icono. A 560 quedan 92,6 para los 84 del texto.
- El nombre accesible de ayuda pasa a "Ayuda, ¿qué es esto? (tecla I)". Los demás ya contienen su texto visible, y no se tocan: el CSS depende de ellos.

`Links` gana `profile`. CSS, medido desde la derecha:

| Pantalla | LinkedIn | GitHub | Ancho |
|---|---|---|---|
| Páginas | 12u | 56u | 44u |
| Juego, filas | 1u | (1 + L)u | L = 44u, o 38u si `width < 364px` |
| Juego, esquinas | 17u | 61u | 44u |

Las distancias al pie no cambian.

### D6. Icono de LinkedIn

SVG en línea, dibujado para el proyecto, en una caja de 16 con `fill: currentColor`:

```
M2 0h12a2 2 0 0 1 2 2v12a2 2 0 0 1-2 2H2a2 2 0 0 1-2-2V2a2 2 0 0 1 2-2Zm.6 6v7.4h2.3V6ZM3.75 2.3a1.35 1.35 0 1 0 0 2.7 1.35 1.35 0 0 0 0-2.7ZM6.6 6v7.4h2.3V9.5c0-1 .4-1.7 1.3-1.7s1.1.6 1.1 1.6v4h2.3V8.9c0-1.9-.6-3.1-2.5-3.1-1.1 0-1.9.5-2.3 1.2V6Z
```

Necesita `fill-rule="evenodd"`. Comparte reglas y etiqueta con `.repo`, y va después en el documento. Los tres enlaces del proyecto abren en otra pestaña: salir de la página pierde el dibujo.

### D7. El toque no cuenta como foco

En `step_surface`, una pulsación que empieza (`EV_DOWN`) sin ningún control bajo el puntero es de un dedo: al levantarlo (`EV_UP`), `model.focused` queda en falso y el foco no se mueve por programa. Se decide al bajar porque un dedo que tiembla sí señala el control antes de levantarse. Con ratón, `hovered()` da el control; con teclado o lector de pantalla no hay `EV_UP`. Es API pública y se probó en un navegador con toque emulado.

En CSS, las reglas `:hover` de los enlaces van dentro de `@media (hover: hover)`; las de `:focus-visible` quedan fuera.

**Clic tras el cambio de pantalla**: Petri cambia de pantalla al levantar el dedo y, justo después, el navegador manda el clic a lo que haya en ese punto, que puede ser un enlace recién llegado. Por eso cada enlace, y el botón del vídeo, pasa 0,4 segundos sin recibir pulsaciones al cambiar entre página y juego, con una animación CSS de `pointer-events` que no se ve. Se comprobó en Chrome que antes se abría el vídeo al tocar Ayuda, y GitHub al tocar Cargar por la derecha. Al tocar fuera del modal del vídeo pasa lo mismo en Firefox y WebKit, y se evita igual.

Consecuencia: tras un toque el foco no salta al control equivalente de la pantalla nueva. Tab empieza donde lo deje el navegador.

### D8. Galería

- **Color**: los patrones que no caben se dibujan con el rojo de vecina, #BA1830 (3,07:1), en vez del de mancha.
- **Nombres de la lista**: en una línea a 14 si caben todos los de la categoría; si no, en dos, partidos por palabras, con el mayor cuerpo entre 14, 13, 12, 11 y 10,5 en el que quepan todos. Peor caso, osciladores: 10,5 a 560x232 y 12 a 320x440.
- **Detalle bajo**: dibujo de 196, separación 24 y letra 13 si el texto cabe. Si no, dibujo de 120, separación 16 y letra 12 o, si tampoco, 11. A 560x232 sobran 6,8 con la historia más larga. El botón sigue bajo el dibujo.
- **Detalle alto**: sin cambios; a 320x440 quedan 26,8 para el dibujo, por encima del mínimo de 24.

Alternativa descartada: partir el detalle en dos pestañas; añade un control y un estado que la letra de 11 evita.

### D9. Menos trazos

- **Logotipo**: al dibujar el contorno se salta cada punto que se aparte menos de 0,15 puntos de pantalla de la recta entre el último conservado y el siguiente. A 100 de ancho pasa de 200 a 107 segmentos.
- **Bordes rasgados**: 40 mordiscos como mucho (antes 80), un solo trazo por tramo de igual profundidad y ninguno donde es cero. Un trazo de largo cero se pintaría como un disco.

Trazos por fotograma a 390x664. El "antes" al azar se midió en un prototipo, con otra malla:

| Caso | Antes | Después |
|---|---|---|
| Malla vacía | 564 | 361 |
| Malla al azar | 723 | 506 |

Un test fija el presupuesto: 380 con la malla vacía y 540 al azar. Los cuentan los canvas de la escena, no el navegador.

Medido en Chrome sin interfaz, sin WebGPU, a 390x664 con densidad 3, malla al azar, 30 generaciones por segundo pedidas, cuatro turnos alternos de 6 segundos:

| CPU | | Antes | Después |
|---|---|---|---|
| Frenada 4 veces | Fotogramas/s | 52, 59, 60, 55 | 53, 60, 60, 60 |
| Frenada 4 veces | Generaciones/s | 26, 30, 30, 28 | 27, 30, 30, 30 |
| Frenada 8 veces | Fotogramas/s | 40, 39, 28, 37 | 43, 51, 47, 39 |
| Frenada 8 veces | Generaciones/s | 21, 20, 15, 20 | 23, 26, 25, 20 |

Frenada 4 veces casi se llega al tope de la pantalla y apenas hay diferencia; frenada 8 veces la media sube de 36 a 45 fotogramas. Siempre se pasa de 30 tras el cambio. No se ha medido en un móvil real.

Descartado: retícula con un solo trazo discontinuo (se emborrona y se desplaza) y unir células también en vertical (ahorra unos 17 trazos).

### D10. Aviso de fallo

El host ya retira la aplicación y rellena `#error` tanto si no arranca como si pierde los gráficos. Basta un texto válido para ambos casos:

- **Petri se ha parado.**
- "Vuelve a cargar la página. Si no arranca, prueba con otro navegador."
- `<a href="">Volver a cargar</a>`: recarga sin JavaScript. Mínimo 44 x 44, rojo de enlace y foco visible.
- El mensaje del host, en inglés, queda debajo como detalle.
- Con 300 px de alto o menos, el aviso empieza arriba y junta sus líneas para no tocar los enlaces del pie.

## Risks / Trade-offs

- [Las medidas son sobre papel y hay márgenes de 1 a 3 puntos: Jugar y reglas a 560x232, entera a 620x900] → El test que comprueba que nada se recorta recorre esos tamaños. Si uno falla, se reduce una separación de su tabla, nunca el cuerpo por debajo de 9 ni un control por debajo de su mínimo.
- [Canvas 2D puede no llegar a 30 fotogramas en equipos lentos] → Se anotan ambas medidas y el coste por trazo del host; el presupuesto impide retroceder.
- [CSS y Blood pueden divergir] → Los tests de `dist` y `layout` fijan los mismos números, y la comprobación en navegador compara enlace y dibujo.
- [Sin letras, quien use teclado en una ventana pequeña no las ve] → Siguen en las etiquetas de los iconos, en los nombres accesibles y en el texto para lectores.
- [`add-game-of-life` sin archivar] → Archivarlo antes; si no, los requisitos modificados no tienen base.
- [La pérdida de gráficos borra el dibujo] → El módulo no guarda nada; el aviso solo permite empezar de nuevo.

## Migration Plan

Un único despliegue del sitio estático. Vuelta atrás: revertir los commits y publicar de nuevo.
