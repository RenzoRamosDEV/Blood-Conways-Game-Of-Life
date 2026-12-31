# Design

## Context

Motivación en `proposal.md`; comportamiento en `specs/`. El repositorio no tiene código todavía.

Hechos comprobados con Blood 0.0.28:

- Un paquete externo con `ui` y `ui.web` compila a `wasm32-unknown-unknown` como `cdylib` (unos 860 KB, sin imports de WebAssembly).
- El host de `ui.web` arranca solo si existe `#surface`, carga sus recursos con rutas relativas, usa WebGPU con respaldo en Canvas 2D y proyecta los controles como botones HTML reales.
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
package.blood  package.lock  index.html  THIRD-PARTY-NOTICES.md
src/  grid     Dim, Grid, lectura y escritura de celdas    puro
      life     step, vecinas toroidales                    puro
      stroke   línea de celdas entre dos puntos            puro
      random   randomize(ancho, alto, semilla), densidad   puro
      app      Model, Msg, on                              ui.Cmds
      layout   dimensiones de malla y tamaño de celda      puro
      theme    paleta y estilos                            ui
      view     draw                                        ui
      surface  exports WebAssembly                         ui.web
      dist     main que genera dist/                       std.sys.Fs
```

Cada módulo tiene su `*_tests.blood` al lado. Dependencias: `surface -> view -> app -> {life, stroke, random} -> grid`; `view` usa además `theme` y `layout`. `dist` es independiente.

- **Por qué un solo paquete**: es la forma ya comprobada y evita un workspace. Los efectos de `dist` quedan visibles en sus firmas (`needs`).
- **Alternativa**: miembro `dist` separado con capacidades propias. Solo se adopta si `main` y los exports no pueden convivir en un paquete; la tarea 1.1 lo comprueba.

### D3. Malla y paso

- `type Dim = u64 where self >= 1`; las entradas externas pasan por `Dim.check`.
- `Grid` guarda `w`, `h` y un vector de celdas por filas. `step` crea otra malla.
- Se cuentan ocho posiciones con módulo, sin deduplicar. Así 1x1 y 1xN siguen la misma regla sin casos especiales.

### D4. Estado y temporizador

`Model`: malla, generación, `running`, `epoch`, velocidad, cursor, trazo activo (`modo`, última celda), hora del evento en curso y hora prevista del avance.

- `on` programa `Tick(epoch)` con `cmds.after`, un periodo (1/velocidad) después de la hora prevista del avance anterior. Contar desde la hora real acumula el retraso con que el navegador atiende cada temporizador: medido, 30 generaciones/s se quedaban en 23, igual con 18x17 que con 96x64. Reproducir, pausar, limpiar, paso y cambio de velocidad incrementan `epoch`. Un `Tick` con otra época, o en pausa, se descarta sin reprogramar.
- Solo un `Tick` válido programa el siguiente. Si el retraso llega a un periodo se vuelve a contar desde ahora: no se recuperan generaciones perdidas, y una pestaña oculta avanza más despacio.
- Aleatorio no cambia la época, porque conserva el avance ya programado.
- **Alternativa**: cancelar temporizadores. `ui.Cmds` no lo ofrece; la época da el mismo resultado.

**Semilla**: el módulo no importa reloj ni azar. `surface` copia al modelo el `now_ns` que recibe `step_surface` y aleatorio lo pasa a `std.rand.seeded`. `randomize` sigue siendo pura. No se escribe un generador propio. Densidad: `RANDOM_DENSITY_PERCENT = 30`.

### D5. Tamaño y dibujo de la malla

- Al abrir: `columnas = clamp(ancho_zona / 16, 8, 96)` y `filas = clamp(alto_zona / 16, 8, 64)`, con 16 px de celda objetivo.
- Al dibujar: `celda = min(ancho_zona / columnas, alto_zona / filas)`; la malla se centra.
- Un canvas para las líneas: como mucho 97 + 65 = 162 trazos.
- Un canvas por fila para las células, con un trazo por tramo contiguo de vivas: como mucho 48 por fila.
- **Alternativas**: un nodo por celda (hasta 6144 nodos) o un solo canvas (supera los 256 trazos).
- La tarea 2.5 comprueba que `Rec.dropped` es 0 en el peor caso, un tablero de ajedrez de 96x64.
- Patrón inicial: R-pentominó centrado. Cabe en la malla mínima y evoluciona durante muchas generaciones.

### D6. Puntero y teclado

- La malla es un único nodo con `on_drag` y `on_click`. `on_drag` pinta; soltar un arrastre suprime el clic, así que `on_click` queda para Enter/Espacio y conmuta la celda del cursor.
- Las coordenadas se convierten con `DragEvent.rect` a celdas con signo. La línea (Bresenham) se calcula sin recortar y se descartan las celdas externas: recortar los extremos pintaría el borde.
- `#surface` usa `touch-action: none` para que el navegador no convierta el trazo en desplazamiento.

