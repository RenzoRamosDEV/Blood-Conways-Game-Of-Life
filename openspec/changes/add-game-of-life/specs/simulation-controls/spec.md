# Spec Delta

## Purpose

Define cómo la persona usuaria pone en marcha, detiene, ajusta y edita la simulación, y cómo afecta cada acción al contador.

## ADDED Requirements

### Requirement: Estado inicial
La aplicación SHALL abrirse siempre en pausa, con el contador a 0 y un patrón inicial visible.

#### Scenario: Apertura
- **WHEN** se abre la aplicación
- **THEN** hay celdas vivas visibles, el contador marca 0 y ninguna generación avanza sin una acción

### Requirement: Reproducir y pausar
Un único control SHALL alternar entre marcha y pausa. En marcha MUST haber como máximo un avance automático programado, y los avances programados antes de una pausa o un cambio de velocidad MUST ignorarse.

#### Scenario: Pausar
- **WHEN** la simulación está en marcha y se pausa
- **THEN** ni la malla ni el contador vuelven a cambiar por sí solos

#### Scenario: Pausar y reanudar deprisa
- **WHEN** se pausa y se reanuda antes de que venza el avance ya programado
- **THEN** el avance antiguo no tiene efecto y la simulación progresa a la velocidad elegida, no al doble

### Requirement: Paso a paso
El control de paso SHALL avanzar exactamente una generación y dejar la simulación en pausa.

#### Scenario: Paso en pausa
- **WHEN** se pulsa el paso con la simulación en pausa
- **THEN** la malla avanza una generación y el contador sube 1

#### Scenario: Paso en marcha
- **WHEN** se pulsa el paso con la simulación en marcha
- **THEN** avanza una generación, el contador sube 1 y la simulación queda en pausa

### Requirement: Velocidad
La aplicación SHALL ofrecer 2, 5, 10, 20 y 30 generaciones por segundo. La velocidad inicial MUST ser 10, o 2 si el sistema pide movimiento reducido.

#### Scenario: Velocidad por defecto
- **WHEN** se abre sin preferencia de movimiento reducido
- **THEN** está seleccionada la velocidad de 10 generaciones por segundo

#### Scenario: Movimiento reducido
- **WHEN** se abre con preferencia de movimiento reducido
- **THEN** está seleccionada la velocidad de 2 y las demás siguen disponibles

#### Scenario: Cambio en marcha
- **WHEN** se elige otra velocidad con la simulación en marcha
- **THEN** sigue en marcha a la nueva velocidad con un solo avance programado

#### Scenario: Cambio en pausa
- **WHEN** se elige otra velocidad en pausa
- **THEN** la simulación sigue en pausa

### Requirement: Contador de generaciones
La aplicación SHALL mostrar las generaciones transcurridas desde la apertura, la última limpieza o el último relleno aleatorio.

#### Scenario: Avance
- **WHEN** transcurre una generación, automática o por paso
- **THEN** el contador sube exactamente 1

### Requirement: Población
La interfaz SHALL mostrar junto al contador cuántas celdas vivas hay, correcto tras cualquier cambio de la malla.

#### Scenario: Cambios de la malla
- **WHEN** se avanza, se pinta, se limpia, se rellena al azar o se carga un patrón
- **THEN** la población mostrada es el número de celdas vivas

### Requirement: Galería de patrones
La aplicación SHALL ofrecer 27 patrones en cuatro categorías: naves, osciladores, cañones y longevos. El detalle de cada uno MUST enseñar su dibujo, qué hace, quién lo encontró y cuándo, su historia y la malla que pide. Abrir la galería MUST pausar el juego y cerrarla MUST dejarlo como estaba.

#### Scenario: Lista y detalle
- **WHEN** se elige un patrón de la lista
- **THEN** su detalle aparece al lado o, si no cabe, en lugar de la lista

#### Scenario: Volver
- **WHEN** el detalle sustituye a la lista y se pulsa Escape
- **THEN** vuelve la lista, con el foco en ese patrón, y otro Escape vuelve al juego

#### Scenario: Datos ciertos
- **WHEN** se simula cada patrón en la malla que pide
- **THEN** se desplaza, late, dispara o desaparece como dice su texto

#### Scenario: Elegir un patrón
- **WHEN** se carga un patrón que cabe
- **THEN** la malla contiene solo ese patrón, centrado, con el contador a 0 y en pausa

#### Scenario: Patrón que necesita más celdas
- **WHEN** un patrón no cabe en la malla actual, pero sí con otra medida
- **THEN** el detalle dice a qué tamaño pasará, y al cargarlo la malla cambia a la primera medida en la que cabe

#### Scenario: Patrón que no cabe
- **WHEN** ninguna medida da la malla que el patrón necesita
- **THEN** el detalle dice qué tamaño pide y su botón está desactivado

