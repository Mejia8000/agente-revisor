# google/oss-fuzz

_Se revisaron los cambios: 3 commits, 5 archivos._

EN UNA LÍNEA: Se agregaron pruebas automáticas de seguridad para la librería Java Byte Buddy y se ajustaron configuraciones de Wasmer y libconfig.

UTILIDAD: Baja

## Qué es
OSS-Fuzz es un servicio y plataforma creada por Google para buscar fallos de programación y problemas de seguridad de forma continua y automática (técnica conocida como *fuzzing*) en proyectos de software libre.

## Qué cambió
* **Integración de Byte Buddy:** Se crearon los archivos necesarios (`Dockerfile`, `build.sh`, `project.yaml`) para empezar a probar de forma automática la librería de Java llamada *Byte Buddy*, usando la herramienta Maven 3.9.9 y detectores de errores de memoria (AddressSanitizer).
* **Ajuste en Wasmer:** Se añadieron parámetros técnicos (`allow_user_segv_handler`, `handle_sigill`, etc.) para controlar cómo el sistema detecta y maneja fallos críticos durante las pruebas.
* **Ajuste en libconfig:** Se quitó una dirección de correo de la lista de notificaciones automáticas.

## Cosas útiles
* Contiene ejemplos de configuración para Docker y scripts de consola (`build.sh`) que muestran cómo compilar proyectos Java con Maven para pruebas automatizadas.
* No incluye modelos de inteligencia artificial, APIs gratuitas ni código reutilizable para apps web.

## Avisos
* **Licencia:** El código de estas configuraciones usa la licencia Apache 2.0.
* **Requisitos:** Está pensado para ejecutarse dentro del sistema de Google o en entornos con Docker y herramientas avanzadas de análisis de código (como libFuzzer).
* **Límites:** No es un programa final ni una librería que puedas instalar directamente en tu aplicación, sino scripts de mantenimiento para la plataforma de pruebas.

## ¿Sirve para sus proyectos?
No. Este repositorio no contiene herramientas de inteligencia artificial, no ofrece APIs para conectar modelos, ni ayuda a crear aplicaciones web o automatizaciones generales. Su único objetivo es analizar la seguridad de proyectos de código abierto específicos.
