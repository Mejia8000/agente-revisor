# google/skills

_Se revisaron los cambios: 4 commits, 43 archivos._

EN UNA LÍNEA: Actualización de instrucciones y guías para agentes de IA que diagnostican redes y bases de datos BigQuery en Google Cloud, añadiendo medidas de seguridad y control de permisos.

UTILIDAD: Baja

## Qué es
Es un repositorio de Google que contiene "habilidades" (guías en texto y reglas operativas) para que agentes de inteligencia artificial sepan cómo inspeccionar, diagnosticar y resolver problemas en servicios de Google Cloud (como BigQuery y redes en la nube).

## Qué cambió
En las últimas 4 actualizaciones se modificaron cuatro habilidades:
* **Diagnóstico de BigQuery (`bigquery-troubleshooting`):** Se añadieron dos guías completas para investigar errores de permisos (`403 Acceso Denegado`, `401`, fallos de IAM, políticas de organización y llaves de cifrado).
* **Observabilidad de BigQuery (`bigquery-observability`):** Se cambiaron las consultas SQL para usar parámetros seguros (`@param`) en lugar de insertar texto directamente, protegiendo contra inyecciones de código o fallos en terminales de comandos.
* **Seguridad y confirmación de acciones (`google-cloud-networking-observability` y `cloud-network-insights`):** Se añadió una regla estricta que exige que el agente pida confirmación humana explícita antes de borrar, crear o modificar cualquier recurso en la nube o ejecutar comandos con costo.
* **Manejo seguro de secretos y herramientas:** Se corrigieron instrucciones de instalación con herramientas de infraestructura (como Helm o Terraform), evitando que se expongan contraseñas o tokens en el historial de la terminal, y se agregaron límites de cobro (`--maximum_bytes_billed`) para evitar gastos imprevistos al consultar registros grandes en BigQuery.

## Cosas útiles
* **Plantillas de consultas SQL para BigQuery:** El código dentro de las carpetas de BigQuery muestra cómo consultar tablas internas (`INFORMATION_SCHEMA`) para auditar consumo y tiempos de respuesta de forma segura.
* **Guías de diagnóstico paso a paso:** Procedimientos detallados para entender por qué falla un permiso en Google Cloud (errores tipo 403) o por qué una red bloquea tráfico.
* *Nota sobre gratuidad:* No incluye modelos de IA para descargar ni APIs gratuitas nuevas; son instrucciones de texto para asistentes de programación.

## Avisos
* **Costos:** Los servicios que analizan estas guías (BigQuery, máquinas virtuales, balanceadores de carga, pruebas de conectividad de red) pertenecen a Google Cloud y pueden generar cobros en su cuenta si se superan los niveles gratuitos.
* **Requisitos:** Requiere tener instalada la consola de Google Cloud (`gcloud`), la herramienta de BigQuery (`bq`) y permisos administrativos o de visualización en un proyecto de Google Cloud.
* **Riesgos operativos:** La modificación de reglas de cortafuegos (firewall), tablas o permisos puede interrumpir servicios en producción si se aplica sin precaución.

## ¿Sirve para sus proyectos?
**No.** 
Estas guías están orientadas específicamente a la gestión y soporte de infraestructura empresarial dentro de Google Cloud (grandes almacenes de datos BigQuery y redes corporativas complejas). No aportan herramientas, conectores ni modelos para proyectos personales con IA gratuita, ni son necesarias para el desarrollo general de aplicaciones web o automatizaciones estándar, salvo que (suposición sin confirmar) su aplicación web utilice específicamente BigQuery o redes de Google Cloud como infraestructura de fondo.
