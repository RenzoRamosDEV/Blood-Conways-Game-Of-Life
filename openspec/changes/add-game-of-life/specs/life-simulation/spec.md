# Spec Delta

## Purpose

Define la malla y las reglas deterministas del Juego de la Vida, con independencia de cómo se muestren o se controlen.

## ADDED Requirements

### Requirement: Malla de dimensiones válidas
La malla SHALL tener ancho y alto configurables, ambos mayores o iguales que 1. Una malla con una dimensión igual a 0 MUST NOT ser representable: la restricción forma parte del tipo de la dimensión.

#### Scenario: Dimensiones mínimas
- **WHEN** se crea una malla de 1x1
- **THEN** la malla tiene una celda, inicialmente muerta

#### Scenario: Dimensión cero
- **WHEN** se comprueba el valor 0 como dimensión
- **THEN** no se obtiene una dimensión válida y no se crea ninguna malla

#### Scenario: Malla rectangular
- **WHEN** se crea una malla de 7 de ancho por 3 de alto
- **THEN** la malla tiene 21 celdas y conserva ambas dimensiones

### Requirement: Reglas de evolución
Cada generación SHALL calcularse a la vez para toda la malla según los ocho vecinos: una celda viva sobrevive con 2 o 3 vecinas vivas, una muerta nace con exactamente 3 y en los demás casos la celda queda muerta.

#### Scenario: Recuento de vecinas
- **WHEN** se avanza una celda viva o muerta con cada recuento posible de 0 a 8 vecinas vivas
- **THEN** queda viva solo si estaba viva con 2 o 3, o muerta con 3

#### Scenario: Bloque estable
- **WHEN** avanza una generación un bloque de 2x2 aislado
- **THEN** la malla no cambia

#### Scenario: Blinker de periodo 2
- **WHEN** avanza un blinker aislado
- **THEN** cambia de orientación tras una generación y recupera el estado inicial tras dos

#### Scenario: Glider
- **WHEN** un glider orientado hacia abajo a la derecha avanza cuatro generaciones
- **THEN** conserva su forma desplazada una columna y una fila

### Requirement: Bordes toroidales
La malla SHALL conectar el borde izquierdo con el derecho y el superior con el inferior. Las ocho posiciones vecinas se cuentan aunque, en mallas pequeñas, varias coincidan en la misma celda.

#### Scenario: Envoltura en un borde
- **WHEN** un blinker cruza un borde lateral o vertical
- **THEN** evoluciona igual que en el centro, con las celdas envueltas al lado opuesto

#### Scenario: Envoltura en una esquina
- **WHEN** un bloque ocupa las cuatro esquinas de una malla de al menos 4x4
- **THEN** permanece estable

#### Scenario: Malla de 1x1
- **WHEN** la única celda está viva y avanza una generación
- **THEN** cuenta ocho vecinas vivas y muere

#### Scenario: Malla de una fila
- **WHEN** una malla de 5x1 con una sola celda viva avanza una generación
- **THEN** la celda sobrevive con 2 vecinas y las dos contiguas nacen con 3

### Requirement: Evolución pura
Avanzar una generación SHALL depender solo de la malla de entrada, producir una malla de las mismas dimensiones, no modificar la entrada y no realizar efectos externos.

#### Scenario: Resultado repetible
- **WHEN** se avanza dos veces la misma malla de entrada
- **THEN** ambos resultados son iguales y la entrada no cambia

### Requirement: Relleno aleatorio determinista
El relleno aleatorio SHALL ser una función pura de las dimensiones y la semilla, con una densidad de celdas vivas fijada por una constante con nombre.

#### Scenario: Misma semilla
- **WHEN** se generan dos mallas de iguales dimensiones con la misma semilla
- **THEN** son idénticas

#### Scenario: Semillas distintas
- **WHEN** se generan dos mallas de 64x64 con dos semillas de prueba distintas
- **THEN** son diferentes

#### Scenario: Densidad
- **WHEN** se generan mallas de 64x64 con un conjunto fijo de semillas de prueba
- **THEN** la proporción de celdas vivas de cada una dista como máximo 5 puntos porcentuales de la densidad declarada
