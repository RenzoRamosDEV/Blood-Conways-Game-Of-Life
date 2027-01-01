# Spec Delta

## Purpose

Define cómo se presenta Petri en el navegador: adaptación a la pantalla, accesibilidad, identidad visual y enlaces.

## ADDED Requirements

### Requirement: Malla según el espacio
La malla SHALL llenar el espacio disponible con celdas cuadradas del lado elegido, entre 8 celdas por lado y 200 columnas por 128 filas. Al abrir, el lado MUST ser de unos 16 px. Al cambiar el espacio, la malla SHALL adaptarse con la medida elegida, sin detener la marcha.

#### Scenario: Pantallas distintas
- **WHEN** se abre en una ventana de 1280x800 y en otra de 320x568
- **THEN** la primera tiene más celdas y en ambas la malla cabe entera en su zona

#### Scenario: Redimensionar en plena partida
- **WHEN** se redimensiona la ventana o se gira el dispositivo
- **THEN** el dibujo sigue centrado, se conservan generación, velocidad y marcha, y solo se pierden las celdas que ya no caben

### Requirement: Tamaño elegido por la persona
El juego SHALL ofrecer el tamaño actual y dos botones, menos y más celdas, con atajo. Un botón MUST estar desactivado si ninguna medida en su sentido cambiaría la malla. Cambiar de tamaño MUST conservar el centro del dibujo, la generación, la velocidad y la marcha.

#### Scenario: Más celdas y vuelta atrás
- **WHEN** se piden más celdas y después menos, sin avanzar
- **THEN** la malla, sus manchas y el cursor son los de antes

#### Scenario: Celdas que no caben
- **WHEN** se piden menos celdas y alguna viva queda fuera
- **THEN** esa se pierde, las demás conservan su sitio respecto al centro y el cursor queda dentro

#### Scenario: Malla más grande
- **WHEN** se elige la medida con más celdas y se rellena al azar
- **THEN** la simulación sostiene 30 generaciones por segundo en un ordenador de escritorio a 1920x1080

#### Scenario: Límite con el teclado
- **WHEN** se llega al límite pulsando un botón con el teclado
- **THEN** el botón queda desactivado y el foco pasa al contrario

### Requirement: Celdas pequeñas sin adornos
Con celdas de menos de 14 px en pantalla, la malla SHALL dibujar solo las células vivas, sin retícula, manchas ni separación entre ellas, dentro de un borde fino. El cursor y el foco MUST seguir viéndose con claridad.

#### Scenario: A cada lado del umbral
- **WHEN** se pasa de la medida de 16 px a la siguiente
- **THEN** desaparecen retícula y manchas, y aparece el borde

### Requirement: Adaptación a cualquier ventana
La presentación, el juego, la galería y los enlaces SHALL poder usarse desde 320 px de ancho hasta monitores de 2560x1440, tumbados o de pie, sin desplazamiento horizontal ni texto cortado o solapado. Los controles MUST medir al menos 44 px de ancho y de alto.

#### Scenario: Ancho mínimo
- **WHEN** se abre con 320 px de ancho
- **THEN** todos los controles, la malla y los enlaces son accesibles sin desplazamiento horizontal

#### Scenario: Altura táctil
- **WHEN** se mide cualquier botón, opción de velocidad o enlace
- **THEN** su zona pulsable mide al menos 44 px por lado

#### Scenario: Pantalla grande
- **WHEN** se abre en 2560x1440
- **THEN** textos, controles y logotipo crecen en proporción, hasta el doble, y la malla gana celdas

#### Scenario: Ampliación del navegador
- **WHEN** se amplía al 200% en 1280x800
- **THEN** todos los controles siguen a la vista

#### Scenario: Pintar con el dedo
- **WHEN** se arrastra un dedo en vertical sobre la malla
- **THEN** se pinta el trazo y la página no se desplaza

### Requirement: Uso completo con teclado
Todos los controles y la malla SHALL alcanzarse con Tab y activarse con Enter o Espacio. El elemento enfocado MUST mostrar un indicador visible.

#### Scenario: Recorrido
- **WHEN** se recorre la interfaz con Tab
- **THEN** se alcanzan todos los controles, la malla y los enlaces con el foco siempre visible: primero la malla, después las cajas y al final los enlaces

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
El texto normal SHALL tener un contraste mínimo de 4,5:1, también con el puntero encima y al pulsar. Las celdas vivas, también en los ejemplos, el foco, el cursor y los estados necesarios para usar los controles MUST tener al menos 3:1 frente a los colores adyacentes.

