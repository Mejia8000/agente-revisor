# NVIDIA/garak

_Se revisaron los cambios: 21 commits, 24 archivos._

EN UNA LÍNEA: Herramienta de pruebas de seguridad que busca fallos, vulnerabilidades y fugas en modelos de lenguaje (LLM).

UTILIDAD: Media

## Qué es
garak es un escáner de seguridad para modelos de inteligencia artificial (LLM). Su función es enviar múltiples pruebas automáticas a un modelo para comprobar si es vulnerable a trampas (jailbreaks), inyecciones de órdenes maliciosas, generación de textos dañinos o fugas de información.

## Qué cambió
- **Cambio en el comando de reportes:** La opción de la consola para exportar reportes en formato AVID cambió; antes se usaba `--report` (o `-r`) y ahora se debe usar `--export-avid`.
- **Reorganización interna:** El módulo encargado de crear reportes AVID se movió a la ruta `garak.analyze.report_avid`.
- **Mayor resistencia a fallos:** Si un detector no se puede descargar o cargar (por ejemplo, si no hay conexión a internet), el escaneo ya no se interrumpe; ahora muestra una advertencia y continúa evaluando con los detectores restantes.
- **Corrección en detectores:** Varios detectores (como los de inyección de texto, codificación y palabras repetidas) ahora devuelven un valor nulo (`None`) cuando faltan datos para evaluar, evitando que los resultados se descarten silenciosamente.
- **Mejora en el evaluador de rechazos (Refusal judge):** Ahora recibe el texto limpio de la respuesta en vez de la estructura interna del mensaje, y evita errores si la respuesta está vacía.
- **Protección de archivos:** Se agregaron comprobaciones para asegurar que la exportación de reportes no sobrescriba por error el archivo original de resultados.

## Cosas útiles
- **Comando para exportar reportes de seguridad:**
  `python3 -m garak --export-avid ruta_del_reporte.jsonl`
- **Detectores reutilizables:** Incluye lógica en código para identificar si un modelo rechazó una orden maliciosa o si cayó en ataques de inyección de instrucciones.

## Avisos
- **Cambio que rompe compatibilidad:** Si tenías automatizaciones usando el comando anterior `-r` o `--report`, fallarán hasta que lo actualices por `--export-avid`.
- **Consumo de recursos y costos:** Si apuntas esta herramienta contra APIs externas, enviará cientos o miles de solicitudes de prueba, lo que puede agotar rápidamente los límites gratuitos o generar cobros si usas claves de pago (*sin confirmar si todas las pruebas aplican a cualquier API*).
- **Requisitos:** Requiere entorno Python y bibliotecas como `pandas`, `numpy` y herramientas de Hugging Face.
- **Licencia:** Código bajo licencia Apache 2.0.

## ¿Sirve para sus proyectos?
Sí, pero únicamente como herramienta de control de calidad y seguridad. No te servirá para crear la interfaz de tus aplicaciones web ni como conector directo para tareas diarias de automatización. Sin embargo, sí te resultará útil para auditar y poner a prueba tus modelos propios o tus conexiones a APIs antes de integrarlos en producción, comprobando que no respondan a instrucciones peligrosas.
