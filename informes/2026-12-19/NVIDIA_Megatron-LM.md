# NVIDIA/Megatron-LM

_Se revisaron los cambios: 5 commits, 12 archivos._

EN UNA LÍNEA: Megatron-LM añade una plantilla de entrenamiento para el modelo visual Gemma 4 de 26B en 8 tarjetas H100 y una alerta de seguridad sobre PyTorch.
UTILIDAD: Baja

## Qué es
Es un sistema creado por NVIDIA para entrenar y ajustar modelos de inteligencia artificial muy grandes repartiendo la carga de trabajo entre muchas tarjetas gráficas (GPUs) de alto rendimiento.

## Qué cambió
* **Entrenamiento para Gemma 4 VL:** Se añadió una plantilla oficial (receta) para hacer ajuste fino supervisado (*SFT*) del modelo multimodal (texto e imágenes) `gemma-4-26B-A4B-it` usando 8 tarjetas GPU Nvidia H100.
* **Preparación de datos visuales:** Se incorporó código nuevo para procesar y empaquetar conversaciones con imágenes, cuidando que al recortar texto largo no se corten por error las posiciones de las imágenes.
* **Alerta de seguridad:** Se documentó un riesgo (CVE-2026-136433) en PyTorch (versiones 2.14.1 y 2.15.0): ciertas funciones de conversión de modelos cargan archivos sin protección (`weights_only=False`), lo que permite que un archivo malicioso ejecute órdenes dañinas en tu sistema.
* **Mantenimiento interno:** Se reorganizaron los responsables internos del código de optimización y compresión de modelos (*ModelOpt*), y se corrigieron detalles en la documentación.

## Cosas útiles
* **Lógica para procesar datos multimodales:** El archivo `megatron/bridge/models/gemma/gemma_vl/gemma4_vl_collate.py` sirve como ejemplo de código en Python/PyTorch para preparar y alinear lotes de datos que mezclan imágenes y texto en chats.
* **Ejemplo de configuración avanzada:** La receta `gemma4_vl.py` muestra cómo organizar la memoria y el reparto entre tarjetas (paralelismo de tensores y de expertos) para modelos con arquitectura de mezcla de expertos (*MoE*).

## Avisos
* **Requisitos de equipo imposibles para uso personal:** La receta está diseñada específicamente para clústeres de 8 GPUs NVIDIA H100 (hardware empresarial que cuesta decenas de miles de dólares o alquileres por hora muy caros).
* **Riesgo al descargar modelos:** No debes convertir puntos de guardado (*checkpoints*) de fuentes desconocidas en las versiones afectadas de PyTorch, pues podrían contener código malicioso.
* **Licencia:** El código utiliza la licencia libre Apache-2.0.

## ¿Sirve para sus proyectos?
**No.**
Megatron-LM es una herramienta pensada para grandes empresas o centros de cómputo que entrenan modelos gigantescos desde cero o hacen ajustes a gran escala. Para proyectos personales gratuitos, aplicaciones web, conectores de APIs y automatizaciones cotidianas, este proyecto está sobredimensionado y requiere una infraestructura de servidores que no es accesible sin pagar presupuestos muy altos.