| Tecla | Acción | Tecla | Acción |
|---|---|---|---|
| P | Reproducir / pausar | Z / X | Velocidad menor / mayor |
| N | Paso | W A S D | Mover cursor |
| C | Limpiar | E | Conmutar celda |
| R | Aleatorio | Enter / Espacio | Activar el control enfocado |

`data-capture-scroll="true"` permite los atajos sin foco previo. Se registran minúsculas y mayúsculas. El nombre accesible de la malla incluye el cursor; durante la marcha omite si la celda está viva y nunca es una región activa.

### D7. Página contenedora

`index.html` contiene metadatos, `#surface` con `#back`, `#labels` y `#access`, `#error`, el pie y `<script type="module" src="host.js">`.

- **Pie en HTML estático**: `ui` no crea enlaces.
- **CSS en línea breve**: el host se monta sobre ese DOM y necesita tamaño, posición y estilos de foco antes de que arranque Blood. Un archivo aparte no aporta nada. No contiene reglas de los controles de Blood.
- `data-height="auto"` toma el alto de CSS. La página usa `100dvh` repartidos entre `#surface` (`1fr`) y el pie (`auto`). Alto mínimo de `#surface`: 420 px apilado y 260 px en dos columnas, para que 568x320 quepa sin desplazar la página. Los límites se miden sobre el ancho de `#surface`, y 540 px deja margen para la barra de desplazamiento.

### D8. Identidad y composición

Contraste WCAG calculado:

| Par | Ratio | Uso |
|---|---|---|
| texto #E6EFEA / fondo #10161A | 15,54 | Pie, foco |
| texto / panel #1A2429 | 13,48 | Contador, etiquetas, foco |
| texto / línea #33434A | 8,76 | Botones |
| acento #8FE3B0 / fondo | 11,97 | Células; texto fondo sobre acento |
| acento / panel | 10,38 | Botón principal, velocidad elegida |
| acento / línea | 6,75 | Velocidad elegida frente a las demás |
| línea / fondo | 1,77 | Solo retícula decorativa |
| línea / panel | 1,54 | Solo relleno y separadores |
| texto / acento | 1,30 | Prohibido como única distinción |

- El cursor usa doble contorno, texto por fuera y fondo por dentro, para distinguirse sobre células vivas y muertas.
- El anillo de foco se separa 2 px del control para no quedar junto al acento.
- La velocidad elegida lleva además el estado accesible de opción seleccionada.
- Tipografía: `system-ui` en 20 px semibold (título) y 14 px (controles); `ui.FACE_TABULAR_MONO` en 20 px (contador) y 14 px (velocidades). Radio de 6 px, sin sombras ni degradados.

Escritorio, desde 540 px (panel de 240 px):

