# google/comprehensive-rust

_Se revisaron los cambios: 1 commits, 1 archivos._

EN UNA LÍNEA: Es un curso de Google para aprender el lenguaje Rust que actualizó los comandos en su guía de instalación.

UTILIDAD: Baja

## Qué es
Es un repositorio con material educativo y cursos para enseñar el lenguaje de programación Rust, creado y utilizado por el equipo de Android en Google.

## Qué cambió
Se modificó la página de configuración de la sección de Rust avanzado ("unsafe deep dive"):
- Se corrigieron los comandos para instalar herramientas y ver el curso de manera local, cambiando `cargo install-tools` y `cargo serve` por `cargo xtask install-tools` y `cargo xtask serve`.
- Se agregó una nota aclarando que para ejecutar este proceso se requieren prerrequisitos listados en el archivo README principal, entre ellos la herramienta Bazel.

## Cosas útiles
- Instrucciones de consola para clonar y ejecutar el curso en tu propia computadora (`cargo xtask serve` para abrirlo en el navegador en `http://127.0.0.1:3000/`).
- No contiene modelos de IA, APIs gratuitas ni código reutilizable para apps web en este cambio.

## Avisos
- **Requisitos:** Requiere tener instaladas dependencias previas en tu equipo (mencionan explícitamente "Bazel" y las del README principal).
- **Costos y Licencia:** No se detallan en el texto mostrado (sin confirmar).
- **Riesgos:** Ninguno directo; es un cambio exclusivo de documentación interna del curso.

## ¿Sirve para sus proyectos?
No. Es un curso de texto para aprender a programar en Rust. No es una herramienta, conector ni plantilla lista para usar con modelos de inteligencia artificial, desarrollo directo de aplicaciones web ni tareas de automatización.
