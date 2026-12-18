# NVIDIA/NemoClaw

_Se revisaron los cambios: 7 commits, 39 archivos._

EN UNA LÍNEA: NVIDIA NemoClaw renueva su asistente de configuración en terminal con animaciones y atajos, actualiza su telemetría a la versión 6.0 y mejora el diagnóstico de pruebas.

UTILIDAD: Baja

## Qué es
NemoClaw es una herramienta desarrollada por NVIDIA diseñada para ejecutar agentes de inteligencia artificial (como OpenClaw o Hermes) dentro de entornos cerrados y seguros (sandboxes) usando NVIDIA OpenShell y motores de inferencia.

## Qué cambió
* **Nuevo diseño del asistente en terminal (`onboard`):**
  * Se añadió un logotipo animado del "ojo" de NVIDIA y efectos visuales usando caracteres Braille y líneas de progreso.
  * Muestra una barra lateral o riel con los pasos ya respondidos para no perder el contexto.
  * Mejoras al escribir: ahora admite pegar texto, mover el cursor con las flechas, inicio/fin, borrar palabras con atajos (Ctrl+W, Ctrl+U) y saltar pasos opcionales.
  * Menús más prácticos: permite filtrar listas largas presionando la tecla `/` y elegir opciones rápidamente con las teclas del 1 al 9 en listas cortas.
  * Opciones más simples: por defecto ofrece Docker y Podman locales; simplifica los nombres técnicos de las imágenes de contenedores para que sean más legibles.
  * Deja un resumen final ("recibo") visible en la consola cuando termina el proceso.
* **Modo sin animaciones:** Si se detecta la variable `REDUCED_MOTION` o entornos de pruebas (`CI`), se apagan las animaciones para evitar parpadeos y ahorrar recursos.
* **Telemetría 6.0:**
  * Se actualizó la estructura de datos que la herramienta recopila. Ahora detecta automáticamente el dominio del proveedor de IA (usando la lista de dominios públicos) en lugar de una lista fija de empresas.
  * Los datos de hardware y sistema operativo se limpian y envían en texto plano estandarizado (hasta 128 caracteres).
* **Diagnóstico de pruebas (CI):** Si una prueba con hardware falla, ahora se guardan los últimos 32 KB de registros del contenedor para poder revisar el error antes de que se borre.

## Cosas útiles
* **No hay modelos ni APIs gratuitas nuevas** en esta actualización.
* **Ideas de código reutilizables (en Rust):**
  * Lógica para interfaces de consola avanzadas con `ratatui` (cómo implementar un filtro con `/`, edición de cursor en línea y soporte para pegar texto).
  * Uso de la librería `psl` (Public Suffix List) para extraer dominios principales limpios a partir de URLs completas.

## Avisos
* **Envío de datos (Telemetría):** El programa envía métricas a NVIDIA al terminar ciertas acciones (incluye qué dominio de IA usas, sistema operativo y tipo de procesador, aunque no envía contraseñas, claves API ni nombres de usuario). *(Sin confirmar: cómo desactivar completamente este envío mediante variables de entorno).*
* **Requisitos:** Requiere entornos basados en contenedores (Docker o Podman) y está optimizado principalmente para equipos con hardware NVIDIA.

## ¿Sirve para sus proyectos?
**No.** Esta actualización no incluye funciones aplicables a proyectos personales comunes, automatizaciones ligeras ni aplicaciones web. Los cambios son exclusivos del asistente visual de instalación de NemoClaw, ajustes de telemetría interna y correcciones para las pruebas automáticas del repositorio.
