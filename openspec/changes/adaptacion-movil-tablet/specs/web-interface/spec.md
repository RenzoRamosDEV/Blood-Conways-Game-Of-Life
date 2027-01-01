# Spec Delta

## ADDED Requirements

### Requirement: Sin restos del toque
Al levantar el dedo de un control, la interfaz SHALL quedar sin etiquetas flotantes, resaltados ni indicador de foco causados por ese toque. Si el toque cambia de pantalla, MUST NOT activar además el enlace que quede bajo el dedo. El comportamiento con ratón y con teclado MUST NOT cambiar.

#### Scenario: Empezar con el dedo
- **WHEN** se toca Empezar y se levanta el dedo
- **THEN** aparece el juego sin ninguna etiqueta flotante ni botón resaltado

#### Scenario: Enlaces
- **WHEN** se toca un enlace del proyecto y se vuelve a la página
- **THEN** el enlace tiene su aspecto de reposo

#### Scenario: Un enlace bajo el dedo
- **WHEN** se toca Ayuda a 390x664 y "Ver vídeo" aparece en ese mismo sitio, o se toca Cargar donde en el juego va el icono de GitHub
- **THEN** solo cambia la pantalla y no se abre ningún enlace ni el vídeo

#### Scenario: Teclado tras un toque
- **WHEN** después de un toque se pulsa Tab
- **THEN** el control enfocado muestra su indicador y su etiqueta

### Requirement: Nombres bajo los iconos
Fuera de la composición ancha, cada icono del juego SHALL mostrar debajo su nombre: patrones, aleatorio, limpiar, tamaño, velocidad y ayuda. Los seis MUST verse juntos, separados y enteros, a 9 px o más; si no caben así, MUST NOT verse ninguno. El nombre accesible MUST contener el texto visible.

#### Scenario: Móviles habituales
- **WHEN** se abre el juego con 360, 375, 390 o 430 px de ancho
- **THEN** los seis iconos llevan su nombre entero debajo

#### Scenario: Móvil mínimo
- **WHEN** se abre el juego con 320 px de ancho
- **THEN** se ven los iconos sin nombre y nada se recorta

#### Scenario: Escritorio
- **WHEN** se abre el juego a 1280x800
- **THEN** los iconos no llevan nombre debajo y su etiqueta aparece con el puntero o el foco

### Requirement: Fluidez con Canvas 2D
El juego se dibuja siempre con Canvas 2D y SHALL seguir siendo jugable: a 390x664 con densidad 3, malla al azar, 30 generaciones por segundo pedidas y la CPU frenada 4 veces, MUST dibujar al menos 30 fotogramas por segundo, salvo que lo impida el coste por trazo del host oficial. En ese caso MUST quedar documentada la medida y lo que gasta el host. El aspecto MUST NOT degradarse a la vista.

#### Scenario: Comparación
- **WHEN** se mide antes y después del cambio, por turnos y en la misma máquina
- **THEN** la versión nueva da más fotogramas por segundo y se anotan ambas cifras

## MODIFIED Requirements

### Requirement: Adaptación a cualquier ventana
La presentación, el juego, la galería y los enlaces SHALL poder usarse desde 320x440 de pie y desde 560x232 tumbados hasta monitores de 2560x1440, sin desplazar la página ni texto cortado o solapado. Los controles MUST medir al menos 44 px de ancho y de alto; solo en la fila de iconos del juego, con menos de 364 px de ancho de ventana, MAY bajar el ancho hasta 38.

#### Scenario: Ventanas de móvil y tableta
- **WHEN** se abre cada pantalla a 320x454, 320x480, 360x612, 375x553, 390x664, 744x1059, 800x1208, 820x1106, 568x232, 667x325, 750x342, 1080x700 y 1180x746
- **THEN** todos los controles y enlaces están enteros en la zona visible y la página no se desplaza en ningún sentido

#### Scenario: Ancho mínimo
- **WHEN** se abre el juego a 320x454
- **THEN** Reproducir y Paso se ven enteros sin desplazar

#### Scenario: Altura táctil
- **WHEN** se mide cualquier botón, opción de velocidad o enlace
- **THEN** su zona pulsable mide al menos 44 px por lado, salvo el ancho de los iconos del juego por debajo de 364 px de ventana, que es de 38 o más

#### Scenario: Pantalla grande
- **WHEN** se abre en 2560x1440
- **THEN** textos, controles y logotipo crecen en proporción, hasta el doble, y la malla gana celdas

#### Scenario: Ampliación del navegador
- **WHEN** se amplía al 200% en 1280x800
- **THEN** todos los controles siguen a la vista

#### Scenario: Pintar con el dedo
- **WHEN** se arrastra un dedo en vertical sobre la malla
- **THEN** se pinta el trazo y la página no se desplaza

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

#### Scenario: Tableta de pie
- **WHEN** se abre a 744x1059, 800x1208 u 820x1106
- **THEN** se ven a la vez todas las secciones, sin pestañas, con las reglas en un recuadro holgado y los botones al pie

