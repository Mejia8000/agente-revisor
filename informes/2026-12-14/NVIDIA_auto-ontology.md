# NVIDIA/auto-ontology

_Se revisaron los cambios: 1 commits, 201 archivos._

EN UNA LÍNEA: Actualización visual y de diseño en la interfaz web de Auto Ontology con nuevos iconos, estilos estandarizados y soporte para filtrar etiquetas en el explorador de datos.

UTILIDAD: Baja

## Qué es
Auto Ontology es un sistema de NVIDIA desarrollado en Python para crear capas semánticas y razonamiento basado en grafos sobre bases de datos. Su objetivo es ayudar a que agentes y modelos de lenguaje (LLM) generen consultas SQL más precisas y obtengan mejor contexto.

## Qué cambió
- **Etiquetas en el backend:** El servidor ahora envía los identificadores de etiquetas (`tag_ids`) dentro de los datos del grafo de exploración (`fetch_data_exploration_graph`), permitiendo filtrar tablas directamente en el navegador sin requerir permisos de administrador.
- **Estandarización visual (diseño AO):** Se reemplazaron colores y estilos genéricos por las variables oficiales del sistema de diseño (tokens de color de NVIDIA, bordes, divisores y tipografías).
- **Nuevos iconos y componentes visuales:** Se añadieron más de diez iconos SVG nuevos (como actualizar, cuadrícula, alternar vistas, enfoque y alias).
- **Mejoras en el visualizador de grafos:** Se incorporaron programas WebGL personalizados (`NodeSquareProgram`) para dibujar tablas como cuadrados redondeados, un nuevo menú flotante de ajustes ("Settings") y tarjetas informativas flotantes para inspeccionar nodos y conexiones.
- **Ajustes en la cuenta de usuario:** La pantalla de perfil ahora permite el acceso a usuarios comunes (antes exigía rol de administrador para entrar) y adapta qué secciones muestra según los permisos.

## Cosas útiles
- **No hay modelos ni APIs de IA gratuitas incluidas** en este cambio.
- **Componentes de código reutilizables:**
  - `HighlightedMatch.tsx`: Componente de React útil para resaltar en amarillo/color las letras que coinciden con una búsqueda de texto.
  - `NodeSquareProgram.ts`: Shader en GLSL y WebGL para dibujar rectángulos redondeados con bordes si trabajas con la librería de grafos *Sigma.js*.

## Avisos
- **Requisitos:** Requiere un entorno con Python en el backend y Node.js con Next.js/React en el frontend (*sin confirmar* versiones mínimas a partir del fragmento).
- **Licencia:** Apache-2.0 (código abierto comercialmente utilizable).
- **Costos y límites:** El repositorio es gratuito, pero está pensado para infraestructura empresarial; no incluye créditos ni modelos de IA propios.
- **Riesgos:** La actualización modifica fuertemente estilos y clases CSS de la interfaz gráfica, lo que podría desalinear temas personalizados si ya tenías una instalación previa modificada.

## ¿Sirve para sus proyectos?
No. Tus proyectos están orientados a herramientas personales, automatizaciones y conectores sencillos con IA gratuita. Auto Ontology es una infraestructura empresarial muy pesada diseñada para gobernanza y modelado de datos a gran escala, y este cambio específico solo contiene retoques estéticos y de interfaz web que no aportan utilidad directa a tus flujos de trabajo.
