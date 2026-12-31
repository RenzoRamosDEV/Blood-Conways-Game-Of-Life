# Spec Delta

## Purpose

Define cómo se presenta Petri en el navegador: adaptación a la pantalla, accesibilidad, identidad visual y pie.

## ADDED Requirements

### Requirement: Tamaño de malla según el espacio inicial
La aplicación SHALL elegir las dimensiones de la malla al abrirse según el espacio disponible. Después, un cambio de tamaño MUST cambiar solo el tamaño de las celdas.

#### Scenario: Pantallas distintas
- **WHEN** se abre en una ventana de 1280x800 y en otra de 320x568
- **THEN** la primera tiene más celdas y en ambas la malla cabe entera en su zona

#### Scenario: Redimensionar
- **WHEN** se redimensiona la ventana o se gira el dispositivo
- **THEN** la malla conserva dimensiones, celdas y contador, y las celdas siguen siendo cuadradas

### Requirement: Adaptación a móvil
La interfaz SHALL poder usarse desde 320 px de ancho sin desplazamiento horizontal. Los controles táctiles MUST medir al menos 44 px de alto.

#### Scenario: Ancho mínimo
- **WHEN** se abre con 320 px de ancho
- **THEN** todos los controles, la malla y el pie son accesibles sin desplazamiento horizontal

#### Scenario: Altura táctil
- **WHEN** se mide cualquier botón, opción de velocidad o enlace del pie
- **THEN** su zona pulsable mide al menos 44 px de alto

#### Scenario: Pintar con el dedo
- **WHEN** se arrastra un dedo en vertical sobre la malla
- **THEN** se pinta el trazo y la página no se desplaza

### Requirement: Uso completo con teclado
Todos los controles y la malla SHALL alcanzarse con Tab y activarse con Enter o Espacio. El elemento enfocado MUST mostrar un indicador visible.

#### Scenario: Recorrido
- **WHEN** se recorre la interfaz con Tab
- **THEN** se alcanzan todos los controles, la malla y los enlaces en orden visual, con el foco siempre visible

#### Scenario: Activar la malla
- **WHEN** la malla tiene el foco y se pulsa Enter o Espacio
- **THEN** se conmuta la celda del cursor

### Requirement: Nombres y estados accesibles
Cada control y la malla SHALL exponer un nombre accesible en español. La velocidad elegida MUST exponerse por medios distintos del color y la malla MUST informar de la posición del cursor. El avance automático MUST NOT generar anuncios.

#### Scenario: Lector de pantalla en los controles
- **WHEN** un lector de pantalla recorre los controles
- **THEN** anuncia el nombre de cada uno, la acción actual de reproducir o pausar y qué velocidad está elegida

#### Scenario: Cursor
- **WHEN** se mueve el cursor de celda en pausa
- **THEN** el nombre o estado accesible de la malla informa de fila, columna y si la celda está viva

### Requirement: Contraste AA
El texto normal SHALL tener un contraste mínimo de 4,5:1. Las celdas vivas, el foco, el cursor y los estados necesarios para usar los controles MUST tener al menos 3:1 frente a los colores adyacentes.

#### Scenario: Cursor sobre cualquier celda
- **WHEN** el cursor está sobre una celda viva o muerta
- **THEN** parte de su contorno contrasta al menos 3:1 con el color adyacente

### Requirement: Identidad visual
La aplicación SHALL titularse "Petri" y usar fondo #10161A, panel #1A2429, línea #33434A, texto #E6EFEA y célula/acento #8FE3B0, con tipografía sans del sistema para la interfaz y monoespaciada para cifras. MUST NOT copiar elementos visuales de blood-lang.org.

#### Scenario: Presentación
- **WHEN** se abre la aplicación
- **THEN** la pestaña y el encabezado dicen "Petri", y los colores y tipografías son los indicados

### Requirement: Pie
La página SHALL mostrar "Hecho 100% con Blood" enlazado a https://blood-lang.org/, el texto "Proyecto no oficial, sin afiliación con Anomaly" y un enlace a https://github.com/RenzoRamosDEV/Blood-Conways-Game-Of-Life.

#### Scenario: Enlaces
- **WHEN** se revisa el pie
- **THEN** aparecen los dos textos y los dos enlaces con sus destinos exactos

### Requirement: Fallo de carga visible
Si la aplicación no puede arrancar, la página SHALL mostrar un mensaje de error en lugar de una zona vacía.

#### Scenario: Módulo no disponible
- **WHEN** no se puede cargar el módulo WebAssembly
- **THEN** la página muestra un aviso de error y el pie sigue visible