#### Scenario: Lector de pantalla
- **WHEN** un lector de pantalla recorre la página
- **THEN** encuentra el mismo contenido como texto

### Requirement: Reglas con ejemplos
Las reglas SHALL mostrarse en un recuadro con dos grupos, celda viva y celda vacía, y un ejemplo de antes y después por regla. Si no caben los títulos de los grupos, cada regla MUST decir a cuál pertenece. El después MUST ser el que calcula la propia simulación, vecinas incluidas. La celda de la que habla la regla MUST distinguirse por algo más que el color.

#### Scenario: Cuatro reglas
- **WHEN** se consultan las reglas
- **THEN** se ven muerte por soledad, muerte por agobio, supervivencia y nacimiento, cada una con su ejemplo

#### Scenario: Ventana muy baja
- **WHEN** se consultan a 568x232
- **THEN** se ven las cuatro enteras y cada una empieza por "viva:" o "vacía:"

### Requirement: Enlaces del proyecto
Toda pantalla SHALL mostrar "Hecho 100% con Blood", enlazado a https://blood-lang.org/; el logotipo de GitHub, enlazado al repositorio con la etiqueta "Código en GitHub"; y a su derecha, del mismo tamaño y color, el icono de LinkedIn, enlazado al perfil del autor con la etiqueta "LinkedIn de Renzo Ramos". Los tres MUST abrirse en otra pestaña, para no perder el dibujo, y su nombre accesible MUST decirlo. En el juego MUST ir el primero bajo el logotipo y los otros dos junto a los iconos; en las demás pantallas, al pie. Los dos iconos MUST mostrar su etiqueta con el puntero encima y con el foco del teclado, tener foco visible y no descargar nada. MUST NOT tapar nada. El README MUST decir que el proyecto no es oficial.

#### Scenario: Destinos
- **WHEN** se revisan los enlaces
- **THEN** los del proyecto son tres, llevan a https://blood-lang.org/, a https://github.com/RenzoRamosDEV/Blood-Conways-Game-Of-Life y a https://www.linkedin.com/in/renzoinv04/, y van los últimos al recorrer con Tab

#### Scenario: Otra pestaña
- **WHEN** se activa cualquiera de los tres durante una partida
- **THEN** se abre en otra pestaña y la malla sigue como estaba

#### Scenario: Sin solapes
- **WHEN** se redimensiona la ventana entre los mínimos admitidos y 2560x1440 en cualquier pantalla
- **THEN** los enlaces ocupan el sitio que Blood les reserva y no tapan controles ni textos

#### Scenario: Etiqueta
- **WHEN** el puntero pasa sobre el icono de LinkedIn, o Tab llega a él
- **THEN** aparece "linkedin de renzo ramos", entera dentro de la ventana

### Requirement: Vídeo explicativo
La presentación, también al volver a ella, SHALL ofrecer "Ver vídeo" a la derecha del botón que lleva al juego, con su mismo alto y menos peso visual. MUST ser un botón que abre el vídeo del propio sitio en un modal sobre la página, para no perder el dibujo, con nombre accesible y foco visible. El modal SHALL cerrarse con Cerrar, con Escape y al tocar fuera, y al cerrarse el vídeo MUST callar y volver al principio. Con él abierto, las teclas y los toques MUST NOT llegar a Petri. El vídeo MUST NOT descargarse ni sonar antes de abrirlo. Si no hay sitio para el texto, SHALL quedar solo el icono. MUST NOT estar en el juego ni en la galería.

#### Scenario: Abrir el vídeo
- **WHEN** se activa "Ver vídeo" con ratón, dedo o teclado
- **THEN** el vídeo se abre sobre la página, entero y con sus mandos, y Petri sigue como estaba

#### Scenario: Cerrar el vídeo
- **WHEN** el vídeo suena y se pulsa Cerrar o Escape, o se toca fuera
- **THEN** deja de sonar, no se abre nada de lo que haya detrás y al volver a abrirlo está al principio

#### Scenario: Cualquier pantalla
- **WHEN** se abre la presentación entre los mínimos admitidos y 2560x1440
- **THEN** coincide con el botón dibujado, mide al menos 44 por lado y no tapa nada

#### Scenario: Fuera de la presentación
- **WHEN** se ve el juego o la galería
- **THEN** el botón no se ve ni recibe el foco

### Requirement: Fallo de carga visible
Si la aplicación no puede arrancar, o se para porque el navegador pierde los gráficos, la página SHALL mostrar en lugar de la aplicación un aviso en español que diga que Petri se ha parado, con un enlace "Volver a cargar" de al menos 44 px de alto. MUST NOT necesitar JavaScript propio.

#### Scenario: Módulo no disponible
- **WHEN** no se puede cargar el módulo WebAssembly
- **THEN** la página muestra el aviso y los enlaces siguen visibles

#### Scenario: Fallo durante la partida
- **WHEN** el host se detiene durante la partida
- **THEN** se ve "Petri se ha parado" y, al activar "Volver a cargar", Petri arranca de nuevo
