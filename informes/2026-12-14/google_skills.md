# google/skills

_Se revisaron los cambios: 3 commits, 38 archivos._

EN UNA LÍNEA: Instrucciones técnicas para asistentes de IA sobre diagnóstico de redes en Google Cloud y seguridad empresarial para agentes de software.
UTILIDAD: Baja

## Qué es
Es un repositorio de Google con "habilidades" (guías técnicas y comandos en texto) pensadas para que asistentes de inteligencia artificial ayuden a ingenieros a configurar, conectar y arreglar problemas en servicios avanzados de Google Cloud (redes, certificados, DNS y pasarelas de seguridad para agentes).

## Qué cambió
- **Nuevas guías de diagnóstico de red:** Se añadieron manuales paso a paso para resolver fallos en Cloud DNS (resolución de nombres, dominios que no responden, DNSSEC) y en Cloud CDN con Certificate Manager (certificados SSL/TLS, caché y archivos en Cloud Storage).
- **Actualización de la plataforma de agentes:** La documentación y los ejemplos en Python se cambiaron para usar la nueva librería `agentplatform` (reemplazando a la anterior basada en `vertexai`), actualizando las funciones a `client.runtimes.create`.
- **Ajustes en Model Armor:** Se actualizaron las plantillas y esquemas de Model Armor (el sistema de Google para frenar ataques de texto o fuga de datos en modelos de IA) y se corrigió qué cuentas internas de servicio deben tener permisos.
- **Corrección en el registro de servicios:** Se aclaró que el registro manual de herramientas y agentes sí está permitido en regiones específicas, en multirregiones (`us` y `eu`) y a nivel `global`.
- **Comandos oficiales:** Varios comandos de la herramienta `gcloud` pasaron de versiones preliminares (alpha/beta) a comandos estables estándar.

## Cosas útiles
- **Ejemplos de comandos para DNS y CDN:** Comandos listos para copiar con `gcloud`, `curl` y `openssl` para comprobar certificados web, verificar registros de DNS y medir tiempos de respuesta.
- **Plantillas YAML de seguridad:** Archivos de configuración para Model Armor que muestran cómo definir filtros contra inyecciones de instrucciones maliciosas (*jailbreaks*) y bloqueo de datos sensibles.
*(Nota: El repositorio no regala modelos, créditos ni APIs gratuitas).*

## Avisos
- **Costos y requisitos:** Todo el material depende de servicios empresariales de Google Cloud Platform (GCP). Requiere tener cuenta con facturación activa; no son servicios de uso libre.
- **Licencia:** Apache-2.0 (código abierto permisivo).
- **Límites y riesgos:**
  - Cambiar configuraciones de red (VPC, DNS, cortafuegos) sin entenderlas puede desconectar aplicaciones completas.
  - El sistema de revisión de seguridad tiene límites estrictos (por ejemplo, desconexiones si una respuesta tarda más de 60 segundos).
  - La disponibilidad de modelos concretos (como las referencias a `gemini-3.8-flash`) está restringida a ciertas regiones del centro de datos.

## ¿Sirve para sus proyectos?
No. Está diseñado para infraestructura empresarial compleja dentro de Google Cloud (con redes virtuales privadas, cuentas de servicio corporativas y pasarelas de pago). Si tu enfoque son proyectos personales con modelos propios, herramientas gratuitas y automatizaciones ligeras, este repositorio no te ofrece recursos gratuitos ni conectores sencillos que puedas aprovechar directamente.
