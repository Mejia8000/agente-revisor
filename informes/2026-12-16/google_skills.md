# google/skills

_Se revisaron los cambios: 4 commits, 278 archivos._

EN UNA LÍNEA: Google actualizó su repositorio de habilidades para agentes de IA con nuevas guías de Google Cloud, un cambio de nombre en herramientas de dispositivos remotos y una nueva habilidad para calcular permisos IAM a partir de código.

UTILIDAD: media

## Qué es
Es un repositorio público de Google con instrucciones y código llamados "habilidades" para que asistentes de IA y agentes de programación usen productos de Google Cloud. Incluye guías para publicidad, dispositivos remotos, seguridad y administración de la nube.

## Qué cambió
- Se actualizó el complemento google-cloud-developer a la versión 1.1.24 con una descripción más clara y más palabras clave para encontrar servicios de Google Cloud.
- Se agregó instrucciones para usar el servidor Developer Knowledge MCP en habilidades de Data Manager API (anuncios, eventos, configuración y solución de problemas).
- Se cambió el nombre de developer-device-platform-basics a developer-device-platform-device-streaming; la versión antigua queda como aviso de que no se debe usar.
- Se agregó la habilidad iam-helper-for-code-aware-access versión 0.1.0, que escanea código Python y sugiere permisos, roles o políticas de IAM de Google Cloud.

## Cosas útiles
- Complemento google-cloud-developer para asistentes de código con Google Cloud (gcloud, autenticación, Cloud Run, GKE, BigQuery, Gemini, Vertex AI).
- Habilidades de Data Manager API para subir anuncios y eventos a Google Ads.
- Habilidad para reservar y conectar dispositivos Android remotos en Google Cloud (Developer Device Platform).
- Habilidad IAM Helper for Code Aware Access con scripts en Python para analizar código y generar políticas IAM o fragmentos de Terraform.
- Ejemplos de comandos curl y scripts de Python reutilizables.
- Licencia Apache-2.0 (gratis para usar y modificar).

## Avisos
- Requiere cuenta de Google Cloud y gcloud CLI instalado.
- Algunas funciones están en versión preliminar (Preview) y pueden cambiar.
- Reservar dispositivos remotos y usar algunas APIs puede generar costos en el proyecto de Google Cloud (sin confirmar montos).
- Se necesita habilitar APIs y configurar credenciales (ADC) antes de usar varias habilidades.
- La API de PolicyAssist (usada por el helper de IAM) está en vista previa pública (sin confirmar si es gratuita).
- El servidor Developer Knowledge MCP requiere una clave de API (sin confirmar costo).
- Todo el material está en inglés; no hay confirmación de soporte en español.

## ¿Sirve para sus proyectos?
Sí, pero con condiciones. Sirve si sus proyectos personales o apps web usan Google Cloud y necesitan conectarse a sus APIs, administrar permisos IAM o probar aplicaciones en dispositivos Android remotos. No es recomendable si busca herramientas completamente gratuitas sin cuenta de Google Cloud, porque varias funciones advierten que generan costos y requieren configuración de facturación.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
