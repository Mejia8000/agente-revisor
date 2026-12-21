# google-deepmind/weathernext

_Se leyeron 15,000 de 22,616 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: WeatherNext es un conjunto de modelos de inteligencia artificial de Google para pronosticar el clima y los ciclones, con código abierto y datos disponibles en la nube.

UTILIDAD: media

## Qué es
Hechos:
- Es un repositorio de código abierto de Google DeepMind y Google Research.
- Contiene el modelo WeatherNext 2 (WN2), que pronostica el clima global y los ciclones varios días adelante.
- También incluye código de modelos anteriores llamados GraphCast y GenCast.
- Permite obtener pronósticos ya hechos sin instalar nada, a través de Google Cloud, WeatherLab y OpenMeteo.
- Tiene versiones ligeras llamadas "Mini" para probar en computadoras con menos memoria.
- El código se puede usar bajo la licencia Apache 2.0 y otros materiales bajo CC BY 4.0.

## Qué hay nuevo
Hechos:
- WeatherNext 2 es la versión más reciente del repositorio.
- Puede predecir el viento a 100 metros de altura y los ciclones con el mismo algoritmo.
- Existen versiones específicas para ciclones entrenadas con datos hasta 2023, 2024 y 2025.
- Incluye un rastreador directo de ciclones que extrae trayectorias, vientos y presiones de los pronósticos.
- Se puede probar con un notebook interactivo en Google Colab.

Suposiciones:
- Que WeatherNext 2 sea más preciso que otros modelos públicos similares (sin confirmar).

## Cosas útiles
Hechos:
- Pesos de modelos preentrenados disponibles para descargar desde un bucket de Google Cloud.
- Notebook de Colab listo para ejecutar (wn2_demo.ipynb).
- Código en Python para generar pronósticos paso a paso y visualizar temperatura, viento y altura geopotencial.
- Código para rastrear ciclones y calcular vientos máximos, presiones y radios de viento.
- APIs externas para consultar datos climáticos sin instalar el modelo: OpenMeteo, Google Cloud (Earth Engine, BigQuery, Vertex AI) y WeatherLab.
- Utilidades de código reutilizables para manejar datos climáticos, redes neuronales sobre grafos y transformers para mallas triangulares.

## Avisos
Hechos:
- Es código de investigación, proporcionado "tal cual", sin garantías de que funcione en el futuro.
- Se recomienda fijar una versión específica (por ejemplo v0.3.0) porque las actualizaciones pueden romper el código.
- No es un producto oficialmente soportado por Google.
- No reemplaza las alertas oficiales de agencias meteorológicas gubernamentales.
- Los modelos grandes requieren hardware potente: se recomienda TPU; en GPU, los modelos no-Mini necesitan una H100 y los Mini pueden funcionar en una P100.
- En Colab, el modelo Mini se recomienda con el runtime v5e-1 (disponible gratis); los demás necesitan el runtime v5p.
- Requiere instalar muchas librerías de Python (JAX, Haiku, xarray, etc.) y está pensado para Linux.
- Los datos de entrenamiento (ERA5 y HRES de ECMWF) tienen condiciones de uso separadas y pueden requerir acuerdos adicionales.
- El usuario asume todos los riesgos al usar los modelos o sus resultados.

Suposiciones:
- Que descargar los pesos desde Google Cloud sea gratuito (sin confirmar).
- Que la API de OpenMeteo tenga un plan gratuito sin límites estrictos (sin confirmar).

## ¿Sirve para sus proyectos?
No.

Por qué:
- Para proyectos personales con IA gratis: los modelos completos requieren TPU o GPU costosa (H100). Solo el modelo Mini podría probarse en Colab con un runtime gratuito, pero aún se necesitan datos iniciales del clima (HRES o ERA5) cuyo acceso y costo no están claros en este material.
- Para conectores a APIs: sí se puede usar OpenMeteo o Google Cloud para obtener datos sin instalar el modelo, pero el material no confirma que esas APIs sean gratuitas ni da ejemplos listos para integrar en proyectos propios.
- Para modelos propios: el repositorio permite ejecutar modelos preentrenados de Google, pero no está diseñado para entrenar fácilmente modelos propios desde cero sin datos masivos y hardware avanzado.
- Para apps web y automatizaciones: el código está en Python y JAX, orientado a investigación y ciencia de datos. No está listo para integrar directamente en una app web ni para automatizaciones sencillas; requeriría programación adicional importante.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
