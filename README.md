# Petri

El [Juego de la Vida](https://es.wikipedia.org/wiki/Juego_de_la_vida) de Conway para el navegador, escrito en [Blood](https://blood-lang.org/) y compilado a WebAssembly.

El juego es Blood al 100%: lógica, dibujo, controles y tests. La página añade un `index.html` y el código que Blood ofrece para dibujar en el navegador. Hay una sola excepción: una línea de JavaScript en `index.html` que para y rebobina el vídeo al cerrar su ventana, porque sin ella seguiría sonando. Es un proyecto no oficial, sin afiliación con Anomaly.

![Petri en marcha: la malla de celdas rojas llena la ventana, con el logotipo, los contadores y los controles en las cuatro esquinas](docs/petri.png)

## Uso

Al abrir, una presentación explica qué es, las reglas y cómo se juega. Se vuelve a ella con "¿qué es esto?". "Ver vídeo" abre sobre la página un vídeo de 43 segundos con las cuatro reglas: `video/petri.mp4`, un archivo ya exportado que se publica tal cual y no se descarga hasta entonces. Se cierra con Cerrar, con Escape o tocando fuera. Necesita un navegador reciente; en uno antiguo ese botón no hace nada, pero el juego funciona igual.

Dibuja o borra celdas con el ratón o el dedo y pulsa Reproducir. La malla se cierra sobre sí misma: lo que sale por un borde entra por el opuesto.

Los controles están en las esquinas. En móviles y tabletas cada icono lleva su nombre debajo, si caben los seis; con ratón o con Tab se ven su nombre y su tecla. Tamaño y velocidad se abren sobre su icono.

Con tamaño eliges cuántas celdas hay, desde 8 por lado hasta 200 columnas por 128 filas; la malla siempre llena la ventana. El dibujo se queda en el centro y sigue en marcha si lo estaba. La interfaz se adapta a cualquier pantalla, del móvil al monitor grande. Al redimensionar la ventana o girar el móvil pasa lo mismo: solo se pierde lo que ya no cabe. Con celdas muy pequeñas se dibujan solo las vivas, sin retícula ni manchas.

| Tecla | Acción |
|---|---|
| P | Reproducir o pausar |
| N | Avanzar un paso y pausar |
| C | Limpiar |
| R | Rellenar al azar |
| G | Abrir o cerrar la galería de patrones |
| I | Abrir la presentación, que también lista las teclas en pantallas anchas |
| E, en la presentación | Empezar o volver al juego |
| L, en la galería | Cargar el patrón elegido |
| Escape | Volver un nivel |
| Z / X | Más lento / más rápido (2, 5, 10, 20 o 30 generaciones por segundo) |
| V / B | Menos / más celdas |
| W A S D | Mover el cursor |
| E | Cambiar la celda del cursor |
| Tab, Enter, Espacio | Recorrer y activar los controles; en la malla, cambian la celda del cursor |

La galería tiene 27 patrones en cuatro pestañas: naves, osciladores, cañones y longevos. Al elegir uno ves su dibujo, qué hace, quién lo encontró y cuándo, y su historia. Cargarlo vacía la malla y lo deja centrado y en pausa. Si necesita más celdas, la malla cambia sola a un tamaño en el que cabe, a ser posible sin quedar bajo los controles; el más grande, Sir Robin, no cabe en todos los móviles. Los datos salen de [Life Lexicon](https://conwaylife.com/ref/lexicon/lex.htm) y de Wikipedia.

Junto al contador de generaciones está la población: cuántas celdas vivas hay. Las manchas oscuras son las que acaban de morir.

## Desarrollo

Hace falta Linux o macOS (en Windows, WSL) y:

- Blood 0.0.28, la versión que fija `package.blood`. El [instalador oficial](https://github.com/anomalyco/blood#readme) admite `--version 0.0.28`.
- Clang 16 o posterior y `wasm-ld`. En Ubuntu: `sudo apt install clang lld`.

Comprobar:

```sh
blood test
blood check
blood lint
```

Generar el sitio en `dist/`:

```sh
blood build petri --emit cdylib --target wasm32-unknown-unknown -o build/surface.wasm
blood run petri.dist.main
```

Verlo en <http://localhost:8000>, con cualquier servidor de archivos estáticos:

```sh
python3 -m http.server --directory dist
```

En un navegador con WebGPU, la consola muestra un 404 de `ui.wgsl` y el aviso `Using Canvas 2D` del código de Blood. Es lo previsto: ese archivo no se publica para que Petri se dibuje siempre con Canvas 2D. El motivo está en `src/dist.blood`.

## Publicación

`.github/workflows/pages.yml` prueba, compila y publica en GitHub Pages con cada push a `master`, o a mano desde la pestaña Actions. Antes, una sola vez:

1. El repositorio debe ser público, o la cuenta tener un plan con Pages en repositorios privados.
2. En Settings → Pages, elige "GitHub Actions" como origen.

## Licencias de terceros

`dist/` incluye archivos de Blood con licencia MIT y la letra OpenMono con licencia SIL OFL 1.1. Consulta [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
