# Design

## Context

Motivación en `proposal.md`; comportamiento en `specs/`. El repositorio no tiene código todavía.

Hechos comprobados con Blood 0.0.28:

- Un paquete externo con `ui` y `ui.web` compila a `wasm32-unknown-unknown` como `cdylib` (unos 860 KB, sin imports de WebAssembly).
- El host de `ui.web` arranca solo si existe `#surface`, carga sus recursos con rutas relativas, usa WebGPU con respaldo en Canvas 2D (Petri se queda con este: ver D9) y proyecta los controles como botones HTML reales.
- El host reenvía Escape y teclas de un carácter, no las flechas, e ignora la autorrepetición.
- `ui` no tiene API de hipervínculos.
- Un canvas de `ui` admite 256 trazos como máximo; los sobrantes no se dibujan.

## Goals / Non-Goals

**Goals:**
- Núcleo puro y comprobable sin navegador; `ui` solo en los módulos de aplicación y vista.
- Exports WebAssembly sin reglas de negocio.
- Build reproducible desde `package.lock`.

**Non-Goals:**
- Optimizar el algoritmo (HashLife, bitsets) o soportar mallas mayores que el máximo de D5.
- Abstraer el host o el motor de render tras puertos propios: hay una sola implementación.

## Decisions

### D1. Render: `ui` + `ui.web`

| Opción | A favor | En contra |
|---|---|---|
| **A. `ui` + `ui.web`** (elegida) | UI, estado y render en Blood; accesibilidad y puntero resueltos; host oficial | API pre-alpha; `allow_ffi`; límites del host (teclas, trazos) |
| B. WebAssembly propio + JS propio | Control total y módulo menor | Exige JavaScript propio: prohibido |
| C. WASI / terminal | Todo en Blood, sin host web | No ofrece interfaz de navegador |

### D2. Un paquete, módulos pequeños

```
package.blood  package.lock  index.html  THIRD-PARTY-NOTICES.md  fonts/  brand/
src/  grid     Dim, Grid, lectura y escritura de celdas    puro
      life     step, vecinas toroidales                    puro
      stroke   línea de celdas entre dos puntos            puro
      random   randomize(ancho, alto, semilla), densidad   puro
      patterns patrones, tamaño que piden, sugerencia     puro
      logo     logotipo en trazos                          ui
      prose    texto con tramos destacados, en líneas      puro
      app      Model, Msg, on                              ui.Cmds
      layout   dimensiones de malla y tamaño de celda      puro
      theme    paleta, letra y estilos                     ui
      ink      bordes rasgados y subrayado                 ui
      icons    iconos en trazos                            ui
      cells    celdas, manchas y retícula en un canvas     ui
      widgets  botones, pestañas y textos comunes          ui
      intro    presentación                                ui
      gallery  galería de patrones                         ui
      view     draw: juego y elección de pantalla          ui
      surface  exports WebAssembly                         ui.web
      dist     main que genera dist/                       std.sys.Fs
```

Los módulos con lógica tienen su `*_tests.blood`; el dibujo de `cells`, `widgets` y `gallery` se prueba desde `view` y `surface`. Dependencias: `surface -> view -> {intro, gallery} -> widgets -> {theme, ink, logo, icons}`; todos usan `app -> {life, stroke, random, patterns} -> grid`, y `layout` y `cells` donde hacen falta. `dist` es independiente.

- **Por qué un solo paquete**: es la forma ya comprobada y evita un workspace. Los efectos de `dist` quedan visibles en sus firmas (`needs`).
- **Alternativa**: miembro `dist` separado con capacidades propias. Solo se adopta si `main` y los exports no pueden convivir en un paquete; la tarea 1.1 lo comprueba.

### D3. Malla y paso

- `type Dim = u64 where self >= 1`; las entradas externas pasan por `Dim.check`.
- `Grid` guarda `w`, `h` y un vector de celdas por filas. `step` crea otra malla.
- Se cuentan ocho posiciones con módulo, sin deduplicar. Así 1x1 y 1xN siguen la misma regla sin casos especiales.

### D4. Estado y temporizador

