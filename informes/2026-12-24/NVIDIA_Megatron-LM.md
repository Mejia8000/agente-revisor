# NVIDIA/Megatron-LM

_Se revisaron los cambios: 1 commits, 21 archivos._

EN UNA LÍNEA: NVIDIA agregó a Megatron-LM un puente para convertir el modelo Amazon Ergo 1.0 de Hugging Face a su sistema Megatron-Core y viceversa.
UTILIDAD: baja

## Qué es
Megatron-LM es un framework de NVIDIA para entrenar y ajustar modelos generativos de IA en muchas computadoras al mismo tiempo. El cambio nuevo agrega soporte para Amazon Ergo 1.0, un modelo de lenguaje de Hugging Face. Permite pasar los pesos y la configuración entre Hugging Face Transformers y Megatron-Core.

## Qué cambió
Se agregó un commit llamado "Add the Amazon Ergo 1.0 conversion bridge". Se crearon varios archivos nuevos en la carpeta megatron/bridge/models/ergo/, como ergo_bridge.py, ergo_builder.py, ergo_config.py y archivos de modelado. También se agregaron pruebas unitarias. Se requiere la versión 5.25 o superior de la librería transformers. Solo soporta la versión BF16 de Ergo (llamada Amazon-FMR/Ergo-bf16); no soporta versiones quantizadas como MXFP4 o MXFP8. Los archivos nuevos tienen licencia Apache 2.0.

## Cosas útiles
- Código para convertir modelos ErgoForCausalLM de Hugging Face a Megatron-Core HybridModel.
- Código para exportar de Megatron-Core de vuelta a Hugging Face.
- Ejemplo de uso en el código: AutoBridge.from_hf_pretrained("Amazon-FMR/Ergo-bf16").
- Pruebas de unidad listas para reutilizar en tests/unit_tests/bridge/ergo/.
- Software gratuito y de código abierto bajo licencia Apache 2.0.

## Avisos
- Se necesita transformers versión 5.25 o superior.
- Se necesita NVIDIA Transformer Engine para construir el modelo en GPU, según las pruebas incluidas.
- Solo funciona con Ergo en formato BF16. Rechaza versiones quantizadas y no las convierte.
- No soporta exportación quantizada ni ModelOpt.
- El uso real requiere GPU con CUDA y conocimientos de entrenamiento distribuido.
- No es una herramienta lista para usar en navegador o app web sencilla.
- Que el modelo Amazon-FMR/Ergo-bf16 esté disponible para descargar: sin confirmar.
- Que se pueda instalar transformers 5.25 en su entorno: sin confirmar.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Este cambio sirve para convertir y entrenar modelos grandes de lenguaje con varias GPUs. No es un conector a APIs públicas ni sirve para apps web o automatizaciones simples. Además, necesita hardware GPU y configuración avanzada.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