#### Scenario: Cursor sobre cualquier celda
- **WHEN** el cursor está sobre una celda viva o muerta
- **THEN** parte de su contorno contrasta al menos 3:1 con el color adyacente

### Requirement: Identidad visual
La aplicación SHALL titularse "Petri" y seguir la estética de blood-lang.org: fondo casi negro, una sola letra monoespaciada (OpenMono, servida por el propio sitio; en el canvas, Safari puede poner la suya, y MUST NOT recortarse ningún texto) y rojo para células, sellos y enlaces. MUST NOT copiar el logotipo, los iconos, las ilustraciones ni los textos de blood-lang.org.

#### Scenario: Presentación
- **WHEN** se abre la aplicación
- **THEN** la pestaña y el encabezado dicen "Petri", el texto usa OpenMono y la acción principal es un sello rojo

#### Scenario: Letra que llega tarde
- **WHEN** la letra termina de cargar después del primer dibujo, con el juego en pausa
- **THEN** el texto se vuelve a dibujar con ella sin que la persona haga nada

### Requirement: Logotipo
El título de la presentación y del juego SHALL ser el logotipo propio del proyecto, una placa con un planeador junto al nombre, con su encabezado accesible. Los iconos y la imagen para compartir SHALL ser también propios.

#### Scenario: Logotipo en pantalla
- **WHEN** se abre la presentación, o el juego
- **THEN** se ve el logotipo en rojo, sin tapar ni apretar los controles, y un lector de pantalla anuncia el encabezado "Petri"

#### Scenario: Compartir el enlace
- **WHEN** una red social lee la página publicada
- **THEN** encuentra título, descripción en español e imagen de 1200x630 con texto alternativo

### Requirement: Presentación del proyecto
La aplicación SHALL abrirse siempre con una pantalla que explica qué es Petri, las reglas, cómo se juega y cómo está hecho. El juego MUST esperar en pausa detrás, sin que sus controles se vean, se enfoquen, se expongan a lectores de pantalla ni respondan a sus atajos. El control para empezar MUST estar siempre a la vista sin desplazar.

#### Scenario: Empezar
- **WHEN** se activa Empezar con ratón, dedo, teclado o su atajo
- **THEN** aparece el juego en pausa con el patrón inicial

#### Scenario: Volver a consultarla
- **WHEN** se abre desde el juego y se cierra con su control o con Escape
- **THEN** la malla, la generación y la velocidad son las de antes, en pausa

#### Scenario: Pantalla pequeña
- **WHEN** no cabe entera
- **THEN** el contenido se reparte en pestañas, sin desplazamiento

#### Scenario: Lector de pantalla
- **WHEN** un lector de pantalla recorre la página
- **THEN** encuentra el mismo contenido como texto

### Requirement: Reglas con ejemplos
Las reglas SHALL mostrarse en un recuadro con dos grupos, celda viva y celda vacía, y un ejemplo de antes y después por regla. El después MUST ser el que calcula la propia simulación, vecinas incluidas. La celda de la que habla la regla MUST distinguirse por algo más que el color.

#### Scenario: Cuatro reglas
- **WHEN** se consultan las reglas
- **THEN** se ven muerte por soledad, muerte por agobio, supervivencia y nacimiento, cada una con su ejemplo

### Requirement: Sugerencia veraz
La presentación SHALL sugerir un patrón que se pueda cargar con alguna medida y describir lo que de verdad ocurre con él en una malla que se cierra sobre sí misma.

#### Scenario: Escritorio y móvil
- **WHEN** se abre en 1280x800 y en 320x568
- **THEN** ambas sugieren el cañón de Gosper y avisan de que sus planeadores acaban por romperlo

### Requirement: Enlaces del proyecto
Toda pantalla SHALL mostrar "Hecho 100% con Blood", enlazado a https://blood-lang.org/, y el logotipo de GitHub, enlazado al repositorio con el nombre "Código en GitHub". En el juego MUST ir bajo el logotipo y junto a los iconos; en las demás pantallas, al pie. MUST NOT tapar nada. El README MUST decir que el proyecto no es oficial.