`Model`: pantalla (`Intro`, `Game` o `Gallery`), página de la presentación, malla, manchas, generación, `running`, `epoch`, velocidad, cursor, trazo activo (`modo`, última celda), ajuste abierto, control con el foco, hora del evento en curso y hora prevista del avance.

- `on` programa `Tick(epoch)` con `cmds.after`, un periodo (1/velocidad) después de la hora prevista del avance anterior. Contar desde la hora real acumula el retraso con que el navegador atiende cada temporizador: medido, 30 generaciones/s se quedaban en 23, igual con 18x17 que con 96x64. Reproducir, pausar, limpiar, paso y cambio de velocidad incrementan `epoch`. Un `Tick` con otra época, o en pausa, se descarta sin reprogramar.
- Solo un `Tick` válido programa el siguiente. Si el retraso llega a un periodo se vuelve a contar desde ahora: no se recuperan generaciones perdidas, y una pestaña oculta avanza más despacio.
- Aleatorio no cambia la época, porque conserva el avance ya programado.
- **Alternativa**: cancelar temporizadores. `ui.Cmds` no lo ofrece; la época da el mismo resultado.

- **Pantallas**: `view` declara solo la actual, así que los controles y atajos de las demás no existen. Salir del juego pausa y corta el trazo. Cada mensaje de cambio lleva el control que debe recibir el foco, porque su identidad depende de la composición.
- El foco solo se mueve si algún control lo tenía. Si no, el host dibujaría el anillo pero dejaría el foco del navegador en la página, y Enter no haría nada. `surface` lo copia al modelo, como la hora.
- **Manchas**: `life.died(antes, después)`, pura, en una segunda malla. Editar una celda borra la suya.
- **Población**: se cuenta al dibujar, sin estado que pueda quedar desfasado.

**Semilla**: el módulo no importa reloj ni azar. `surface` copia al modelo el `now_ns` que recibe `step_surface` y aleatorio lo pasa a `std.rand.seeded`. `randomize` sigue siendo pura. No se escribe un generador propio. Densidad: `RANDOM_DENSITY_PERCENT = 30`.

### D5. Tamaño y dibujo de la malla

- **Medidas**: celdas de 32, 24, 16, 12, 8 o 6 px; se abre con 16. `columnas = zona / lado`, entre 8 y 200, y `filas`, entre 8 y 128. Si un límite no deja usar ese lado se usa el más cercano que lo respeta, para que la malla llene siempre la zona. Los botones saltan las medidas que darían la misma malla.
- **Máximo, medido** en Chrome cuando aún se usaba WebGPU (AMD RDNA 2), con relleno aleatorio y población. A 1920x1080, con 198x128: de 29,8 a 30 generaciones/s en cinco de cinco medidas, con entre 6 y 11 ms de trabajo por generación; con 248x160, alguna bajó a 27. A 2560x1440 oscila entre 25 y 30 con cualquier malla, también con 63x40: ahí limita pintar tantos píxeles, no el número de celdas. Con la malla a ventana completa, comparada por turnos con el panel anterior a 1280x800, 1920x1080 y 2560x1440, rinde igual o mejor (entre 28,5 y 30, con 3 a 8 ms).
- **Sin WebGPU, medido** en Chrome por turnos, antes y después de quitarlo. En escritorio, con la malla mayor, a 1280x800 y 1920x1080: 61 y 60 fotogramas/s. Con la CPU frenada 4 veces: en un móvil de 390x664, entre 45 y 61 antes y entre 36 y 43 después; en una tableta de 820x1106 con la malla mayor, 94x128, entre 39 y 57 antes y entre 18 y 24 después. Ahí, con 68x92 celdas, da entre 32 y 35. Se acepta a cambio de que se vea en los iPhone.
- **Cambio de medida o de ventana**: cada celda conserva su posición respecto al centro, `n / 2`. Así, crecer en varios pasos y volver no pierde nada; con márgenes repartidos a medias, el redondeo desplazaría el dibujo. Lo que queda fuera se pierde. La marcha no se detiene y el trazo en curso se corta.
- `surface` aplica el nuevo tamaño al modelo cuando recibe `EV_RESIZE`, antes de dibujar.
- Al dibujar: `celda = min(ancho_zona / columnas, alto_zona / filas)`; la malla se centra.
- **Celdas de menos de 14 px**: ni retícula ni manchas, que a ese lado pesan más que las células; un borde fino marca la malla. Cada célula monta medio punto sobre las vecinas para que el suavizado no deje rayas, y el cursor no baja de 12 px. Con 12 px la retícula aún se distinguía, pero recargaba.
- Un canvas para las líneas de columna y otro para las de fila: juntas pueden pasar de 256 trazos.
- Un canvas por fila para las células, con un trazo por mancha y otro por tramo contiguo de vivas: como mucho uno por columna.
- **Alternativas**: un nodo por celda (hasta 25600) o un solo canvas (supera los 256 trazos).
- Un test comprueba que `Rec.dropped` es 0 en el peor caso, un tablero de ajedrez de 200x128, con y sin retícula.
- Patrón inicial: R-pentominó centrado. Cabe en la malla mínima y evoluciona durante muchas generaciones.

