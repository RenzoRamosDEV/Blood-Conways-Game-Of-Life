# Proposal

## Why

Blood es un lenguaje pre-alpha y faltan ejemplos pequeños que enseñen una aplicación web completa escrita con él. "Petri", un Juego de la Vida de Conway para navegador, lo demuestra de extremo a extremo: lógica, estado, render, interfaz, tests y empaquetado en Blood, compilados a WebAssembly y publicables como sitio estático.

## What Changes

- Núcleo puro: malla toroidal de tamaño configurable, paso de generación, trazos sin huecos y relleno aleatorio determinista.
- Aplicación web "Petri": reproducir/pausar, avanzar un paso, cinco velocidades, limpiar, aleatorio, contador de generaciones y pintado con ratón, dedo o teclado.
- Interfaz adaptable desde 320 px, accesible por teclado, con identidad visual propia.
- Programa Blood que genera el sitio estático en `dist/`.
- Workflow de GitHub Pages con Blood 0.0.28 fijado, y README.

Fuera de alcance: patrones guardados, compartir por URL, sonido, temas, zoom, y publicar o cambiar ajustes del repositorio en GitHub.

## Capabilities

### New Capabilities

- `life-simulation`: malla toroidal, reglas de evolución y relleno aleatorio reproducible.
- `simulation-controls`: marcha, velocidad, contador, limpieza, relleno y edición de celdas con puntero o teclado.
- `web-interface`: presentación, adaptación a pantalla, accesibilidad, identidad y pie.
- `static-distribution`: restricciones del código propio, generación de `dist/`, publicación y documentación.

### Modified Capabilities

Ninguna.

## Impact

- **Código**: proyecto nuevo; no hay código previo que migrar.
- **Dependencias**: `std` y los paquetes oficiales `ui` y `ui.web` de Blood 0.0.28. `ui` exige conceder `allow_ffi` y un callback.
- **Herramientas**: Clang con soporte `wasm32` y `wasm-ld` para compilar.
- **Terceros**: `dist/` incluye el host JS/WGSL oficial (licencia MIT), que no se versiona; su aviso de licencia debe acompañarlo.
- **Prerrequisito externo**: el repositorio es privado. Para desplegar, el propietario debe hacerlo público o tener un plan con Pages privado, y elegir "GitHub Actions" como origen de Pages. Este cambio no toca esos ajustes.
