# Proposal

## Why

Petri se pensó con ratón y teclado. En un móvil pequeño los controles de abajo quedan cortados (a 320x454 la página mide 480 de alto), al tocar se quedan etiquetas y botones encendidos, los iconos no dicen qué son y sin WebGPU la partida va a tirones. Una tableta de pie ve las pestañas de un móvil aunque le sobre sitio.

## What Changes

- Presentación, juego y galería caben sin desplazar la página desde 320x440 de pie y desde 560x232 tumbados.
- Tocar y levantar el dedo no deja etiquetas ni botones resaltados. Con ratón y teclado todo sigue igual.
- En las composiciones alta, baja y de tableta se dejan de ver las letras de atajo y la sección de teclas, y los iconos del juego llevan su nombre debajo donde cabe. Los atajos siguen funcionando.
- Tableta de pie: la presentación enseña todas sus secciones a la vez, sin pestañas.
- Galería: todos los dibujos de la lista se distinguen y la historia de cada patrón se lee entera en cualquier tamaño.
- Si el navegador pierde los gráficos, el aviso lo dice en español y ofrece "Volver a cargar".
- Menos trazos por fotograma, para acercar Canvas 2D a 30 fotogramas por segundo en un móvil modesto.
- Icono de LinkedIn junto al de GitHub en todas las pantallas, y los enlaces del proyecto en otra pestaña, para no perder el dibujo.

Fuera de alcance: contenidos y patrones nuevos, aplicación instalable, JavaScript propio, salvo la línea que calla el vídeo al cerrarlo, y cambios en el host oficial.

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

- `web-interface`: tamaños mínimos, composición de tableta, qué se ve sin ratón, restos del toque, aviso de fallo, enlaces y fluidez sin WebGPU.
- `simulation-controls`: dónde se ven los atajos y legibilidad de la galería.

## Impact

- **Código**: `layout`, `surface`, `intro`, `view`, `widgets`, `gallery`, `logo` e `ink`, con sus tests, y el HTML y CSS de `index.html`.
- **Dependencias**: ninguna nueva. El host se sigue copiando sin modificar.
- **Accesibilidad**: cambia un nombre accesible, el del icono de ayuda, para que contenga el texto que se ve.
- **Orden**: los deltas modifican requisitos de `add-game-of-life`, que debe archivarse antes que este cambio.
