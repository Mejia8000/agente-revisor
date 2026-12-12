# google/skills

_Se revisaron los cambios: 4 commits, 123 archivos._

EN UNA LÍNEA: El repositorio google/skills actualizó sus instrucciones y ejemplos de código para usar productos de Google Cloud, especialmente Agent Platform con IA, Cloud Run y Compute Engine.
UTILIDAD: media
## Qué es
Es un repositorio público de Google llamado "skills" con 25,976 estrellas. Contiene instrucciones (archivos SKILL.md), referencias y scripts de ejemplo para integrar productos de Google Cloud. Se enfoca en Agent Platform (poner en marcha modelos de IA, gestionar puntos de conexión, evaluar modelos, guardar modelos, crear instrucciones y ajustar modelos), Cloud Run, Compute Engine, GKE, redes y DevOps. Los cambios recientes incluyen actualizar versiones de muchos skills, agregar el campo "publicador: google", cambiar enlaces de documentación de .md.txt a .md y excluir skills ocultas obsoletas del índice.
## Qué cambió
Se actualizaron 4 commits con estos cambios principales:
1. Enlaces de documentación de Google Cloud pasan de .md.txt a .md.
2. Agent Platform skills: versiones incrementadas (por ejemplo, agent-platform-deploy de 1.0.6 a 1.0.7, agent-platform-eval-flywheel de 1.0.4 a 1.0.5, agent-platform-inference de 1.0.2 a 1.0.3).
3. En agent-platform-eval-flywheel y agent-platform-inference se reemplazaron referencias a modelos Gemini 2.5 por Gemini 4 (gemini-4-hydrogen, gemini-4-argon) y se ajustaron regiones y nombres completos de recursos.
4. En agent-platform-tuning se dejaron de recomendar modelos Gemini 2.5 y 1.5 (retirados) y se pasaron a Gemini 3.8 Flash, 3.5 Flash y 3.1 Flash-Lite; también se agregó el formato "contents" para datasets.
5. cloud-run-basics: se agregaron conceptos de instancias, aislamiento de IP saliente, ingreso directo a VPC, contenedores auxiliares (sidecars), deprecaciones (Container Registry gcr.io cerró el 18 de marzo de 2025; Cloud Run Integrations descontinuado el 7 de febrero de 2025) y tablas de contenido.
6. Se corrigieron enlaces y textos menores en muchos skills de Compute, GKE, redes y observabilidad.
## Cosas útiles
- Scripts de Python para hablar con modelos de IA de Google (Gemini) y otros modelos (Llama, DeepSeek, Qwen).
- Ejemplos de comandos curl y Python para conectar a puntos de conexión propios de Agent Platform (modelos ajustados de Gemini, modelos de código abierto auto-desplegados, modelos legacy :predict).
- Scripts para ajustar modelos: prepare_dataset.py, tune_open_model.py, cancel_tuning_job.py.
- Ejemplos de librerías de Cloud Run en Python, Java, Node.js y Go.
- Comandos gcloud de ejemplo para reservar capacidad, crear máquinas virtuales y grupos de instancias administrados.
- Ejemplos de Kueue, escalado automático de GKE y análisis de redes (Cloud NAT, firewall, balanceo de carga, VPN, Private Service Connect).
Nota: el código es de acceso público, pero su ejecución requiere cuenta de Google Cloud y, en muchos casos, activar servicios de Google Cloud.
## Avisos
- Se necesita instalar Google Cloud CLI (gcloud) y autenticarse (gcloud auth login o credenciales predeterminadas de la aplicación).
- Muchos ejemplos exigen activar APIs en Google Cloud (por ejemplo, aiplatform.googleapis.com, compute.googleapis.com).
- Usar modelos de IA, ajustarlos y recursos como Cloud Run, máquinas virtuales y reservas de capacidad puede costar dinero; no son gratuitos ilimitados.
- Las reservas de capacidad programadas se facturan por toda la ventana comprometida aunque no se usen las máquinas o TPU.
- Las reservas bajo demanda se facturan inmediatamente al crearlas.
- El cupo compartido dinámico puede causar errores 429 (demasiadas solicitudes); el aumento de cuota por consola no aplica para este cupo.
- Los tokens de acceso de Google Cloud expiran tras aproximadamente una hora.
- Algunos modelos (Llama 3.3, Llama 4) deben activarse en Model Garden antes de usarlos.
- No todos los modelos están disponibles en todas las regiones; se debe verificar disponibilidad antes de usarlos.
- Los modelos Gemini 2.5 y 1.5 están retirados y no son soportados para ajustar.
- La licencia del repositorio no se especifica en el material revisado: sin confirmar.
## ¿Sirve para sus proyectos?
Sí, con salvedad: sirve para proyectos personales y apps web que usen Google Cloud, conectores a APIs de Agent Platform, inferencia con modelos propios o de Google, y automatizaciones de Cloud Run, GKE o máquinas virtuales. No es IA completamente gratis sin condiciones, porque requiere cuenta de Google Cloud, activar APIs y puede generar costos por uso de modelos y recursos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
