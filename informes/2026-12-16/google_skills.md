# google/skills

_Se revisaron los cambios: 3 commits, 9 archivos._

EN UNA LÍNEA: Guías y reglas para que agentes de IA sepan operar y resolver problemas de infraestructura en Google Cloud Run y Kubernetes (GKE).

UTILIDAD: Baja

## Qué es
Es un repositorio oficial de Google con instrucciones detalladas («skills») pensadas para que asistentes o agentes de inteligencia artificial ejecuten comandos, desplieguen contenedores y solucionen fallos en la plataforma de Google Cloud (GCP) siguiendo las mejores prácticas del fabricante.

## Qué cambió
- **Novedades en Cloud Run (`cloud-run-basics`):** 
  - Se incorpora soporte para «instancias» individuales de Cloud Run (`gcloud beta run instances`), sumándose a los servicios, trabajos (*jobs*) y grupos de procesamiento (*worker pools*).
  - Se aclara que el disco local de estas instancias es efímero (se borra al detener o reiniciar), por lo que se debe montar almacenamiento externo persistente (Cloud Storage o NFS).
  - Se actualizan los ejemplos a la región `europe-west4`, indicando que regiones como `europe-west1`, `us-central1` o `us-east1` no tienen disponibles estas instancias (el texto menciona la fecha diciembre de 2026, posible errata del documento original *[sin confirmar]*).
- **Diagnóstico de capacidad en Kubernetes (`gke-capacity-triage`):**
  - Se añade un nuevo archivo (`change-proposal.md`) con revisiones previas obligatorias de cuota, memoria, CPU y red antes de sugerir cambios en clases de cómputo (*ComputeClass*).
  - Se integran comprobaciones para reservas de capacidad, aceleradores TPU y búferes de capacidad (*capacity buffers*).
  - Se refuerza la regla de no aplicar cambios destructivos automáticamente en los clústeres.

## Cosas útiles
- **Ejemplos de comandos reutilizables:** Incluye parámetros prácticos de consola (`gcloud`) para crear servidores en contenedores independientes y la sintaxis para vincular almacenamiento (`--add-volume` y `--add-volume-mount`) para no perder datos.
- **Metodología de diagnóstico:** Pasos lógicos estructurados que puede usar para indicarle a un asistente de IA cómo depurar errores en servidores sin romper configuraciones existentes.

## Avisos
- **Costos asociados:** Aunque Cloud Run tiene una cuota básica mensual gratuita en GCP, el uso continuo de clústeres de Kubernetes (GKE), discos y ciertas instancias genera cargos directos en la tarjeta de crédito.
- **Herramientas requeridas:** Necesita tener una cuenta activa en Google Cloud Platform, facturación habilitada y las herramientas de terminal `gcloud` y `kubectl` instaladas.
- **Comandos en pruebas:** Las instancias de Cloud Run dependen de comandos en fase beta (`gcloud beta`), lo que significa que su comportamiento o sintaxis puede cambiar en el futuro.
- **Idioma:** Todo el contenido del repositorio está escrito originalmente en inglés.

## ¿Sirve para sus proyectos?
**No.**
- **Por qué:** El repositorio no proporciona modelos de inteligencia artificial propios ni conectores o APIs gratuitas para integrar en sus proyectos. 
- La mayor parte de los cambios se centran en la gestión de infraestructura compleja y empresarial (Kubernetes a gran escala, cuotas de cómputo y TPUs).
- La única parte que podría tener algún contacto con sus proyectos es el despliegue de apps web o automatizaciones en contenedores mediante Cloud Run, pero se limita a ser una guía de comandos y no una plataforma lista para usar. Para proyectos personales con IA gratuita existen opciones mucho más directas y sin riesgo de costes de infraestructura.
