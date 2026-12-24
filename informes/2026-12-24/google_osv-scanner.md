# google/osv-scanner

_Se revisaron los cambios: 2 commits, 9 archivos._

EN UNA LÍNEA: osv-scanner es una herramienta de Google que busca vulnerabilidades conocidas en las librerías que usan tus programas.

UTILIDAD: media

## Qué es
Hechos:
- Es un escáner de vulnerabilidades escrito en el lenguaje Go.
- Usa la base de datos pública de https://osv.dev para revisar si las dependencias de un proyecto tienen problemas de seguridad conocidos.
- Tiene 11,870 estrellas en su repositorio.
- La versión más reciente mostrada es la 2.8.1.

## Qué cambió
Hechos:
- Se corrigió un cierre inesperado al iniciar en computadoras Mac con chip M5.
- Ahora encuentra paquetes de archivos de configuración personalizados incluso cuando el ecosistema no tiene un tipo PURL.
- Reporta resultados de archivos de bloqueo legibles incluso si otra ruta falla al extraer información.
- Mejora la validación de varios patrones de exclusión (--x-exclude).
- Evita fallos al leer archivos dañados o ilegibles en análisis de Rust, código vendido y archivos yarn.lock o Gemfile.lock.
- Corrige problemas con dependencias de desarrollo en pnpm v9 y con paquetes NuGet de MSBuild para reducir falsas alarmas.
- Se actualizó el número de versión de 2.8.0 a 2.8.1 en archivos de prueba, documentación y flujos de GitHub Actions.
- Se agregó la librería Ruby "bigdecimal" a los archivos de documentación para compilar con Ruby 4.

Suposiciones:
- Que estas correcciones eliminan por completo los errores mencionados (sin confirmar).

## Cosas útiles
- Herramienta que puede ejecutarse con Docker o como acción de GitHub para escanear automáticamente solicitudes de extracción y programaciones semanales.
- Soporta archivos de configuración personalizados (osv-scanner.json).
- Incluye ejemplos de flujos de trabajo de GitHub Actions en la documentación.

Suposiciones:
- Que todos los ejemplos de código se pueden reutilizar sin cambios (sin confirmar).
- Que la herramienta es completamente gratuita (sin confirmar, porque el material no muestra la licencia ni los costos).

## Avisos
- Está escrito en Go; puede requerir instalar Go o usar Docker para ejecutarlo (sin confirmar requisitos exactos porque el material no los detalla).
- Depende de la base de datos de osv.dev; si ese servicio falla o tiene datos incompletos, el escáner puede no detectar todo (sin confirmar).
- No se muestra la licencia ni los costos en el material proporcionado (sin confirmar si es gratis o tiene límites de uso).
- Puede generar falsos positivos o falsos negativos; el changelog menciona correcciones para reducir falsas alarmas en NuGet, pero no elimina el riesgo (sin confirmar).
- No es una herramienta de inteligencia artificial ni de modelos propios; solo revisa dependencias de software (sin confirmar, es una inferencia a partir de la descripción).

## ¿Sirve para sus proyectos?
Sí, en parte: sirve para revisar dependencias en apps web y automatizaciones, pero no ayuda directamente con proyectos de IA gratis, conectores a APIs o modelos propios, porque esta herramienta solo busca problemas de seguridad en paquetes de software.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
