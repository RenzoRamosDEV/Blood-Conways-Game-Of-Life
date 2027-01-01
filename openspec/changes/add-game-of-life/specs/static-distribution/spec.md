# Spec Delta

## Purpose

Define qué código contiene el proyecto y cómo se genera, comprueba, publica y documenta su sitio estático.

## ADDED Requirements

### Requirement: Código propio en Blood
Todo el código propio SHALL ser Blood 0.0.28, con la versión fijada en el proyecto, y depender solo de `std` y paquetes oficiales de Blood. Las únicas excepciones versionadas MUST ser un `index.html` sin más lógica que la línea que calla el vídeo al cerrarlo y el YAML del workflow.

#### Scenario: Revisión de archivos versionados
- **WHEN** se listan los archivos versionados de la aplicación
- **THEN** no hay fuentes Rust, Go, C, TypeScript, JavaScript, WGSL ni scripts de shell, ni archivos de npm o bundlers

#### Scenario: Página sin lógica
- **WHEN** se revisa `index.html`
- **THEN** su único JavaScript en línea es la línea que para y rebobina el vídeo al cerrar su modal, no hay atributos de eventos y solo carga el host oficial

### Requirement: Generación de dist
Un programa Blood SHALL generar `dist/` con `index.html`, la letra, los iconos, la imagen social, el vídeo, el módulo WebAssembly, los archivos del host oficial y los avisos de licencia. MUST NOT incluir el sombreador de WebGPU, para que el host dibuje con Canvas 2D. Los archivos del host MUST salir de los paquetes fijados en el lockfile. `dist/` MUST NOT versionarse.

#### Scenario: Generación completa
- **WHEN** se ejecuta el programa con el módulo compilado y los paquetes descargados
- **THEN** `dist/` contiene todos los archivos necesarios para servir la aplicación y ninguno obsoleto de una ejecución anterior

#### Scenario: Falta una entrada
- **WHEN** falta el módulo compilado, un archivo propio o un archivo del host
- **THEN** el programa termina con código distinto de cero y nombra el archivo que falta

#### Scenario: Caché alternativa
- **WHEN** está definida la variable `BLOOD_PKG_CACHE`
- **THEN** los archivos del host se leen de esa caché

### Requirement: Rutas relativas
El sitio SHALL usar rutas relativas para sus recursos y funcionar en la raíz de un dominio o en un subdirectorio. Los metadatos para redes sociales SHALL usar la URL absoluta publicada.

#### Scenario: Subdirectorio
- **WHEN** se sirve `dist/` bajo `/Blood-Conways-Game-Of-Life/`
- **THEN** la aplicación arranca y la única petición fallida es la de `ui.wgsl`, donde el navegador tiene WebGPU

### Requirement: Publicación automatizada
El workflow SHALL instalar Blood 0.0.28, ejecutar tests, check y lint, compilar, generar `dist/` y publicarlo en GitHub Pages. Un fallo en cualquier paso MUST impedir la publicación.

#### Scenario: Comprobación fallida
- **WHEN** falla un test, el check o el lint
- **THEN** no se publica nada

#### Scenario: Ejecución correcta
- **WHEN** todos los pasos terminan bien y Pages está habilitado
- **THEN** se publica el `dist/` generado en esa ejecución

### Requirement: Documentación
El README SHALL explicar qué es el proyecto, cómo compilarlo, probarlo y desplegarlo, y qué versión del compilador usa.

#### Scenario: Copia limpia
- **WHEN** se siguen las instrucciones del README en una copia limpia con las herramientas indicadas
- **THEN** los tests pasan y se obtiene un `dist/` que funciona