### D6. Puntero y teclado

- La malla es un único nodo con `on_drag` y `on_click`. `on_drag` pinta; soltar un arrastre suprime el clic, así que `on_click` queda para Enter/Espacio y conmuta la celda del cursor.
- Las coordenadas se convierten con `DragEvent.rect` a celdas con signo. La línea (Bresenham) se calcula sin recortar y se descartan las celdas externas: recortar los extremos pintaría el borde.
- La malla llena la ventana y las cajas flotan encima: son `overlay` y se quedan con el puntero, así que pulsar en ellas no pinta. El contorno del cursor se dibuja en otra capa, sobre las cajas, para no perderlo de vista.
- **Ajustes**: tamaño y velocidad abren una caja sobre su icono, solo una a la vez. Al abrirla, el foco entra en ella; con Escape o el mismo icono vuelve a él. Pulsar fuera solo la cierra. Los atajos no la abren ni la cierran.
- **Etiquetas**: nombre y tecla del control que está bajo el puntero o tiene el foco. `draw` no puede consultar el foco: `surface` lo copia al modelo tras cada evento y, si cambió, dibuja otra vez.
- **Orden de Tab**: el host pone los controles flotantes detrás de los demás, así que la malla va primero. Al entrar en el juego el foco está en Reproducir.
- El anillo de foco de la malla lo dibuja `view` por dentro: el del host queda fuera de la ventana.
- `#surface` usa `touch-action: none` para que el navegador no convierta el trazo en desplazamiento.

| Tecla | Acción | Tecla | Acción |
|---|---|---|---|
| P | Reproducir / pausar | Z / X | Velocidad menor / mayor |
| N | Paso | W A S D | Mover cursor |
| C | Limpiar | E | Conmutar celda |
| R | Aleatorio | Enter / Espacio | Activar el control enfocado |
| G | Abrir o cerrar patrones | I / E | Abrir la presentación / salir de ella |
| Escape | Volver un nivel | V / B | Menos / más celdas |
| L | Cargar el patrón del detalle | | |

`data-capture-scroll="true"` permite los atajos sin foco previo. Se registran minúsculas y mayúsculas. El nombre accesible de la malla incluye el cursor; durante la marcha omite si la celda está viva y nunca es una región activa.

### D7. Página contenedora

`index.html` contiene metadatos, los iconos de `brand/`, la vista previa para redes (Open Graph y Twitter), `#surface` con `#back`, `#labels` y `#access`, `#error`, los enlaces del proyecto y `<script type="module" src="host.js">`.

- **Pie en HTML estático**: `ui` no crea enlaces.
- **CSS en línea breve**: el host se monta sobre ese DOM y necesita tamaño, posición y estilos de foco antes de que arranque Blood. Un archivo aparte no aporta nada. No contiene reglas de los controles de Blood.
- `data-height="auto"` toma el alto de CSS. `main` ocupa `100dvh` y `#surface`, todo `main`. Alto mínimo: 480 px, o 300 px desde 560 de ancho. Son consultas a la ventana y no a `main`, porque la barra de desplazamiento la estrecharía y la página se quedaría atrapada entre los dos mínimos.

