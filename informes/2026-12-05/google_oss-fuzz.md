# google/oss-fuzz

_Se revisaron los cambios: 41 commits, 300 archivos._

EN UNA LÍNEA: Actualización de la infraestructura de OSS-Fuzz para usar Ubuntu 24.04 por defecto y eliminación de herramientas obsoletas de indexado.

UTILIDAD: baja

## Qué es
OSS-Fuzz es un servicio y conjunto de herramientas desarrollado por Google para realizar pruebas automáticas continuas de seguridad (*fuzzing*) sobre librerías y proyectos de código abierto (en lenguajes como C, C++, Go, Rust, Java y Python).

## Qué cambió
- **Cambio de versión base:** El sistema base predeterminado pasó de Ubuntu 20.04 (*legacy*) a Ubuntu 24.04 en todas las imágenes Docker de compilación y ejecución.
- **Migración masiva de proyectos:** Cientos de proyectos integrados (como FFmpeg, Bitcoin Core, CUPS, Expat, Angle, entre otros) adaptaron sus Dockerfiles y archivos de configuración para usar etiquetas de Ubuntu 24.04.
- **Eliminación del indexador:** Se retiró el componente interno `indexer` (`infra/indexer/`), eliminando sus scripts, binarios, flujos de trabajo en GitHub Actions y dependencias asociadas.
- **Regla estricta en integración continua:** Las pruebas automáticas (`check_base_os.py`) ahora exigen obligatoriamente `base_os_version: ubuntu-24-04` para cualquier proyecto nuevo o modificado.
- **Protección contra ataques en revisiones (PRs):** `infra/pr_helper.py` agregó validaciones de seguridad para evitar bloqueos por archivos YAML maliciosos (bombas de entidades o anidación excesiva), límites de tamaño en mensajes y un tope de hasta 20 proyectos por pull request.
- **Nuevas integraciones:** Se añadió el proyecto `dav2d` y se aplicaron ajustes de compilación para sanitizadores (MSan) en proyectos como LLVM y AVM.

## Cosas útiles
- **Ejemplo de parser YAML seguro:** En `infra/pr_helper.py` hay una función (`_parse_project_yaml`) que muestra cómo analizar archivos YAML en Python protegiéndose contra ataques de denegación de servicio (alias y profundidad excesiva).
- **Plantillas Docker de compilación:** Ejemplos actualizados en `infra/templates.py` sobre cómo preparar contenedores de compilación con herramientas como Clang, Make y sanitizadores de memoria en Ubuntu 24.04.

## Avisos
- **Requisitos:** Requiere Docker y el conjunto de compiladores Clang/LLVM.
- **Licencia:** Apache 2.0.
- **Ruptura de compatibilidad:** Los proyectos que dependan del entorno antiguo (Ubuntu 20.04) ya no son aceptados para cambios o nuevas integraciones.
- **Costos y límites:** Aunque los scripts son libres, el servicio continuo completo de OSS-Fuzz está pensado para correr sobre la infraestructura de Google Cloud y requiere postular proyectos de código abierto elegibles.

## ¿Sirve para sus proyectos?
No. Este repositorio está enfocado exclusivamente en pruebas continuas de seguridad y detección de fallos de memoria en software base. No ofrece modelos de IA, conectores de APIs de lenguaje, utilidades para desarrollo de aplicaciones web ni herramientas de automatización de flujos de trabajo personales.
