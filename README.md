# Petri

El [Juego de la Vida](https://es.wikipedia.org/wiki/Juego_de_la_vida) de Conway para el navegador, escrito en [Blood](https://blood-lang.org/) y compilado a WebAssembly.

Todo el código propio es Blood. La página solo añade un `index.html` sin lógica y el código que Blood ofrece para dibujar en el navegador. Es un proyecto no oficial, sin afiliación con Anomaly.

## Uso

Dibuja o borra celdas con el ratón o el dedo y pulsa Reproducir. La malla se cierra sobre sí misma: lo que sale por un borde entra por el opuesto. Su tamaño se elige al abrir la página y no cambia al redimensionar la ventana; recarga para obtener otro.

| Tecla | Acción |
|---|---|
| P | Reproducir o pausar |
| N | Avanzar un paso y pausar |
| C | Limpiar |
| R | Rellenar al azar |
| Z / X | Más lento / más rápido (2, 5, 10, 20 o 30 generaciones por segundo) |
| W A S D | Mover el cursor |
| E | Cambiar la celda del cursor |
| Tab, Enter, Espacio | Recorrer y activar los controles; en la malla, cambian la celda del cursor |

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

`dist/` incluye archivos de Blood con licencia MIT. Consulta [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
