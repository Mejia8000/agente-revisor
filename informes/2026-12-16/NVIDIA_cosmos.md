# NVIDIA/cosmos

_Se revisaron los cambios: 9 commits, 220 archivos._

EN UNA LÍNEA: El repositorio NVIDIA/cosmos agregó pruebas, scripts de configuración y un kit de herramientas para ejecutar modelos de IA física en robots y sistemas autónomos.

UTILIDAD: baja

## Qué es
- NVIDIA Cosmos es una plataforma abierta de modelos, conjuntos de datos y herramientas para crear IA física (robots, vehículos autónomos, infraestructura inteligente), según la descripción del repositorio.
- Tiene 12.620 estrellas en GitHub.
- El material muestra cambios en muchos archivos de habilidades (skills) para inferencia, simulación, generación de medios y NIM.
- Se agregó un directorio nuevo llamado toolkit/ con una CLI llamada `cosmos`, gestión de plugins, configuración de endpoints y trabajos duraderos.

## Qué cambió
- Se agregaron scripts de prueba en .github/scripts/ para verificar habilidades de inferencia sin GPU ni red (por ejemplo: check_framework_skills.py, docker_server_test.py, framework_env_test.py, skill_contracts_test.py, trtllm_image_test.py).
- Se agregó el flujo de CI .github/workflows/check-skills.yml.
- Se agregaron skills/framework-env.sh y skills/run-framework.sh para gestionar el entorno de Cosmos Framework y ejecutar inferencia de un solo GPU.
- Se modificaron decenas de archivos en skills/ y evaluation/ para apuntar a una revisión específica de cosmos-framework (commit 301a6246d3fe9399a5caa7671017ef3ee5d3cc94) en lugar de la rama principal.
- Se agregó el comando export-prompts en evaluation/cosmos3/generator/paibench_c/paibench_c_helpers.py para extraer 600 prompts de tareas.
- Se corrigió un error tipográfico: "RSME" cambió a "RMSE" en evaluation/cosmos3/generator/paibench_c/README.md.
- Se modificó README.md para mencionar el Cosmos agent toolkit.

## Cosas útiles
- Scripts de prueba offline que no requieren GPU, red ni instalación de paquetes del sistema (sin confirmar que funcionen en todos los entornos).
- Script framework-env.sh para clonar y verificar una revisión específica de Cosmos Framework.
- Script run-framework.sh para ejecutar inferencia de video o imagen con un solo GPU.
- Script trtllm_image.py para construir solicitudes de imagen para TensorRT-LLM.
- Script trtllm-client.sh para preparar un entorno de cliente de TensorRT-LLM.
- Comando export-prompts para guardar los 600 prompts de generación en archivos individuales sin GPU.
- Directorio toolkit/ con CLI `cosmos`, catálogo de plugins, configuración de servidores de modelos, trabajos duraderos y trazas (sin confirmar utilidad para proyectos web simples).
- Modelos mencionados en el material: Cosmos3-Nano, Cosmos3-Edge, Cosmos3-Super y variantes FP8 (acceso probablemente restringido, sin confirmar costo).

## Avisos
- Requiere GPU NVIDIA y CUDA (el material menciona nvidia-smi, cu130, cu128, --gpus, TensorRT-LLM, vLLM, SGLang y Docker).
- Muchos modelos están en Hugging Face con acceso restringido (gated); se necesita HF_TOKEN y aceptar licencias (sin confirmar si todos son gratuitos).
- La instalación es compleja: requiere versiones específicas de uv (0.11.29), TensorRT-LLM, entornos virtuales y múltiples dependencias.
- Licencia de los archivos nuevos: OpenMDW-1.1 (vista en los encabezados de los scripts agregados).
- Algunos enlaces apuntan a commits específicos de repositorios de NVIDIA; no se confirma desde este material que estén disponibles públicamente.
- Está enfocado en IA física (robots, vehículos autónomos), no en desarrollo web general.

## ¿Sirve para sus proyectos?
No. Está diseñado para IA física (robots, vehículos autónomos, infraestructura inteligente) y requiere GPU NVIDIA, CUDA y modelos con acceso posiblemente restringido. Para proyectos personales con IA gratis, conectores a APIs, apps web y automatizaciones simples, es demasiado complejo y no es el enfoque principal del repositorio (sin confirmar que no se pueda adaptar de alguna forma limitada).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
