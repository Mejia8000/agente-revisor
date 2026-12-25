# google/perfetto

_Se revisaron los cambios: 250 commits, 300 archivos._

EN UNA LÍNEA:
Herramienta avanzada para medir, registrar y analizar el rendimiento detallado de programas y del sistema operativo (CPU, memoria y GPU) mediante trazas.

UTILIDAD:
Baja

## Qué es
Perfetto es un sistema de código abierto creado por Google que sirve para auditar el rendimiento interno de software. Permite registrar exactamente qué hace un programa o sistema operativo (en Android, Linux, C++, Rust o Chrome) en cada milisegundo, ver los datos en una interfaz web gráfica y consultar eventos usando lenguaje SQL.

## Qué cambió
- **Lanzamiento de la versión 60.0**: se convirtió el nuevo formato de almacenamiento interno (`TraceBufferV2`) en el estándar predeterminado.
- **Mejoras en el motor de consultas (PerfettoSQL / PipeSQL)**: se añadieron nuevas funciones analíticas (como `ARG_MAX`, cálculo de percentiles y ventanas de datos) y se optimizaron las uniones de tablas (`JOIN`) y filtros.
- **Exportación más ligera**: ahora permite exportar los datos analizados a formatos compatibles con Apache Arrow comprimidos con el algoritmo zstd (`arrow_zstd_tar`), ocupando entre 4 y 6 veces menos espacio.
- **Métricas de memoria y GPU**: se integraron contadores de memoria de grupos de control de Linux/Android (`memcg`) y nuevas tablas para inspeccionar tareas gráficas y de GPU (Vulkan).
- **Interfaz gráfica**: se integró el análisis de memoria dentro del panel "Memscope", se añadieron opciones para personalizar logotipos en la interfaz web y un complemento para abrir trazas desde Google Drive (por ahora para empleados de Google).
- **Eliminación de componentes antiguos**: se retiró el ejecutable independiente antiguo `traceconv` (ahora integrado en el procesador general) y la fuente de datos obsoleta `linux.inode_file_map`.

## Cosas útiles
- **Conexión con Python y análisis de datos**: los resultados de las mediciones se pueden exportar y consultar directamente con librerías gratuitas como Polars, PyArrow o DuckDB.
- **Plantillas de automatización para asistentes de IA**: incluye archivos de configuración y flujos de trabajo (*prompts* y scripts SQL bajo la carpeta `ai/`) para que herramientas de asistencia con IA puedan diagnosticar problemas de rendimiento automáticamente.

## Avisos
- **Licencia**: Código abierto bajo Licencia Apache 2.0 (gratuito para uso personal o comercial).
- **Costos**: Es completamente gratuito.
- **Requisitos técnicos**: Está pensado para entornos de bajo nivel (lenguajes C, C++, Rust, depuración en Android y Linux). Su configuración y conceptos requieren conocimientos avanzados de sistemas operativos.
- **Riesgos**: Los cambios entre versiones eliminaron funciones antiguas, por lo que comandos descontinuados pueden romper automatizaciones previas que dependieran de ellos.

## ¿Sirve para sus proyectos?
No.
Tus proyectos se enfocan en aplicaciones web, automatizaciones y conectores para APIs de inteligencia artificial. Perfetto es una herramienta técnica muy especializada diseñada para optimizar motores gráficos, controladores de hardware o servicios internos del sistema operativo. No aporta funciones para interactuar con modelos de IA, ni para crear interfaces web comunes, ni para automatizar tareas diarias.
