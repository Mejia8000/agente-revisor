# NVIDIA/TensorRT

_Se revisaron los cambios: 2 commits, 300 archivos._

EN UNA LÍNEA: TensorRT estrena PerfView, una herramienta web para inspeccionar y comparar el rendimiento de modelos ONNX capa por capa, y corrige la gestión de funciones en GraphSurgeon.
UTILIDAD: Baja

## Qué es
TensorRT es el software oficial de NVIDIA para hacer que los modelos de inteligencia artificial se ejecuten mucho más rápido en sus tarjetas gráficas (GPU). Este repositorio contiene las partes públicas y de código abierto de esa herramienta.

## Qué cambió
- **Nueva herramienta PerfView (`tools/perfview`):** Se agregó una aplicación web completa con su propia interfaz visual. Permite cargar modelos ONNX, ver cómo están organizadas sus capas, comparar tiempos de ejecución entre distintas versiones de TensorRT y recortar partes del modelo para depurarlas en un editor de código integrado. También incluye un cliente de terminal (CLI) para automatizar estas subidas y descargas.
- **Corrección en ONNX GraphSurgeon:** Se solucionó un error que borraba las etiquetas de sobrecarga (`overload`) en funciones locales cuando se importaban, copiaban, ordenaban o exportaban modelos ONNX.

## Cosas útiles
- **Visor visual de modelos ONNX (PerfView):** Permite arrastrar un archivo `.onnx` al navegador para ver el mapa de la red neuronal y buscar capas problemáticas.
- **Extractor de subgrafos (`app/services/subgraph_extract.py`):** Código en Python que se puede reutilizar para recortar partes de un archivo ONNX y guardarlas por separado.
- **Herramienta de terminal (`tools/perfview/cli`):** Paquete instalable con Python para consultar, subir y descargar vistas de modelos desde scripts automatizados.
- **Conector a APIs de chat:** La interfaz incluye un asistente que puede conectarse a servicios compatibles con la API de OpenAI introduciendo una clave propia (sin confirmar si funciona sin problemas con proveedores de modelos gratuitos como Groq u OpenRouter, aunque usan el mismo formato).

## Avisos
- **Sin seguridad ni contraseñas:** La documentación advierte que PerfView **no tiene sistema de usuarios ni contraseñas**. El editor web y las herramientas de ejecución corren comandos con todos los permisos del usuario del sistema. No se debe abrir a internet; debe usarse solo en tu propia computadora o red privada de confianza.
- **Requisitos de instalación:** Requiere Python 3.11+, Node.js versión 22 (necesario para organizar visualmente los bloques del grafo) y GraphViz instalado en el sistema.
- **Hardware necesario:** La herramienta completa y TensorRT están pensados para trabajar con tarjetas de video NVIDIA (sin confirmar el nivel de utilidad si solo trabajas en procesador CPU).
- **Licencia:** El código es de uso libre bajo licencia Apache 2.0, e incorpora librerías de terceros bajo licencias compatibles (MIT, Apache 2.0 y CC BY 4.0).

## ¿Sirve para sus proyectos?
**No.**
Tus proyectos se centran en aplicaciones web, automatizaciones y consumo de APIs de inteligencia artificial gratuitas. TensorRT y PerfView son herramientas de ingeniería avanzada para optimizar cómo corre una red neuronal directamente sobre el chip de una tarjeta gráfica NVIDIA. Para conectar APIs externas o crear automatizaciones comunes, este software añade una complejidad muy alta que no vas a necesitar.
