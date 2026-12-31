# Petri

El [Juego de la Vida](https://es.wikipedia.org/wiki/Juego_de_la_vida) de Conway para el navegador, escrito en [Blood](https://blood-lang.org/) y compilado a WebAssembly.

Todo el código propio es Blood. La página solo añade un `index.html` sin lógica y el código que Blood ofrece para dibujar en el navegador. Es un proyecto no oficial, sin afiliación con Anomaly.

![Petri en marcha: a la izquierda el panel con el logotipo y los controles, a la derecha la malla con celdas rojas](docs/petri.png)

## Uso

Al abrir, una presentación explica qué es, las reglas y cómo se juega. Se vuelve a ella con "¿qué es esto?".

Dibuja o borra celdas con el ratón o el dedo y pulsa Reproducir. La malla se cierra sobre sí misma: lo que sale por un borde entra por el opuesto. Su tamaño se elige al abrir la página y no cambia al redimensionar la ventana; recarga para obtener otro.

| Tecla | Acción |
|---|---|
| P | Reproducir o pausar |
| N | Avanzar un paso y pausar |
| C | Limpiar |
| R | Rellenar al azar |
| G | Abrir o cerrar la galería de patrones |
| I | Abrir la presentación |
| E, en la presentación | Empezar o volver al juego |
| Escape | Volver al juego |
| Z / X | Más lento / más rápido (2, 5, 10, 20 o 30 generaciones por segundo) |
| W A S D | Mover el cursor |
| E | Cambiar la celda del cursor |
| Tab, Enter, Espacio | Recorrer y activar los controles; en la malla, cambian la celda del cursor |

La galería ofrece siete patrones clásicos: planeador, nave ligera, púlsar, pentadecatlón, r-pentominó, bellota y cañón de Gosper. Elegir uno vacía la malla y lo deja centrado y en pausa. Los que no caben salen desactivados con el tamaño que piden.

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

## Publicación

`.github/workflows/pages.yml` prueba, compila y publica en GitHub Pages con cada push a `master`, o a mano desde la pestaña Actions. Antes, una sola vez:

1. El repositorio debe ser público, o la cuenta tener un plan con Pages en repositorios privados.
2. En Settings → Pages, elige "GitHub Actions" como origen.

## Licencias de terceros

`dist/` incluye archivos de Blood con licencia MIT y la letra OpenMono con licencia SIL OFL 1.1. Consulta [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
