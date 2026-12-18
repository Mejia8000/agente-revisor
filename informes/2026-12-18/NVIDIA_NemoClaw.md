# NVIDIA/NemoClaw

_Se revisaron los cambios: 9 commits, 55 archivos._

EN UNA LÍNEA: Sistema de NVIDIA para desplegar agentes de IA en entornos aislados y seguros, que ahora facilita la configuración de contenedores y añade modos rápidos para servidores DGX.

UTILIDAD: Baja

## Qué es
NemoClaw es una herramienta de línea de comandos de NVIDIA diseñada para configurar y ejecutar agentes autónomos de inteligencia artificial (como OpenClaw, Hermes o Pi) dentro de contenedores seguros (Docker o Kubernetes). Permite conectar estos agentes tanto a modelos locales (mediante Ollama, llama.cpp, vLLM) como a proveedores de modelos en la nube.

## Qué cambió
- **Selección automática de contenedores:** El asistente de configuración interactivo (`onboard`) ahora detecta y asigna automáticamente la imagen de contenedor adecuada para cada agente y motor de inferencia (vLLM, Ollama, llama.cpp, NIM), evitando tener que buscar y escribir identificadores largos manualmente.
- **Modo Express para servidores DGX:** Se añadió el comando rápido `--express`, que detecta si el equipo es un servidor especializado de NVIDIA (DGX Spark o DGX Station con GPUs GB10 o GB300) y deja todo listo automáticamente con modelos locales Nemotron.
- **Mensajes de error más claros:** Si la herramienta no puede conectarse a Docker o Podman, ahora muestra exactamente qué archivo de conexión falló y sugiere si el problema es falta de permisos de usuario o si el servicio está apagado.
- **Mejoras de estabilidad en disco:** Advierte claramente si el disco duro se queda sin espacio al guardar configuraciones, evita errores si un archivo de receta supera 1 MB y avisa antes de volver a descargar modelos en formato GGUF si estos se borraron de la caché.
- **Caché para modelos Qwen:** Añadida optimización interna para reutilizar archivos del modelo Qwen 3.6 en entornos de prueba con GPUs RTX.

## Cosas útiles
- **Soporte de motores locales gratis:** Permite orquestar directamente herramientas gratuitas como Ollama y llama.cpp (para modelos en formato `.gguf`).
- **Comandos directos:** Uso de `nemoclaw onboard` para crear archivos de despliegue mediante un cuestionario interactivo en la terminal.
- **Modelos referenciados:** Compatibilidad documentada con modelos abiertos como `Qwen3.6-35B-A3B-NVFP4` y la familia `NVIDIA-Nemotron-3`.

## Avisos
- **Requisitos de sistema:** Requiere tener instalado y corriendo Docker o Podman en Linux, macOS o Windows (bajo WSL2).
- **Hardware exigente:** Gran parte de las novedades (modo Express y perfiles de hardware) están pensadas exclusivamente para servidores de gama empresarial de NVIDIA (DGX), no para ordenadores personales estándar.
- **Licencia:** Código abierto bajo licencia Apache 2.0.
- **Límites:** El asistente para imágenes locales exige que el motor de contenedores tenga activado el almacenamiento por identificador seguro (`digest`), lo que en Docker Desktop puede requerir activar manualmente el sistema *containerd*.

## ¿Sirve para sus proyectos?
**No.** 
Para proyectos personales basados en APIs gratuitas, pequeñas aplicaciones web y automatizaciones, esta herramienta añade demasiada complejidad innecesaria. NemoClaw está orientada a la infraestructura empresarial, aislamiento estricto mediante contenedores y hardware de muy alto rendimiento de NVIDIA. Para tus objetivos es mucho más rápido y sencillo conectar tus aplicaciones web directamente a las APIs (mediante scripts o librerías estándar) o usar Ollama de forma directa en tu equipo.
