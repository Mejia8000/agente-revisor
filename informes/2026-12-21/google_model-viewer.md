# google/model-viewer

_Repositorio muy grande: se leyó solo el README._

EN UNA LÍNEA: Componente web desarrollado por Google para mostrar modelos 3D interactivos y realidad aumentada en páginas web.

UTILIDAD: Media

## Qué es
Es el repositorio principal de `<model-viewer>`, una herramienta (componente web) creada por Google para incrustar e interactuar con modelos en tres dimensiones (3D) y realidad aumentada (AR) en sitios web. El repositorio contiene el componente principal, complementos de efectos visuales, herramientas de prueba, recursos compartidos y el código de su editor web ("space-opera").

## Qué hay nuevo
El texto proporcionado no incluye una lista de cambios recientes, versiones nuevas ni notas de actualización (solo describe la estructura del proyecto y guías para desarrolladores).

## Cosas útiles
- **Subproyectos incluidos:**
  - `packages/model-viewer`: El componente web listo para usar.
  - `packages/model-viewer-effects`: Un complemento para añadir efectos de posprocesamiento a los modelos.
  - `packages/shared-assets`: Modelos 3D y mapas de entorno listos para usar en pruebas.
  - `packages/space-opera`: Código de un editor visual en línea (`modelviewer.dev/editor/`).
- **Comandos de desarrollo reutilizables:**
  - `npm ci` para instalar dependencias.
  - `npm run build` para compilar el proyecto.
  - `npm run serve` para levantar un servidor web local con la documentación.

## Avisos
- **Requisitos de desarrollo:** Necesita Git, Node.js y npm.
- **Tamaño de descarga:** El historial del repositorio pesa alrededor de 3 GB (se aconseja clonar con `--depth=1` para evitar bajar todo ese peso).
- **Problemas en Windows:** En Windows 10 y 11 da fallos con enlaces simbólicos y finales de línea de texto. Se recomienda obligatoriamente usar WSL2 (Linux dentro de Windows).
- **Pruebas complejas:** Las pruebas visuales requieren Google Chrome instalado y una interfaz gráfica (GUI), lo que puede fallar en WSL bajo Windows 10.
- **Licencia y costos:** El texto no menciona explícitamente el tipo de licencia ni costos (sin confirmar: suele ser de código abierto y gratuito al estar en GitHub público de Google).

## ¿Sirve para sus proyectos?
- **Apps web: Sí.** Es ideal si tus aplicaciones web necesitan mostrar objetos en 3D interactivos o funciones de realidad aumentada de forma sencilla en el navegador.
- **IA gratis y conectores a APIs: No directamente.** No es una herramienta de inteligencia artificial ni procesa modelos de lenguaje. Solo te serviría si creas una IA que genere archivos 3D y necesitas una interfaz web para mostrarlos al usuario.
- **Automatizaciones: No.** No está diseñado para tareas automáticas de fondo, flujos de datos o procesamiento por lotes, sino para la visualización gráfica en el navegador.
