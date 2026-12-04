# NVIDIA/Megatron-LM

_Se revisaron los cambios: 4 commits, 40 archivos._

EN UNA LÍNEA: Actualización técnica en Megatron-LM que añade contenedores Docker para conversión de modelos, elimina gradientes ficticios exigiendo PyTorch 2.6 y optimiza FSDP.

UTILIDAD: Baja

## Qué es
Megatron-LM es un sistema de NVIDIA para investigación y entrenamiento de modelos de lenguaje e inteligencia artificial gigantescos repartidos entre clústeres de tarjetas gráficas profesionales (GPU).

## Qué cambió
- **Nuevas imágenes Docker y herramientas de conversión:** Se añadieron recetas de contenedores (`Dockerfile.fw_base` y `Dockerfile.bridge`) junto con scripts de validación (`bridge_source.py`, `run_conversion.py`) para empaquetar el entorno y convertir pesos de modelos de forma controlada.
- **Eliminación de gradientes de peso ficticios:** Al calcular gradientes en capas fusionadas, antes se generaban tensores de relleno (*dummy tensors*); ahora se devuelve `None`, lo que limpia el flujo de autograd y ahorra operaciones innecesarias.
- **Nuevo requisito mínimo de versión:** Ahora el paralelismo distribuido (`DistributedDataParallel`) exige obligatoriamente PyTorch versión 2.6.0 o superior para gestionar correctamente las llamadas cuando los gradientes devuelven `None`.
- **Caché en Megatron-FSDP:** Se agregó una caché (`_rank_range_cache`) para recordar las particiones asignadas a cada tarjeta gráfica sin tener que recalcularlas en cada paso.
- **Determinismo en pruebas de Mamba:** Se fijaron variables de entorno (`MAMBA_DETERMINISTIC`, `CAUSAL_CONV1D_DETERMINISTIC`) para que las pruebas matemáticas del modelo Mamba den resultados idénticos y repetibles.

## Cosas útiles
- **Script para validar paquetes (`import_check.py`):** Un script en Python ubicado en `docker/framework/common/import_check.py` que intenta importar todas las librerías instaladas en subprocesos aislados para verificar que ninguna esté rota. Es reutilizable en otros proyectos con contenedores.
- No hay modelos nuevos gratuitos para descargar ni APIs de consumo directo incluidas en esta actualización.

## Avisos
- **Requisitos exigentes:** Necesita PyTorch >= 2.6.0, entorno Linux, CUDA y tarjetas gráficas NVIDIA (muchas funciones y pruebas del código mencionan específicamente arquitectura Blackwell o Hopper).
- **Licencia:** Código bajo licencia Apache-2.0.
- **Límites de uso:** Los scripts de Docker aclaran que esta capa está diseñada solo para tareas de conversión y no reemplaza los entornos completos de entrenamiento tradicionales (*training recipes*).
- **Costos altos:** Está pensado para servidores con múltiples GPU de centro de datos, lo cual tiene un coste económico elevado si se alquila en la nube.

## ¿Sirve para sus proyectos?
No.
Megatron-LM está pensado para entrenar o convertir modelos masivos en supercomputadoras o clústeres de muchas GPU. Para proyectos personales orientados a conectar APIs gratuitas, crear aplicaciones web o automatizar flujos de trabajo, esta herramienta resulta excesivamente pesada, compleja e incompatible con presupuestos gratuitos o hardware doméstico.