- **Letra**: el host fija las familias del canvas, así que `index.html` declara OpenMono con los nombres `ui-monospace` y `SFMono-Regular`. Safari puede resolver `ui-monospace` por su cuenta y usar la del sistema, SF Mono: se acepta en el canvas, que le deja sitio (D8). El HTML usa un tercer nombre, `OpenMono`, que ningún navegador reserva.
- **Primer dibujo**: un canvas no se repinta cuando llega su letra. La letra se precarga y, si aun así tarda, un pseudoelemento de `main` cuyo alto es `(0.6em - 1ch) * 4` pasa a medir 0, `#surface` cambia de alto y el host repinta. Es CSS, sin lógica propia.
- **Texto para lectores de pantalla**: el host solo expone los controles. La página repite la presentación en HTML oculto a la vista; si cambia una, hay que cambiar la otra.

### D8. Identidad y composición

Contraste WCAG calculado:

| Par | Ratio | Uso |
|---|---|---|
| texto #F2F2F2 / fondo #0A0A0A | 17,68 | Texto destacado, foco, cursor |
| apagado #A2A2A2 / fondo | 7,76 | Texto normal |
| apagado / caja #151413 | 7,21 | Tecla de los botones, solo en presentación y galería |
| fondo / sello #E8324C | 4,71 | Texto negro sobre rojo |
| enlace #FF4258 / fondo | 5,82 | Enlaces del proyecto |
| sangre / caja | 3,77 | Triángulo del botón del vídeo |
| sangre #DC1F3A / fondo | 4,05 | Células y adornos, nunca con texto encima |
| vecina #BA1830 / fondo | 3,07 | Células secundarias de los ejemplos |
| mancha #3D0F17 / fondo | 1,21 | Solo decorativa |

Los tests comprueban los pares de texto en reposo, con el puntero encima y al pulsar.

- El cursor usa doble contorno, texto por fuera y fondo por dentro, para distinguirse sobre células vivas y muertas.
- La mancha ocupa el 60 % de su celda para no confundirse con una viva ni sin color. En los ejemplos, la protagonista lleva contorno.
- La velocidad elegida lleva subrayado grueso, además del estado accesible de opción seleccionada.
- **Logotipo**: `logo` guarda como datos el contorno de `brand/logo-dark.svg`, simplificado. El host solo dibuja trazos y rectángulos (recibe triángulos e imágenes, pero no los pinta) y solo suaviza los lados de los trazos: cada forma es un contorno de pluma redonda sobre un relleno que queda oculto bajo él. Cabe en un canvas. Los iconos se dibujan igual, solo con trazos.
- **Bordes rasgados**: trazos del color del fondo que muerden el bloque rojo, con una tabla fija de irregularidades. Con azar temblarían.
- **Letra**: OpenMono 400, a 13, 14, 17, 18 y 20 px a escala 1. Sin radios, sombras ni degradados.
- **Medida del texto**: Blood supone 0,54 em por carácter y OpenMono mide 0,6; el host recorta lo que no cabe. SF Mono ronda 0,618 (1266/2048; dato sin fuente publicada, por comprobar en un iPhone), así que se reservan 0,62. Cada texto lleva su ancho y `prose` parte los párrafos y coloca cada palabra por separado, con su puntuación. Un test recorre todas las pantallas y comprueba que nada se recorta.

**Escala**: textos, controles, márgenes y logotipo crecen juntos, `min(ancho / 1280, alto / 800)` tumbada y `min(ancho / 560, alto / 760)` de pie, entre 1 y 2. La malla no: gana celdas. `ui.web` no tiene escala de interfaz y el zoom de CSS emborronaría el canvas, así que la calcula `layout` y la aplican las piezas. Va en 1/64 porque `ui` guarda así el cuerpo de letra y, si lo redondeara, el texto no cabría en su caja.

Composiciones del juego, según la superficie:

| Composición | Cuándo | Reparto |
|---|---|---|
| Cuatro esquinas | ≥ 560 de ancho | La malla llena la ventana. Una caja a 14 px de cada esquina: logotipo, contadores, marcha e iconos |
| Filas | < 560 de ancho | Logotipo y contadores arriba, la malla en medio, iconos y marcha abajo |

El corte es el ancho en que las dos cajas de abajo aún no se tocan (552 px y un respiro). La altura no cuenta: a 300 px, el mínimo, las cajas de arriba y las de abajo siguen separadas, también con un ajuste abierto.

