# NVIDIA/cosmos

_Se revisaron los cambios: 6 commits, 112 archivos._

EN UNA LÍNEA: Actualización del entorno de modelos físicos de NVIDIA que mejora la ayuda de coordenadas en consola, permite reanudar tareas de inferencia y ajusta la compatibilidad con controladores gráficos.

UTILIDAD: Baja

## Qué es
Es una plataforma de NVIDIA pensada para "IA física", robótica y vehículos autónomos. Proporciona modelos de inteligencia artificial capaces de simular mundos en video, predecir movimientos de robots y razonar sobre imágenes o videos usando visión por computadora.

## Qué cambió
* **Reanudar tareas (`--resume`):** Se añadió y documentó la opción `--resume` para continuar procesos de generación de video e inferencia interrumpidos en el mismo directorio sin tener que recalcular todo desde cero.
* **Compatibilidad de controladores gráficos:** Los scripts de ejecución ya no borran a ciegas la variable del sistema `LD_LIBRARY_PATH`, permitiendo que se mantengan las librerías de compatibilidad de CUDA necesarias en ciertos servidores.
* **Ayuda sobre coordenadas espaciales:** El comando `cosmos vlm --help` ahora explica cómo pedirle al modelo que localice objetos mediante coordenadas normalizadas del 0 al 1000 (donde 0,0 es la esquina superior izquierda).
* **Descargas más ligeras al instalar complementos:** La herramienta de instalación ahora omite descargar archivos gigantes de Git LFS por defecto (`GIT_LFS_SKIP_SMUDGE=1`).
* **Pruebas de segmentación:** Se añadió una herramienta (`validate_segmentation.py`) para verificar la consistencia de máscaras de segmentación (SAM2) frente a datos oficiales de referencia.
* **Actualización del framework base:** Se actualizó la versión fija de referencia del repositorio interno `cosmos-framework`.

## Cosas útiles
* **Convención de prompts para visión espacial:** La explicación de cómo pedir coordenadas (cajas delimitadoras `[x1, y1, x2, y2]` normalizadas de 0 a 1000) se puede copiar y reutilizar en cualquier otro proyecto donde uses modelos visuales para detectar elementos en pantalla o imágenes.
* **Manejo de reanudación de archivos:** La lógica para comprobar si un archivo de salida ya existe antes de volver a procesarlo sirve de referencia para scripts de automatización pesados.

## Avisos
* **Hardware inaccesible:** Los modelos requieren tarjetas gráficas NVIDIA profesionales muy potentes (muchos ejemplos piden GPUs con entre 24 GB y más de 90 GB de memoria de video, o incluso varias GPUs simultáneas tipo H100).
* **Acceso restringido:** Varios modelos y filtros de seguridad en Hugging Face requieren solicitar acceso y configurar un token (`HF_TOKEN`).
* **Instalación estricta:** Exige versiones muy concretas de herramientas (como Python 3.13, gestores de paquetes específicos como `uv` fijado en versiones exactas y contenedores Docker con soporte NVIDIA).
* **Licencia:** Utiliza licencias de NVIDIA (OpenMDW) que tienen condiciones de uso específicas para sus modelos y código.

## ¿Sirve para sus proyectos?
No. Sus proyectos consisten en aplicaciones web, automatizaciones y conectores de IA gratuitos o ligeros. NVIDIA Cosmos está enfocado exclusivamente en robótica avanzada, conducción autónoma y renderizado de física en video, lo cual requiere infraestructura en la nube o hardware empresarial sumamente costoso que no tiene aplicación práctica en flujos de trabajo web o automatizaciones cotidianas.
