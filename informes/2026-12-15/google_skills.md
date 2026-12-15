# google/skills

_Se revisaron los cambios: 3 commits, 13 archivos._

EN UNA LÍNEA: Google agregó nuevas habilidades para sus productos, como detectar anomalías en métricas de monitoreo y crear redes neuronales de grafos, además de mejoras para la API de Google Ads.

UTILIDAD: media

## Qué es
- Es un repositorio público de Google llamado `google/skills` con 26,109 estrellas.
- Contiene "skills": guías y scripts que ayudan a asistentes de IA a hacer tareas con productos de Google.
- Las skills cubren Google Cloud, Google Ads, dispositivos y plataformas.

## Qué cambió
Hechos del material:
1. Nueva skill `graph-flow-gnn`: entrena Redes Neuronales de Grafos (GNN) con la librería de código abierto Graph Flow (`dgf`). Soporta predicción de nodos y enlaces, importa grafos de BigQuery y Spanner, limpia esquemas, maneja grafos temporales y analiza modelos.
2. Nuevas opciones en skills de Google Ads (`google-ads-api-quickstart` y `google-ads-api-mcp-setup`): se puede conectar a un servidor MCP de "Developer Knowledge" para buscar documentación oficial de la API de Google Ads.
3. Nueva skill `cloud-monitoring-metric-anomaly`: detecta picos, caídas y cambios en métricas de series de tiempo de Cloud Monitoring o de un archivo, usando el modelo TimesFM 2.5.

## Cosas útiles
- Modelo TimesFM 2.5 (público, licencia Apache-2.0 según el código) para pronóstico de series de tiempo.
- Scripts de Python reutilizables: `detect_anomalies.py` y `convert_time_series.py`.
- Librería `dgf` (Graph Flow) de código abierto para crear GNNs con JAX/Flax.
- Ejemplo de código completo en Python (`script_template.md`) para entrenar un modelo desde archivos CSV.
- Servidor MCP de Developer Knowledge para consultar documentación oficial de Google Ads API.
- Conexión a Cloud Monitoring mediante su servidor MCP o su API REST.

## Avisos
- Requisitos: muchas skills necesitan un proyecto de Google Cloud con facturación activa, APIs habilitadas y roles de IAM (por ejemplo, Monitoring Viewer o Admin).
- `dgf` requiere Python 3.11 o superior. Para GPU se necesita instalar JAX con CUDA por separado.
- El detector de anomalías descarga el modelo TimesFM desde Hugging Face la primera vez que se usa.
- Algunos comandos (`gcloud`, REST, MCP) deben llevar una etiqueta de atribución que identifica la skill; no se debe poner esa etiqueta en código que se le entregue al usuario.
- No instalar paquetes ni `gcloud` sin la aprobación explícita del usuario.
- Límites del modelo de anomalías: pronostica máximo 1,024 puntos; se recomienda investigar como máximo 700 puntos; se necesitan al menos 33 puntos válidos; el historial se limita a 336 horas por defecto.
- Costos: leer grafos de BigQuery o Spanner genera cargos en Google Cloud; el material no indica precios exactos.
- Licencia: TimesFM 2.5 es Apache-2.0 (según el código); `dgf` se describe como de código abierto.

## ¿Sirve para sus proyectos?
No. Hecho: las skills de Cloud Monitoring y BigQuery/Spanner requieren un proyecto de Google Cloud con facturación activa. Hecho: la skill de Google Ads requiere acceso a la API de Google Ads. Suposición sin confirmar: que no existan opciones gratuitas dentro de Google Cloud para estos usos. Solo `dgf` se puede instalar localmente sin Google Cloud (hecho), pero es una librería avanzada de machine learning, no un conector listo para apps web.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
