# NVIDIA/cosmos

_Se revisaron los cambios: 1 commits, 1 archivos._

EN UNA LÍNEA:
Se actualizó la documentación de NVIDIA Cosmos para añadir enlaces a contenedores de despliegue optimizados (Cosmos3 NIM) y a una plantilla para crearlos.

UTILIDAD:
Baja

## Qué es
NVIDIA Cosmos es una plataforma abierta creada por NVIDIA que incluye modelos de mundo, conjuntos de datos y herramientas para desarrollar "IA Física" (aplicada a robots, vehículos autónomos e infraestructura inteligente).

## Qué cambió
Solo cambió el documento principal (`README.md`):
- Se modificó la tabla de primeros pasos para reemplazar la mención genérica de una API compatible con OpenAI por motores de inferencia específicos (vLLM, vLLM-Omni, TensorRT-LLM).
- Se añadieron enlaces directos para desplegar usando **Cosmos3 NIM** (un contenedor prefabricado y optimizado para generación o razonamiento).
- Se añadió un enlace a **Cosmos3 NIM Recipe** (una plantilla de código abierto para que el usuario construya su propio contenedor optimizado).

## Cosas útiles
- Enlaces en la tabla del README para ver el modelo funcionando sin instalar nada (a través de la web `build.nvidia.com` para generación de video y razonamiento visual).
- Guías y recetas para correr inferencia usando herramientas populares como vLLM, Diffusers o Transformers.
- Plantilla (*Cosmos3 NIM Recipe*) para empaquetar modelos en contenedores de despliegue.

## Avisos
- **Requisitos de hardware:** Ejecutar estos modelos o contenedores en local requiere tarjetas gráficas (GPUs) potentes de NVIDIA (*sin confirmar* los requisitos exactos de memoria en este texto).
- **Costos y licencias:** El uso de contenedores NVIDIA NIM en entornos reales suele requerir cuentas empresariales o acuerdos de licencia específicos de NVIDIA (*sin confirmar* las condiciones exactas de esta versión).
- **Alcance del cambio:** Este cambio no agrega código ni funciones nuevas al repositorio, solo modifica enlaces informativos en el texto.

## ¿Sirve para sus proyectos?
No. 
Tus proyectos se centran en aplicaciones web, automatizaciones y conectores de bajo costo o gratuitos. Cosmos está pensado para IA física (robótica y visión de simulación), lo cual es innecesario para páginas web o flujos de trabajo convencionales y demanda servidores con GPUs de alto costo.