#### Scenario: Aislamiento
- **WHEN** la galería está abierta y se pulsa un atajo del juego
- **THEN** no ocurre nada

### Requirement: Manchas
Cada celda que muere en una generación SHALL dejar una mancha hasta la siguiente, distinguible de una viva por color y por tamaño, salvo con celdas demasiado pequeñas para verla bien. Limpiar, rellenar, cargar un patrón y pintar MUST NOT dejar manchas antiguas.

#### Scenario: Muerte
- **WHEN** una celda muere y se avanza otra generación
- **THEN** su mancha se ve solo durante la primera

### Requirement: Limpiar
El control de limpiar SHALL vaciar la malla, pausar la simulación y poner el contador a 0.

#### Scenario: Limpiar en marcha
- **WHEN** se limpia con la simulación en marcha y el contador en 25
- **THEN** no queda ninguna celda viva, la simulación está en pausa y el contador marca 0

### Requirement: Relleno aleatorio
El control de aleatorio SHALL sustituir la malla por un relleno aleatorio y poner el contador a 0, sin cambiar el estado de marcha o pausa ni la velocidad.

#### Scenario: Aleatorio en pausa
- **WHEN** se pulsa aleatorio en pausa con el contador en 25
- **THEN** la malla se rellena, el contador marca 0 y la simulación sigue en pausa

#### Scenario: Aleatorio en marcha
- **WHEN** se pulsa aleatorio en marcha
- **THEN** la malla se rellena, el contador vuelve a 0 y la simulación sigue en marcha con un solo avance programado

### Requirement: Pintar arrastrando
La persona usuaria SHALL poder dibujar o borrar celdas arrastrando con el ratón o un dedo. La primera celda fija el modo: si estaba muerta el trazo dibuja, y si estaba viva borra.

#### Scenario: Trazo que dibuja
- **WHEN** el trazo empieza en una celda muerta y pasa por celdas vivas y muertas
- **THEN** todas las celdas recorridas quedan vivas

#### Scenario: Trazo que borra
- **WHEN** el trazo empieza en una celda viva y pasa por celdas vivas y muertas
- **THEN** todas las celdas recorridas quedan muertas

#### Scenario: Pulsación sin arrastre
- **WHEN** se pulsa y se suelta sobre una celda sin moverse
- **THEN** esa celda se conmuta una sola vez

### Requirement: Trazo sin huecos
El trazo SHALL cubrir todas las celdas de la línea entre dos eventos de puntero consecutivos. Las partes fuera de la malla MUST NOT cambiar celdas ni aparecer en el lado opuesto.

#### Scenario: Movimiento rápido
- **WHEN** dos eventos consecutivos caen en celdas separadas, en cualquier dirección
- **THEN** las celdas intermedias forman un camino contiguo, diagonales incluidas, que une ambos extremos

#### Scenario: Salida de la malla
- **WHEN** el puntero sale de la malla y vuelve a entrar con el trazo activo
- **THEN** solo cambian las celdas de la malla atravesadas por las líneas del trazo

#### Scenario: Trazo cancelado
- **WHEN** el sistema cancela el puntero durante un trazo
- **THEN** el trazo termina, lo pintado se conserva y el siguiente fija su propio modo

### Requirement: Pintar sin alterar la simulación
Pintar SHALL funcionar en pausa y en marcha sin cambiar el contador, la velocidad ni el estado de marcha.

#### Scenario: Pintar en marcha
- **WHEN** se pinta con la simulación en marcha
- **THEN** las celdas cambian de inmediato, la simulación continúa y el contador solo sube por las generaciones transcurridas

### Requirement: Cursor de celda con teclado
La persona usuaria SHALL poder mover un cursor de celda en las cuatro direcciones y conmutar su celda solo con el teclado. Al cruzar un borde, el cursor aparece en el lado opuesto.

#### Scenario: Mover y conmutar
- **WHEN** se mueve el cursor una celda a la derecha y se conmuta
- **THEN** cambia solo esa celda y el contador no varía

#### Scenario: Cruzar el borde
- **WHEN** el cursor está en la primera columna y se mueve a la izquierda
- **THEN** pasa a la última columna de la misma fila

### Requirement: Atajos de una letra
Reproducir/pausar, paso, limpiar, aleatorio, velocidad menor, velocidad mayor, patrones, presentación y las acciones del cursor SHALL tener un atajo de una sola letra, visible o documentado en la interfaz, que funcione en minúscula y en mayúscula.

#### Scenario: Atajo tras cargar
- **WHEN** se pulsa la letra de reproducir sin haber enfocado ningún control
- **THEN** la simulación se pone en marcha

#### Scenario: Extremos de velocidad
- **WHEN** se pide una velocidad menor que 2 o mayor que 30 con el atajo
- **THEN** la velocidad no cambia
