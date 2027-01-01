# Tasks

Reglas para las tres fases:

- Escribir el test, verlo fallar, implementar y refactorizar.
- Las fases van en orden. No se empieza una sin superar la puerta de la anterior: `blood test`, `blood check` y `blood lint` sin errores ni avisos.
- Commits atómicos con Conventional Commits, uno por tarea o grupo coherente.
- Antes de cada commit, `git diff --cached --name-only` no debe listar archivos `.js`, `.ts`, `.mjs`, `.rs`, `.go`, `.c`, `.h`, `.wgsl`, `.sh`, `.ps1`, `package.json`, `dist/` ni `build/`, ni archivos ajenos a la tarea.

## 1. Fase 1: núcleo puro

- [x] 1.1 Crear `package.blood` (Blood 0.0.28 fijado con `blood toolchain use`, dependencias y exports de D1), `package.lock` e ignorar `dist/`, `build/` y `.blood/`. Verificar con un export y un `main` mínimos que ambos conviven en el paquete: `blood check`, el build a WebAssembly y `blood run` terminan bien. Si no conviven, aplicar la alternativa de D2 y actualizar `design.md`
- [x] 1.2 Implementar `grid` (`Dim`, creación, lectura, escritura) a partir de tests que fallan: dimensiones 0, 1 y rectangulares. Verificar que pasan
- [x] 1.3 Implementar `life.step` a partir de tests que fallan: recuentos de 0 a 8, bloque, blinker, glider, envoltura en bordes y esquinas, 1x1, una fila y pureza. Verificar que pasan
- [x] 1.4 Implementar `stroke` a partir de tests que fallan: un punto, horizontal, vertical, diagonal, pendientes en los ocho octantes y extremos fuera de la malla. Verificar que cada camino es contiguo e incluye ambos extremos
- [x] 1.5 Implementar `random.randomize` con `std.rand.seeded` y la densidad con nombre, a partir de tests que fallan: misma semilla, semillas distintas y tolerancia de densidad. Verificar que pasan
- [x] 1.6 Aplicar mutaciones manuales a los cuatro módulos (umbrales 2 y 3, módulo del borde, comparaciones, signo de los incrementos). Verificar que algún test falla con cada una, o justificar las que sobrevivan
- [x] 1.7 Puerta de la fase 1: `blood test`, `blood check` y `blood lint` limpios, y ningún módulo del núcleo depende de `ui`

## 2. Fase 2: aplicación web

- [x] 2.1 Implementar en `app` el estado inicial, reproducir/pausar, `Tick` con época, paso y velocidades, a partir de tests que fallan. Verificar que tras pausar y reanudar, o cambiar de velocidad, solo un `Tick` tiene efecto, y que con movimiento reducido se empieza en 2
- [x] 2.2 Añadir limpiar, aleatorio y contador a partir de tests que fallan. Verificar los escenarios en marcha y en pausa, con semilla fija
- [x] 2.3 Añadir trazos (`Start`, `Move`, `End`, `Cancel`) y cursor de celda a partir de tests que fallan. Verificar modo fijado por la primera celda, ausencia de huecos, salida y reentrada, cancelación y contador intacto
- [x] 2.4 Implementar `layout` a partir de tests que fallan: 1280x800, 320x568, 568x320, tamaños extremos y redimensión. Verificar que las dimensiones respetan los límites, la malla cabe y las celdas son cuadradas
- [x] 2.5 Implementar `theme` y el dibujo de la malla en `view`. Verificar con `ui.Window.headless` que un ajedrez de 96x64 no descarta trazos y que el cursor se dibuja con doble contorno
- [x] 2.6 Añadir controles, contador, atajos y nombres accesibles, en las dos composiciones de D8. Verificar con tests sin ventana el orden de foco, los nombres, la velocidad seleccionada, el alto mínimo de 44 px y los atajos en minúscula y mayúscula
- [x] 2.7 Conectar puntero y activación de la malla. Verificar con tests sin ventana que una pulsación conmuta una sola vez y que Enter y Espacio conmutan la celda del cursor
- [x] 2.8 Implementar los exports de `surface`, con dimensiones iniciales y semilla desde `now_ns`. Verificar que el build a WebAssembly termina y el módulo tiene todos los exports de `ui.web` y ningún import
- [x] 2.9 Crear `index.html` con el contenedor, el aviso de error y el pie. Verificar textos y destinos exactos, rutas relativas y ausencia de JavaScript en línea
- [x] 2.10 Probar en un navegador real con una carpeta temporal fuera del repositorio: arranque, pintado, atajos y 30 generaciones/s con la malla máxima. Verificar que el contador sube entre 27 y 30 por segundo en escritorio; si no, bajar los máximos de D5
- [x] 2.11 Aplicar mutaciones manuales a `app` y `layout` (época, contador, modo del trazo, límites). Verificar que algún test falla con cada una, o justificar las que sobrevivan
- [x] 2.12 Puerta de la fase 2: `blood test`, `blood check` y `blood lint` limpios

## 3. Fase 3: distribución y entrega