```
+----------------------+--------------------------------------+
| Petri                |  . . . . . . . . . . . . . . . . . . |
| Generación      0042 |  . . . . . # # . . . . . . . . . . . |
| [ Reproducir  P ]    |  . . . . # # . . . . . . . . . . . . |
| [ Paso N ]           |  . . . . . # . . . . . . . . . . . . |
| [ 2 | 5 |10 |20 |30 ]|  . . . . . . . . . . . . . . . . . . |
| [Limpiar][Aleatorio] |  . . . . . . . . . . . . . . . . . . |
| WASD mover, E editar |  . . . . . . . . . . . . . . . . . . |
+----------------------+--------------------------------------+
| Hecho 100% con Blood · Proyecto no oficial... · GitHub      |
+-------------------------------------------------------------+
```

En dos columnas con poca altura, Reproducir y Paso comparten fila y se omite la ayuda de teclado, para caber en 260 px. La ayuda completa está en los nombres de los controles y en el README.

Móvil, por debajo de 540 px:

```
+------------------------------+
| Petri                   0042 |
| . . . . . . . . . . . . . .  |
| . . . . . # # . . . . . . .  |
| . . . . # # . . . . . . . .  |
| . . . . . # . . . . . . . .  |
| [ Reproducir ] [   Paso    ] |
| [ 2 | 5 | 10 | 20 | 30 ]     |
| [  Limpiar   ] [ Aleatorio ] |
+------------------------------+
| Hecho 100% con Blood         |
| Proyecto no oficial...       |
| GitHub                       |
+------------------------------+
```

Con 320 px y 12 px de margen quedan 296 px: cada velocidad ocupa unos 59 px de ancho y todos los controles miden 44 px de alto. En el panel de 240 px cada velocidad ocupa unos 41 px.

### D9. Generación de `dist/`

Dos comandos, sin script:

```
blood build petri --emit cdylib --target wasm32-unknown-unknown -o build/surface.wasm
blood run petri.dist.main
```

- `dist` lee `package.lock`, localiza los hashes de `ui` y `ui.web` y copia desde `<caché>/<hash>/`: `abi.js`, `trap.js`, `host.js`, `window.js`, `render.js`, `editor.js` y `linux/shaders.wgsl.inc` como `ui.wgsl`.
- Caché: `BLOOD_PKG_CACHE` o, si falta, `~/.cache/blood/v1/pkgs`. Compilar en Windows nativo queda fuera; allí se usa WSL.
- Comprueba todas las entradas antes de tocar `dist/`, y después lo rehace entero.
- Copia también `index.html` y `THIRD-PARTY-NOTICES.md`. Los paquetes de la caché no incluyen la licencia MIT, que debe acompañar a las copias.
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
- El workflow publica desde `master`.

## Risks / Trade-offs

- [Blood y `ui` son pre-alpha y pueden cambiar] → Versión fijada y `package.lock` versionado.
- [30 generaciones/s con 96x64 puede ir lento en móviles o con Canvas 2D] → Medir en la tarea 2.10; si no llega, bajar los máximos de D5.
- [`touch-action: none` impide desplazar la página desde `#surface`] → El pie queda siempre visible en parte y permite desplazarla; comprobar en 568x320.
- [Sin autorrepetición, el cursor avanza una celda por pulsación] → Límite del host; se acepta.
- [Los atajos de una letra pueden chocar con lectores de pantalla o dictado (WCAG 2.1.4)] → Todo es accesible también con Tab y Enter/Espacio; no se añade un ajuste para desactivarlos.
- [Tras girar el móvil las celdas pueden quedar pequeñas] → Consecuencia de conservar la malla; recargar elige otra.
- [`dist` depende de la estructura interna de la caché] → Fallo explícito que nombra el archivo, y versión fijada.
- [El instalador se descarga de la red en cada publicación] → Fijar la versión; el instalador oficial comprueba el SHA-256.
- [Mensajes de error del host en inglés] → Se acompañan de un texto fijo en español en la página.

## Migration Plan

1. El propietario cumple el prerrequisito de Pages descrito en `proposal.md`.
2. Al integrar en `master`, el workflow publica el sitio.
3. Vuelta atrás: revertir el commit y dejar que se publique de nuevo, o repetir el despliegue de una ejecución anterior.

Sin el prerrequisito falla solo el despliegue; la aplicación se puede servir en local.