Al cargar un patrón se elige la primera medida, empezando por la actual, con la que cabe sin quedar bajo una caja; si no la hay, la primera con la que cabe.

**Enlaces**: ni `ui` ni el host de `ui.web` saben abrir una URL, así que son HTML real. `petri.layout.game_links` y `page_links` dan el sitio que cada pantalla deja libre: en el juego, bajo el logotipo y al final de los iconos; en las demás, al pie. La página distingue el juego por la presencia del control de la malla, y `index.html` repite en CSS sus medidas, cortes y escala, con consultas al tamaño de `main`. Si cambia uno, hay que cambiar el otro. Van fuera de `#surface`, y solo ellos reciben el puntero.

**Vídeo**: `ui.web` tampoco reproduce vídeo, así que es un `<video>` en un `<dialog>`. Se abre y se cierra sin código, con `command` y `closedby`, pero cerrarlo no lo calla. Se probó en Chrome, Firefox y WebKit a meterlo en `<object>`, `<embed>` e `<iframe>`, y ninguno lo para en los tres. Por eso está el único JavaScript propio: una línea que lo para y lo rebobina en el evento `close`, y que un test fija entera. Arranca solo al abrirse donde el navegador lo permite; `loading="lazy"` evita que se descargue o suene antes. "Ver vídeo" es un botón HTML sobre el que dibuja Blood, que no es un control: el nombre, el foco y el puntero son del primero. `petri.layout.video_link` da su sitio, medido desde el centro en la composición ancha, desde el pie en la alta y desde la cabecera en la baja, y un test comprueba que la presentación lo dibuja justo ahí. En la ancha depende del alto de los textos: si cambian, falla el test y hay que ajustar `WIDE_START_DROP` y el CSS. La página lo muestra solo si existe el botón que lleva al juego.

La presentación y la galería, con las medidas divididas por la escala:

| Composición | Cuándo | Presentación | Galería |
|---|---|---|---|
| Ancha | ≥ 980 x 692 | Dos columnas, todo a la vista | Lista y detalle lado a lado |
| Alta | ≥ 460 de alto | Pestañas, botones abajo | Lista; el detalle la sustituye |
| Baja | < 460 de alto | Pestañas y botones junto al título; el del vídeo, solo con icono | Igual, con dibujo y textos en dos columnas |

- **Lista**: tantas columnas como hagan falta para que quepa a lo alto. Si se estrechan, las piezas pierden primero la descripción y luego el dibujo.
- **Pestañas en vez de desplazamiento**: el host desplaza con la rueda y con Re Pág y Av Pág, pero no arrastrando el dedo.
- Todos los controles miden al menos 44 px de alto.

### Patrones

- 27 patrones en `pattern_catalogue.blood`: un dibujo de texto con categoría, qué hace, quién y cuándo, e historia. Los datos salen de Life Lexicon y Wikipedia, con redacción propia. Lo que las fuentes no aclaran se dice así ("hacia 1970", "autoría sin confirmar").
- `room` es la malla mínima en la que se comporta como dice. Los tests lo verifican justo en ese tamaño, en otros mayores y, para probar que es mínima, en otros menores: avance de las naves, periodo de los osciladores, disparos de los cañones y final de diehard.
- Las cifras que solo valen en un plano infinito empiezan por "sin límites", porque la malla se cierra sobre sí misma.
- El cañón de Gosper pide 38x25, donde dispara tres veces antes de estropearse. En la malla de 1280x800 (61x48) sus planeadores dan la vuelta y lo rompen entre las generaciones 180 y 210; la presentación lo dice así.
- El detalle no se anima: el movimiento se ve al cargarlo, y así no hace falta un control de pausa.
- Lo que no cabe en la malla actual la amplía a la primera medida en la que cabe. Si no cabe con ninguna, como Sir Robin en un móvil, el botón de cargar sale desactivado y el detalle dice qué pide.

### D9. Generación de `dist/`

Dos comandos, sin script:

```
blood build petri --emit cdylib --target wasm32-unknown-unknown -o build/surface.wasm
blood run petri.dist.main
```

