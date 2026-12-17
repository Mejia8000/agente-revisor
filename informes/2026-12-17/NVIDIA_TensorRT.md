# NVIDIA/TensorRT

_Se revisaron los cambios: 1 commits, 5 archivos._

EN UNA LÍNEA: Se corrigió un error en la herramienta GraphSurgeon de TensorRT para que no se pierdan las dimensiones ni el tipo de los tensores dispersos al manipular modelos ONNX.

UTILIDAD: Baja

## Qué es
NVIDIA TensorRT es un conjunto de herramientas de desarrollo para acelerar y ejecutar modelos de inteligencia artificial (aprendizaje profundo) con alto rendimiento en tarjetas gráficas (GPU) de la marca NVIDIA. Este repositorio contiene los componentes de código abierto del proyecto.

## Qué cambió
El único cambio es una corrección técnica en una subherramienta interna llamada `onnx-graphsurgeon` (usada para modificar modelos en formato ONNX):
- Se solucionó un fallo donde las entradas y salidas de modelos con tensores dispersos (*sparse tensors*) perdían la información de su tamaño/forma (*shape*) al exportarse e importarse.
- Se corrigió la pérdida del tipo de dato de estos tensores al duplicar o copiar la estructura del modelo.

## Cosas útiles
- Herramienta `onnx-graphsurgeon`: una utilidad en Python para inspeccionar y editar nodos o estructuras de modelos ONNX.
- No incluye modelos de IA listos para usar ni APIs gratuitas en la nube.

## Avisos
- Requisitos: TensorRT está diseñado para funcionar exclusivamente con tarjetas gráficas de la marca NVIDIA.
- Licencia y costos: El código del repositorio es gratuito y abierto (licencia Apache 2.0, *sin confirmar en el texto provisto*), pero requiere hardware de NVIDIA para la aceleración real.
- Complejidad: Es una herramienta avanzada pensada para ingeniería de bajo nivel y optimización de modelos; no es para principiantes.

## ¿Sirve para sus proyectos?
No. Si tu objetivo es crear aplicaciones web, automatizaciones o conectar llamadas a APIs de inteligencia artificial gratuitas, este cambio no te aporta nada. Es un ajuste interno muy especializado para quienes manipulan la estructura interna de archivos ONNX y ejecutan modelos pesados directamente en tarjetas gráficas NVIDIA.
