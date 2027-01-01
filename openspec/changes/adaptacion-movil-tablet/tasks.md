# Tasks

Cada tarea de código empieza por sus tests en rojo y acaba con `blood test`, `check` y `lint` en verde. Las mutaciones manuales se aplican solo a lo cambiado.

## 1. Toque

- [x] 1.1 Distinguir el dedo en `step_surface` (D7). Verificar en `surface_tests` que bajar y levantar sin movimiento previo, también si el dedo tiembla, no deja foco, resaltado ni etiqueta; que con movimiento previo todo queda como hoy; y que Tab después de un toque muestra foco y etiqueta
- [x] 1.2 Pasar las reglas `:hover` de los enlaces a `@media (hover: hover)`. Verificar en `dist_tests` que no queda ninguna fuera y que las de foco sí lo están
- [x] 1.3 Evitar que el toque que cambia de pantalla abra el enlace que queda debajo (D7). Verificar en `dist_tests` la espera y, en Chrome, cinco puntos de cada botón que cambia de pantalla

## 2. Geometría

- [x] 2.1 Cambiar mínimos, corte de la baja y referencia de escala (D2) en `layout` y CSS, y actualizar los tests que fijan 760, 480 y 300. Verificar escala y composición a cada lado de 439/440, 459/460, 559/560 y 231/232, y en las 13 ventanas de la especificación
- [x] 2.2 Añadir la composición `Full` a `page_arrangement`, `tall_width` y `video_link`, con su CSS (D3). Verificar 744x1059, 800x1208 y 820x1106, los cortes 619/620 y 899/900, y que 1280x800 sigue ancha
- [x] 2.3 Repartir ocho sitios en `icon_spot` y la caja de iconos, y encoger la de marcha (D5). Verificar en 320, 359, 360, 363, 364, 371, 372, 559, 560, 568, 609 y 610 que los sitios no se pisan, llenan su caja y respetan 44, o 38 por debajo de 364
- [x] 2.4 Añadir `profile` a los enlaces del juego y de las páginas. Verificar que no toca a los demás en ninguna ventana de la especificación

## 3. LinkedIn y aviso

- [x] 3.1 Poner el enlace de LinkedIn con su icono, etiqueta y foco (D5, D6). Verificar en `dist_tests` destino, nombre, otra pestaña, orden, medidas iguales a las de `layout` y ausencia de descargas
- [x] 3.2 Cambiar el aviso de fallo y añadir "Volver a cargar" (D10). Verificar en `dist_tests` el texto, el enlace, su mínimo de 44 y que no hay JavaScript propio

## 4. Juego

- [x] 4.1 Dibujar los nombres bajo los iconos y renombrar la ayuda (D5). Verificar en `view_tests` los seis nombres a 360, 375, 390, 430 y 568, ninguno a 320, 368 y 1280, que no se recortan y que cada nombre accesible contiene el visible
- [x] 4.2 Quitar el icono de Reproducir/Pausar y estrechar Paso cuando la marcha encoge. Verificar ambos textos enteros a 560 y 568, en marcha y en pausa, y sin cambios a 610

## 5. Presentación

- [x] 5.1 Ocultar letras de atajo y TECLAS fuera de la ancha (D1). Verificar que los atajos funcionan en todas, que los nombres accesibles no cambian y que la ancha sigue igual
- [x] 5.2 Elegir el aspecto de reglas y textos según el sitio (D4). Verificar en cada pestaña, a 320x440, 320x454, 320x480, 360x612, 375x553, 390x664, 560x232, 568x232, 667x325 y 750x342, que nada se recorta ni se sale, y que "viva:" y "vacía:" solo salen sin encabezados
- [x] 5.3 Componer la entera (D3). Verificar a 620x900 y en las tres tabletas que se ven todas las secciones, no hay pestañas, nada se recorta y el botón del vídeo coincide con `video_link`

## 6. Galería

- [x] 6.1 Ocultar las letras de Cerrar y Cargar fuera de la ancha y dibujar con contraste los patrones que no caben (D1, D8). Verificar los atajos y un contraste de 3:1 o más
- [x] 6.2 Ajustar los nombres de la lista al ancho de la pieza (D8). Verificar los 27 enteros a 320x440, 320x454, 560x232 y 568x232
- [x] 6.3 Ajustar el detalle bajo (D8). Verificar los 27 detalles enteros a 320x440, 560x232, 568x232, 667x325 y 750x342, con cada variante del texto del tablero

## 7. Rendimiento

- [x] 7.1 Saltar puntos redundantes del contorno del logotipo (D9). Verificar la desviación máxima, que las formas siguen cerradas y el número de segmentos a 100 de ancho
- [x] 7.2 Unir los mordiscos de los bordes rasgados (D9). Verificar que no hay trazos de largo cero ni más de 40, y que el borde es igual en cada dibujo
- [x] 7.3 Fijar en un test el presupuesto a 390x664: 380 trazos con la malla vacía y 540 al azar. Verificar que falla con el código anterior

## 8. Comprobación en navegador

Con `dist/` recién generado, en Chrome, con WebGPU y sin él.

- [x] 8.1 Recorrer presentación con todas sus pestañas, juego con cada ajuste abierto, lista y detalle a 320x454, 320x480, 360x612, 375x553, 390x664, 744x1059, 800x1208, 820x1106, 568x232, 667x325, 750x342, 1080x700 y 1180x746. Verificar que la página no se desplaza, que cada enlace coincide con su sitio y que nada se corta ni se solapa
- [x] 8.2 Con toque emulado, tocar Empezar, cada control y cada enlace. Verificar que no queda etiqueta, resaltado ni foco, y repetir con ratón y teclado para comprobar que siguen como antes
- [x] 8.3 Provocar la pérdida del dispositivo de WebGPU y un módulo ausente. Verificar el aviso y que "Volver a cargar" arranca Petri
- [x] 8.4 Medir Canvas 2D a 390x664, densidad 3, malla al azar, 30 generaciones por segundo y CPU frenada 4 veces, antes y después, por turnos y al menos tres veces. Anotar en `design.md` fotogramas y generaciones por segundo y, si no llega a 30 fotogramas, el coste que impone el host
- [x] 8.5 Comprobar 1280x800, 1366x768 y 2560x1440. Verificar que solo cambian el icono de LinkedIn, la separación de los iconos que le hace sitio y los bordes rasgados más gruesos (D9)

## Workflow follow-up

- Archivar `add-game-of-life` antes que este cambio.