#### Scenario: Destinos
- **WHEN** se revisan los enlaces
- **THEN** los del proyecto son dos, llevan a https://blood-lang.org/ y a https://github.com/RenzoRamosDEV/Blood-Conways-Game-Of-Life, y van los últimos al recorrer con Tab

#### Scenario: Sin solapes
- **WHEN** se redimensiona la ventana entre 320x568 y 2560x1440 en cualquier pantalla
- **THEN** los enlaces ocupan el sitio que Blood les reserva y no tapan controles ni textos

### Requirement: Vídeo explicativo
La presentación, también al volver a ella, SHALL ofrecer "Ver vídeo" a la derecha del botón que lleva al juego, con su mismo alto y menos peso visual. MUST ser un botón que abre el vídeo del propio sitio en un modal sobre la página, para no perder el dibujo, con nombre accesible y foco visible. El modal SHALL cerrarse con Cerrar, con Escape y al tocar fuera, y al cerrarse el vídeo MUST callar y volver al principio. Con él abierto, las teclas y los toques MUST NOT llegar a Petri. El vídeo MUST NOT descargarse ni sonar antes de abrirlo. Si no hay sitio para el texto, SHALL quedar solo el icono. MUST NOT estar en el juego ni en la galería.

#### Scenario: Abrir el vídeo
- **WHEN** se activa "Ver vídeo" con ratón, dedo o teclado
- **THEN** el vídeo se abre sobre la página, entero y con sus mandos, y Petri sigue como estaba

#### Scenario: Cerrar el vídeo
- **WHEN** el vídeo suena y se pulsa Cerrar o Escape, o se toca fuera
- **THEN** deja de sonar, no se abre nada de lo que haya detrás y al volver a abrirlo está al principio

#### Scenario: Cualquier pantalla
- **WHEN** se abre la presentación entre 320x480 y 2560x1440
- **THEN** coincide con el botón dibujado, mide al menos 44 por lado y no tapa nada

#### Scenario: Fuera de la presentación
- **WHEN** se ve el juego o la galería
- **THEN** el botón no se ve ni recibe el foco

### Requirement: Cuatro esquinas
En el juego, la malla SHALL llenar la ventana bajo cuatro cajas: logotipo, contadores, marcha e iconos. Si las de abajo chocarían, MUST pasar a filas encima y debajo de la malla. Pulsar en una caja MUST NOT pintar, y el cursor MUST verse también sobre ellas.

#### Scenario: Escritorio
- **WHEN** se abre el juego en 1280x800
- **THEN** la malla llega a los cuatro bordes y hay una caja en cada esquina, sin nada más en pantalla

#### Scenario: Pantalla estrecha
- **WHEN** se abre el juego en 390x844
- **THEN** los mismos cuatro grupos ocupan filas y ninguno tapa la malla

#### Scenario: Cursor bajo una caja
- **WHEN** el cursor llega con el teclado a una celda tapada
- **THEN** su contorno se ve encima de la caja

### Requirement: Iconos con etiqueta
Los iconos del juego SHALL tener nombre accesible en español y mostrar una etiqueta con su nombre y su atajo, si lo tiene, con el puntero encima y con el foco del teclado, sin que la ventana la corte.

#### Scenario: Puntero y teclado
- **WHEN** el puntero pasa sobre aleatorio, o Tab llega a él
- **THEN** aparece "aleatorio · r" sobre la fila de iconos

### Requirement: Ajustes desplegables
Tamaño y velocidad SHALL abrirse en una caja sobre los iconos, solo una a la vez, y cerrarse con el mismo icono, con Escape o pulsando fuera. Esa pulsación MUST NOT pintar. El foco MUST entrar al abrir y volver al icono al cerrar con el teclado.

#### Scenario: Pulsar fuera
- **WHEN** velocidad está abierta y se pulsa una celda
- **THEN** la caja se cierra y la celda no cambia

#### Scenario: Atajos directos
- **WHEN** se pulsa V, B, Z o X
- **THEN** cambia el tamaño o la velocidad sin abrir ninguna caja

### Requirement: Fallo de carga visible
Si la aplicación no puede arrancar, la página SHALL mostrar un mensaje de error en lugar de una zona vacía.

#### Scenario: Módulo no disponible
- **WHEN** no se puede cargar el módulo WebAssembly
- **THEN** la página muestra un aviso de error y los enlaces siguen visibles
