# google/skills

_Se revisaron los cambios: 3 commits, 8 archivos._

EN UNA LÍNEA: Google actualizó tres guías de uso ("skills") para sus servicios en la nube y teléfonos Pixel, cambiando nombres de seguridad, quitando una forma de instalar y agregando pruebas en teléfonos remotos.

UTILIDAD: media

## Qué es
El repositorio google/skills contiene guías llamadas "skills" para usar productos de Google. Esta revisión cubre tres: una para revisar cumplimiento y seguridad en Google Cloud, una para traducir consultas SQL a BigQuery y una para compilar y probar modelos de inteligencia artificial en teléfonos Pixel con chip Google Tensor.

## Qué cambió
- En la skill de seguridad (assuredworkloads-environment-assessor): se reemplazó el término interno "Continuous Evaluation Service (CES)" por "Assured Workloads Monitoring". La versión subió de 1.0.3 a 1.0.4. (Hecho)
- En la skill de BigQuery (bigquery-migration-sql-translator): se quitaron las instrucciones automáticas de instalación con la herramienta `add-mcp` y se dejó solo la configuración manual. La versión subió de 1.0.2 a 1.0.3. (Hecho)
- En la skill de LiteRT para Google Tensor (litert-google-tensor): ahora permite hacer pruebas en teléfonos Pixel remotos a través de "Developer Device Platform" (DDP) de Google Cloud, sin tener el teléfono conectado por USB. La versión subió de 1.0.0 a 1.1.0. Se agregó el archivo references/remote-devices-ddp.md. (Hecho)

## Cosas útiles
- Script de Python para revisar políticas de organización en Google Cloud antes de desplegar (scripts/evaluate_control_rules.py).
- Ejemplos de configuración JSON para conectar clientes de inteligencia artificial al servicio de migración de BigQuery (MCP).
- Scripts de Python para compilar modelos .tflite, medir su rendimiento en el chip TPU de Pixel y empaquetarlos para apps Android (compile_model.py, benchmark_on_device.py, install_and_verify.py).
- Guía para usar teléfonos Pixel remotos en Google Cloud sin comprarlos (references/remote-devices-ddp.md).

## Avisos
- La skill de seguridad y la de BigQuery requieren una cuenta y proyecto de Google Cloud (hecho según el material).
- El uso de teléfonos remotos en DDP se factura al proyecto de Google Cloud del usuario (hecho según el material).
- La skill de LiteRT necesita un Pixel 10 o Pixel 11 (o uno remoto en DDP), Linux x86_64 o Google Colab, Android SDK, JDK y Gradle (hecho según el material).
- No sirve para chips Qualcomm, MediaTek o Samsung, ni para modelos de lenguaje grandes (.litertlm) (hecho según el material).
- Algunos cambios son solo de nombres o documentación, no agregan funciones nuevas (hecho).
- No se mencionan precios ni licencias específicas en el material revisado (sin confirmar si hay costos ocultos o restricciones de licencia más allá de lo dicho).

## ¿Sirve para sus proyectos?
Sí, parcialmente. Puede servir si desarrollan apps web o automatizaciones que usen BigQuery mediante APIs, o si tienen modelos propios de IA para teléfonos Pixel. No es muy útil para proyectos personales con IA totalmente gratis si no tienen cuenta de Google Cloud con facturación ni un Pixel compatible.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