- `dist` lee `package.lock`, localiza el hash de `ui.web` y copia desde `<caché>/<hash>/`: `abi.js`, `trap.js`, `host.js`, `window.js`, `render.js` y `editor.js`.
- No copia el sombreador `ui.wgsl`, para que el host dibuje siempre con Canvas 2D; el motivo está en `src/dist.blood`. Donde hay WebGPU, el host pide el archivo, recibe un 404, avisa en la consola con `Using Canvas 2D` y sigue.
- Caché: `BLOOD_PKG_CACHE` o, si falta, `~/.cache/blood/v1/pkgs`. Compilar en Windows nativo queda fuera; allí se usa WSL.
- Comprueba todas las entradas antes de tocar `dist/`, y después lo rehace entero.
- Copia también `index.html`, la letra de `fonts/`, el favicon, el icono táctil y la imagen social de `brand/`, y `THIRD-PARTY-NOTICES.md`, con la licencia OFL de la letra. Los paquetes de la caché no incluyen la licencia MIT, que debe acompañar a las copias.
- La lógica se prueba con `std.sys.MemFs`.

### D10. Publicación

- Se ejecuta con push a `master` y a mano. El trabajo `build` instala LLVM/`lld` y Blood 0.0.28 con el instalador oficial, ejecuta test, check, lint y D9, y sube `dist/`. El trabajo `deploy` depende de él.
- Permisos mínimos: `contents: read` en `build`; `pages: write` e `id-token: write` solo en `deploy`.

### D11. Pruebas

- Tests primero en cada módulo, con partición de equivalencia y valores límite. `app` se prueba con mensajes e inspeccionando los `Cmds`; `view`, con `ui.Window.headless`.
- La guía de Blood 0.0.28 no documenta mutación. En su lugar se aplican mutaciones manuales a los módulos puros y a `app`, y se anota el resultado en el commit o la PR.
- Lo que depende del host se verifica en un navegador real.

### Supuestos

- Paso en marcha también pausa.
- Aleatorio conserva la marcha o la pausa.
- Un trazo cancelado conserva lo ya pintado.
- El cursor envuelve en los bordes, igual que la malla.
- La interfaz está solo en español.
- El módulo no guarda nada: la presentación aparece en cada carga.
- Abrir la presentación o la galería pausa el juego, y al volver sigue en pausa.
- El workflow publica desde `master`.

## Risks / Trade-offs

- [Blood y `ui` son pre-alpha y pueden cambiar] → Versión fijada y `package.lock` versionado.
- [La malla mayor puede ir lenta en equipos modestos o en monitores muy grandes] → Un móvil no llega a tantas celdas, y siempre se puede bajar el ritmo o el número de celdas.
- [`touch-action: none` impide desplazar la página desde `#surface`] → No hace falta mientras quepa. En pantallas más bajas que el mínimo se permite el desplazamiento vertical, a costa de no dibujar en vertical con el dedo.
- [Sin autorrepetición, el cursor avanza una celda por pulsación] → Límite del host; se acepta.
- [Los atajos de una letra pueden chocar con lectores de pantalla o dictado (WCAG 2.1.4)] → Todo es accesible también con Tab y Enter/Espacio; no se añade un ajuste para desactivarlos.
- [Una pausa aislada del navegador baja la media de un tramo corto a 30 generaciones/s] → No se recuperan generaciones; el ritmo sigue igual después.
- [Al girar el móvil se pierde lo que ya no cabe] → Consecuencia de llenar siempre la zona; el centro del dibujo se conserva.
- [`dist` depende de la estructura interna de la caché] → Fallo explícito que nombra el archivo, y versión fijada.
- [El instalador se descarga de la red en cada publicación] → Fijar la versión; el instalador oficial comprueba el SHA-256.
- [Mensajes de error del host en inglés] → Se acompañan de un texto fijo en español en la página.

## Migration Plan

1. El propietario cumple el prerrequisito de Pages descrito en `proposal.md`.
2. Al integrar en `master`, el workflow publica el sitio.
3. Vuelta atrás: revertir el commit y dejar que se publique de nuevo, o repetir el despliegue de una ejecución anterior.

Sin el prerrequisito falla solo el despliegue; la aplicación se puede servir en local.
