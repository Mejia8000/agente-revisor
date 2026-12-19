# google/oss-fuzz

_Se revisaron los cambios: 1 commits, 3 archivos._

EN UNA LÍNEA: Se añadió el proyecto de código abierto "RustFS" al sistema de pruebas automáticas de seguridad de Google (OSS-Fuzz).

UTILIDAD: Baja

## Qué es
OSS-Fuzz es una plataforma gratuita de Google que busca de forma continua errores y vulnerabilidades en programas de código abierto usando una técnica llamada *fuzzing* (que consiste en enviar datos aleatorios o inesperados para ver si el programa falla).

## Qué cambió
Se agregaron tres archivos de configuración (`Dockerfile`, `build.sh` y `project.yaml`) para integrar el proyecto "RustFS":
- Configura un contenedor con Linux (Ubuntu 24.04), Rust en versión *nightly* y paquetes necesarios (`cmake`, `protobuf-compiler`, entre otros).
- Añade un script que compila las pruebas de seguridad con `cargo fuzz`, ajustando el uso de memoria para evitar que falle por falta de memoria RAM.
- Define que se usará el motor de pruebas *libfuzzer* con detección de problemas de memoria (*address sanitizer*).

## Cosas útiles
- **Ejemplo de script de compilación:** El archivo `build.sh` sirve como ejemplo de cómo configurar `cargo-fuzz` en Rust para entornos con memoria limitada (usando parámetros como `-Ccodegen-units=16` y reduciendo optimizaciones).
- *(No hay modelos de IA, APIs gratuitas ni herramientas directas para apps en este cambio).*

## Avisos
- **Requisitos:** Requiere Docker y Rust en su versión *nightly*.
- **Licencia:** Los archivos añadidos están bajo la licencia libre Apache 2.0.
- **Riesgos y límites:** Como indica el propio script, compilar estas pruebas en servidores automáticos puede agotar la memoria RAM si no se limitan los hilos o unidades de compilación.
- **Costos:** Ninguno, es software libre.

## ¿Sirve para sus proyectos?
No. Este cambio es únicamente una configuración interna para que Google revise automáticamente los fallos de un proyecto externo específico llamado RustFS. No aporta modelos de IA, no tiene conectores a APIs externas, ni ofrece utilidades para apps web o automatizaciones personales.
