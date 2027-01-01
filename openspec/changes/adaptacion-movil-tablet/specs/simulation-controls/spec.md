# Spec Delta

## MODIFIED Requirements

### Requirement: Atajos de una letra
Reproducir/pausar, paso, limpiar, aleatorio, velocidad menor, velocidad mayor, patrones, presentación y las acciones del cursor SHALL tener un atajo de una sola letra, que funcione en minúscula y en mayúscula en todas las composiciones. En la composición ancha MUST estar visible o documentado en la interfaz. En las demás, los botones MUST NOT mostrar su letra ni la presentación la lista de teclas; el nombre accesible MUST seguir diciéndola.

#### Scenario: Atajo tras cargar
- **WHEN** se pulsa la letra de reproducir sin haber enfocado ningún control
- **THEN** la simulación se pone en marcha

#### Scenario: Extremos de velocidad
- **WHEN** se pide una velocidad menor que 2 o mayor que 30 con el atajo
- **THEN** la velocidad no cambia

#### Scenario: Móvil
- **WHEN** se recorren la presentación, el juego y la galería a 390x664 y a 750x342
- **THEN** ningún botón muestra una letra de atajo, no aparece "TECLAS" y las letras siguen funcionando

#### Scenario: Escritorio
- **WHEN** se abre la presentación a 1280x800
- **THEN** se ven la letra de Empezar y la sección "TECLAS"

### Requirement: Galería de patrones
La aplicación SHALL ofrecer 27 patrones en cuatro categorías: naves, osciladores, cañones y longevos. El detalle de cada uno MUST enseñar su dibujo, qué hace, quién lo encontró y cuándo, su historia y la malla que pide, enteros en cualquier tamaño admitido. En la lista, todo nombre MUST verse entero y todo dibujo MUST tener al menos 3:1 de contraste, también el de un patrón que no cabe en la malla. Abrir la galería MUST pausar el juego y cerrarla MUST dejarlo como estaba.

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

#### Scenario: Sir Robin en un móvil tumbado
- **WHEN** se abre la lista de naves a 750x342
- **THEN** el dibujo de sir robin se distingue del fondo como los demás

#### Scenario: Historias en pantallas mínimas
- **WHEN** se abre el detalle de cada uno de los 27 patrones a 320x440 y a 560x232
- **THEN** todos sus textos se leen enteros, sin recortes ni solapes
