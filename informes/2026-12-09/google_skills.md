# google/skills

_Se revisaron los cambios: 2 commits, 25 archivos._

EN UNA LÍNEA: Se añadió una herramienta para analítica y enlaces en iOS nativo, y soporte para medir modelos de lenguaje (.litertlm) en procesadores Google Tensor de teléfonos Pixel.

UTILIDAD: Baja

## Qué es
Es un repositorio de Google que contiene guías, instrucciones y scripts ("habilidades" o *skills*) pensados para que asistentes de inteligencia artificial resuelvan tareas técnicas específicas sobre productos de Google (como Firebase, Google Ads, LiteRT y hardware Pixel).

## Qué cambió
En las últimas dos actualizaciones se introdujeron dos novedades principales:
- **Nueva habilidad (`ios-app-growth-developer`):** Un conjunto de guías y scripts para configurar enlaces profundos (*Universal Links*, archivos de asociación AASA) y seguimiento de conversiones o compras con Google Analytics para Firebase (GA4F) en aplicaciones nativas de iOS (Swift y Objective-C).
- **Actualización a la versión 2.0.0 de `litert-google-tensor`:** Se añadieron herramientas (`inspect_litertlm.py` y `benchmark_litertlm.py`) para inspeccionar y medir el rendimiento (velocidad de generación en tokens por segundo, tiempo de respuesta y uso de memoria) de paquetes de modelos de lenguaje grandes (archivos `.litertlm`) optimizados para los chips Tensor de Google (Pixel 10 y Pixel 11).

## Cosas útiles
- **Scripts de análisis reutilizables:**
  - `inspect_litertlm.py`: Permite revisar qué partes de un paquete de modelo de lenguaje grande (`.litertlm`) están preparadas para ejecutarse en el procesador neuronal (NPU) de Google.
  - `benchmark_litertlm.py`: Script para medir la velocidad de modelos de texto, imagen y audio en el dispositivo móvil vía comandos `adb`.
  - `aasa_path_matcher.py`: Herramienta en Python (sin librerías externas) para comprobar si ciertas direcciones web coinciden con las reglas de enlaces de Apple (*Apple App Site Association*).
- **Guías y ejemplos de código:** Ejemplos en Swift y Objective-C para registrar los 14 eventos recomendados de compras y comercio electrónico de Firebase.

## Avisos
- **Requisitos de sistema:**
  - Las herramientas de iOS exigen una computadora Mac con Xcode instalado. Son estrictamente para iOS nativo (se excluyen explícitamente tecnologías web, Flutter o React Native).
  - Las pruebas de modelos de lenguaje exigen teléfonos físicos Pixel 10 o Pixel 11 con procesador Tensor G5 o G6, o acceso a dispositivos remotos en la plataforma *Developer Device Platform* (DDP) de Google.
- **Costos:** Usar dispositivos remotos en Google Cloud (DDP) requiere una cuenta de Google Cloud y puede generar cobros (costos exactos sin confirmar).
- **Límites:** El analizador de modelos LiteRT no crea ni compila paquetes `.litertlm`, solamente prueba modelos que ya hayan sido preparados previamente para esos teléfonos.

## ¿Sirve para sus proyectos?
No.
- **No sirve para apps web ni automatizaciones generales:** Los añadidos están cerrados a aplicaciones móviles nativas de Apple (iOS) y a la configuración de campañas publicitarias móviles.
- **Poco práctico para proyectos personales de IA gratis:** El soporte de IA añadido no incluye APIs gratuitas en la nube ni conectores web; está diseñado únicamente para evaluar modelos de lenguaje locales dentro de modelos muy específicos y recientes de teléfonos Google Pixel.
