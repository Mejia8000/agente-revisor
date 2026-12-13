# NVIDIA/cosmos

_Se revisaron los cambios: 2 commits, 8 archivos._

EN UNA LÍNEA: NVIDIA Cosmos amplió su catálogo de recetas de entrenamiento/simulación y corrigió los comandos de Docker para evitar descargas repetidas de modelos pesados.

UTILIDAD: Baja

## Qué es
Es una plataforma de NVIDIA diseñada para "IA física", orientada a simulaciones del mundo real, robótica y vehículos autónomos mediante modelos de video y razonamiento visual.

## Qué cambió
* **Nuevas recetas y guías en la documentación:** Se agregaron enlaces a tutoriales sobre cómo generar simulaciones de fallos en robots, tareas de seguridad laboral en fábricas, preguntas y respuestas sobre videos de robots (con Qwen3-VL-8B) y técnicas de optimización de modelos (cuantización a formatos FP8 y NVFP4).
* **Mejoras en el despliegue con Docker:** En los archivos de ejecución para los servidores SGLang y vLLM-Omni, se añadieron configuraciones para reutilizar la carpeta de descargas de Hugging Face en la máquina local (evitando descargar modelos de varios gigabytes cada vez) y se incluyó la opción de desactivar los filtros de seguridad para que el servidor no falle por falta de permisos.

## Cosas útiles
* **Ejemplos de comandos Docker:** Si usas contenedores para correr modelos de IA con herramientas como vLLM o SGLang, los fragmentos modificados muestran cómo montar la caché local de Hugging Face (`-v "${HF_HOME:-$HOME/.cache/huggingface}:/root/.cache/huggingface"`) y pasar el token (`-e HF_TOKEN`) para no saturar la red ni descargar de más.

## Avisos
* **Hardware muy exigente:** Estos modelos de simulación y video físico requieren tarjetas gráficas (GPUs) de nivel empresarial (en los documentos se mencionan pruebas con NVIDIA H100).
* **Modelos con acceso restringido:** Algunos componentes y filtros de seguridad en Hugging Face requieren aprobación manual de NVIDIA; si no se tiene acceso, el servidor da error de autenticación (a menos que se apaguen explícitamente las reglas de seguridad).
* **Licencia:** El documento menciona la licencia OpenMDW-1.1; (sin confirmar) las limitaciones exactas para uso comercial o redistribución deben consultarse en sus términos originales.

## ¿Sirve para sus proyectos?
No. Sus proyectos están orientados a automatizaciones, aplicaciones web convencionales e IA gratuita con modelos propios o APIs. NVIDIA Cosmos está diseñado para robótica y simulación física avanzada, y requiere servidores con tarjetas gráficas de centros de datos de altísimo costo, por lo que queda fuera de un entorno personal o de bajo presupuesto.