- [x] 3.1 Implementar `dist` a partir de tests con `std.sys.MemFs` que fallan: generación completa, archivo que falta, `BLOOD_PKG_CACHE`, lockfile sin `ui` y restos de una ejecución anterior. Verificar que los errores nombran el archivo y no tocan el `dist/` previo
- [x] 3.2 Añadir `THIRD-PARTY-NOTICES.md` con la licencia MIT de los archivos del host. Verificar que los comandos de D9 generan un `dist/` real que lo incluye junto a todos los archivos previstos
- [x] 3.3 Crear el workflow de Pages según D10. Verificar que el YAML es válido, que `deploy` depende de `build` y que los permisos son los mínimos
- [x] 3.4 Escribir el README: qué es, requisitos, compilar, probar, servir en local, desplegar (con el prerrequisito de Pages), atajos y versión del compilador. Verificar ejecutando sus comandos en una copia limpia
- [x] 3.5 Puerta de la fase 3: `blood test`, `blood check` y `blood lint` limpios. Verificar con `git ls-files` que la aplicación no versiona código en otros lenguajes ni `dist/`
- [x] 3.6 Verificar `dist/` en un navegador real, servido bajo `/Blood-Conways-Game-Of-Life/` y sin errores de consola ni de red: todos los controles, pintado con ratón y táctil, recorrido completo con teclado, foco visible, movimiento reducido, redimensión, 1280x800, 320x568 y 568x320 sin desplazamiento horizontal, y aviso de error si falta el módulo

## 4. Fase 4: identidad, presentación y patrones

- [x] 4.1 Añadir las manchas a partir de tests que fallan. Verificar que duran una generación y que limpiar, rellenar y pintar no dejan ninguna antigua
- [x] 4.2 Incluir OpenMono en `dist/` con su licencia, a partir de tests que fallan
- [x] 4.3 Vestir el juego según D8 a partir de tests que fallan. Verificar AA en reposo, con el puntero y al pulsar, y que ningún texto se recorta en ninguna composición
- [x] 4.4 Adaptar `index.html` y la primera pintura con la letra. Verificar en un navegador real con la letra retrasada
- [x] 4.5 Añadir la presentación a partir de tests que fallan. Verificar transiciones, aislamiento de atajos, foco, y que los cuatro ejemplos coinciden con `life.step`
- [x] 4.6 Añadir la galería de patrones y la población a partir de tests que fallan. Verificar el comportamiento de cada patrón en su malla mínima y que lo que no cabe no se carga
- [x] 4.7 Repetir la verificación en un navegador real: 1280x800, 320x568 y 568x320 sin desplazamiento, táctil, teclado, movimiento reducido, aviso de error, sin errores de consola, y 30 generaciones/s con 96x64
- [x] 4.8 Actualizar README, con una captura, y estos documentos. Verificar con `openspec validate --strict`
- [x] 4.9 Incluir en `dist/` los iconos y la imagen social, a partir de tests que fallan, y enlazarlos en `index.html`. Verificar que el servidor los entrega
- [x] 4.10 Sustituir el título de celdas por el logotipo, a partir de tests que fallan. Verificar que cabe en un canvas, que no se aprieta con lo que tiene al lado, y su parecido con el original en un navegador real
- [x] 4.11 Dejar elegir el tamaño de la malla, a partir de tests que fallan. Verificar límites, que crecer y volver no pierde celdas, que las celdas pequeñas se ven sin retícula ni manchas, y 30 generaciones/s con la malla mayor
- [x] 4.12 Adaptar todas las pantallas y el pie a cualquier ventana, a partir de tests que fallan. Verificar de 320x568 a 2560x1440, al redimensionar y girar en plena partida, y con el navegador ampliado al 200%
- [x] 4.13 Ordenar los controles por grupos y llevar los enlaces del proyecto al pie del panel, a partir de tests que fallan. Verificar que CSS y `layout` coinciden a cada lado de cada corte, a escala 1 y 2, y al redimensionar
- [x] 4.14 Ampliar la galería a 27 patrones con categorías, detalle, autor e historia, a partir de tests que fallan. Verificar el comportamiento de cada uno en su malla mínima y que lista y detalle caben en todas las pantallas
- [x] 4.15 Sustituir el panel por cuatro cajas en las esquinas, con iconos, etiquetas y ajustes desplegables, a partir de tests que fallan. Verificar con ratón, dedo y teclado que nada se solapa a cada lado del corte, que el cursor no se pierde bajo una caja y que la velocidad no baja
- [x] 4.16 Poner "Ver vídeo" junto al botón de empezar e incluir el vídeo en `dist/`, a partir de tests que fallan. Verificar que el enlace coincide con el botón dibujado a cada lado de cada corte, que no está en el juego ni en la galería, y que el vídeo se abre y se reproduce
- [x] 4.17 Abrir el vídeo en un modal sobre la página, con una sola línea de JavaScript propio que lo calla al cerrarlo. Verificar en Chrome, Firefox y WebKit que calla y vuelve al principio con Cerrar, Escape y al tocar fuera, que no se descarga antes de abrirlo, que teclas y toques no llegan a Petri y que cabe entero a 320x454, 390x664, 750x342, 820x1106 y 1280x800

## Workflow follow-up

- El propietario habilita Pages (origen "GitHub Actions") y hace público el repositorio o usa un plan compatible.
- Tras integrar en `master`, comprobar la URL publicada.
