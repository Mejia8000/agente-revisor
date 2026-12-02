# NVIDIA/NemoClaw

_Se revisaron los cambios: 5 commits, 67 archivos._

EN UNA LÍNEA: NVIDIA actualizó NemoClaw para parchar una biblioteca (cross-spawn), mejorar la seguridad de auditoría de paquetes y no afirmar que un entorno de agente se creó sin comprobarlo.

UTILIDAD: baja

## Qué es
Hechos:
- NemoClaw es un repositorio de NVIDIA con 23,134 estrellas.
- Su descripción dice que sirve para ejecutar agentes como Hermes, LangChain Deep Agents y OpenClaw de forma más segura dentro de NVIDIA OpenShell con inferencia gestionada.
- Incluye código para crear y destruir entornos aislados (sandboxes), revisar paquetes de Node.js (npm), construir imágenes Docker y manejar credenciales.

Suposiciones:
- Ninguna sin confirmar.

## Qué cambió
Hechos (según los archivos mostrados):
- Se cambió la biblioteca `cross-spawn` de la versión 7.0.6 a la 7.1.0 en muchos archivos de configuración y bloqueo (package.json, package-lock.json, Dockerfile, archivos de caché de npm). El motivo escrito en el repositorio es prevenir inyección de comandos al iniciar archivos por lotes de Windows (aviso GHSA-ghv9-86vm-4v8m).
- Se actualizaron sumas de control SHA-256 de los archivos de bloqueo de OpenClaw en Dockerfiles y scripts de instalación.
- Se agregaron excepciones de auditoría para el paquete `tar` versión 7.5.22 (aviso GHSA-25mm-r35j-6hgm), con decisión "no afectado" y fecha de expiración 29 de diciembre de 2026.
- Se agregó código para que, al destruir un entorno, se muestre la ubicación de una posible copia de seguridad sin afirmar que esa copia esté verificada.
- Se cambió el mensaje al crear entornos: ya no dice que el entorno se creó ni que alcanzó "Ready" si no hay una identidad exacta y confirmada.
- Se agregó una función para probar imágenes base de Docker sin registrar la salida del contenedor en los registros del programa.
- Se actualizó el archivo de política de auditoría de npm (`ci/reviewed-npm-audit.json`) con nuevas sumas de control de bloqueo.
- Se agregaron y actualizaron pruebas automáticas para estos cambios.

Suposiciones:
- Que la versión 7.1.0 de `cross-spawn` realmente corrige el problema en todos los casos: sin confirmar.
- Que las excepciones de `tar` son seguras porque los caminos de extracción no son síncronos: sin confirmar.

## Cosas útiles
- Código de ejemplo para redactar credenciales en registros (archivos `src/lib/security/redact.ts` y pruebas).
- Función `captureBaseImageProbe` para probar imágenes Docker de forma más segura.
- Reglas y ejemplos de auditoría de paquetes npm con bloqueos revisados (`ci/reviewed-npm-audit.json`, scripts de auditoría).
- Ejemplos de pruebas para flujos de creación y destrucción de entornos aislados.

Suposiciones:
- Que este código se puede copiar y usar en otros proyectos sin cambios importantes: sin confirmar.

## Avisos
- Requisitos: parece requerir Node.js 22.19 o superior, Docker, npm y cuentas de NVIDIA/OpenShell para algunas funciones.
- Licencia: se mencionan licencias MIT para algunas dependencias, pero no se muestra la licencia del repositorio completo.
- Costos: no se muestran costos en el material.
- Límites: las excepciones de auditoría expiran el 29 de diciembre de 2026.
- Riesgos: al destruir entornos, el programa advierte que no verifica si una copia de seguridad existe o está intacta; el usuario debe revisarla manualmente antes de borrar nada.

Suposiciones:
- Que el repositorio es gratuito para uso personal: sin confirmar.

## ¿Sirve para sus proyectos?
No. Este repositorio es una plataforma grande de NVIDIA para ejecutar agentes de IA dentro de entornos gestionados de OpenShell. No está diseñado como una librería simple para conectores a APIs gratuitas, modelos propios, apps web o automatizaciones personales. Aunque tiene piezas de código reutilizables (redacción de secretos, auditoría de npm), instalarlo y usarlo requiere infraestructura compleja que no encaja con proyectos personales ligeros.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
