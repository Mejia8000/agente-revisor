# NVIDIA/NemoClaw

_Se revisaron los cambios: 2 commits, 95 archivos._

EN UNA LÍNEA: Actualización interna de seguridad que migra la herramienta de descompresión a `tar 8.1.0` y bloquea enlaces peligrosos en las copias de seguridad.
UTILIDAD: Baja

## Qué es
NVIDIA NemoClaw es un entorno diseñado para ejecutar agentes de inteligencia artificial (como OpenClaw o Hermes) dentro de contenedores protegidos (NVIDIA OpenShell) con inferencia controlada.

## Qué cambió
* **Actualización de la librería `tar`:** Se pasó de la versión 7 a la versión 8.1.0 en todo el sistema para resolver avisos de vulnerabilidades de seguridad.
* **Limpieza de dependencias:** Se eliminaron paquetes antiguos que ya no se necesitan con la nueva versión de tar (como `minipass`, `minizlib`, `chownr` y `yallist`).
* **Protección en copias de seguridad:** Se modificó la validación de respaldos de OpenClaw para rechazar enlaces duros (*hardlinks*) cuyas rutas sean carpetas padre o hijas del archivo original, evitando posibles manipulaciones maliciosas de archivos.
* **Ajuste de código y pruebas:** Se actualizaron los scripts de construcción de imágenes Docker, flujos de integración continua (CI) y archivos de bloqueo de dependencias (`package-lock.json`).

## Cosas útiles
* No incluye modelos de IA ni APIs gratuitas nuevas.
* Para quien trabaje con Node.js, en `scripts/lib/managed-tar8.mts` y `scripts/lib/npm-tar8-migration.mts` hay ejemplos de código reutilizables sobre cómo migrar llamadas de la librería `tar` antigua a la API moderna basada en flujos y promesas de `tar 8`.

## Avisos
* **Requisitos:** La librería `tar 8.1.0` exige Node.js versión 22 o superior.
* **Licencias:** El repositorio usa licencia Apache-2.0 y el componente `tar` utiliza BlueOak-1.0.0.
* **Costos:** El código es abierto, pero la inferencia gestionada dentro de la infraestructura empresarial de NVIDIA podría acarrear costos comerciales (sin confirmar).

## ¿Sirve para sus proyectos?
No. Son cambios de mantenimiento interno y seguridad para la infraestructura de contenedores de NVIDIA. No ofrece conectores para APIs gratuitas, modelos descargables ni herramientas prácticas directas para aplicaciones web o automatizaciones personales estándar.
