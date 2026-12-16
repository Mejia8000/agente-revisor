# google/ax

_Se revisaron los cambios: 1 commits, 11 archivos._

EN UNA LÍNEA: Actualización interna de la infraestructura base (Substrate) a la versión estable v1.1.0 con mejoras de seguridad para entornos aislados.

UTILIDAD: Baja

## Qué es
AX (Agent Executor) es un sistema de Google de código abierto pensado para coordinar y ejecutar agentes de inteligencia artificial de forma segura dentro de contenedores y entornos aislados (*sandboxes*), funcionando principalmente sobre Kubernetes.

## Qué cambió
* Se subió la versión de la biblioteca y componentes de **Agent Substrate** de la versión previa de prueba (`v1.1.0-rc.1`) a la versión oficial definitiva (`v1.1.0`).
* Se actualizaron las imágenes de los contenedores internos (controladores, API, red y gestión de secretos) a sus versiones finales `v1.1.0`.
* Se actualizó el entorno de aislamiento seguro (gVisor): se desactivaron versiones viejas (`v6` y `v7`) y se activó una nueva versión (`v9`) para incorporar correcciones de seguridad.
* Se actualizaron los enlaces de la documentación técnica.

## Cosas útiles
* No se incluyen nuevos modelos de IA, APIs gratuitas ni ejemplos de código simples para reutilizar en este cambio (son solo archivos de configuración y manifiestos de infraestructura).

## Avisos
* **Requisitos técnicos muy altos:** Requiere conocimientos avanzados y un clúster de Kubernetes en funcionamiento, además de componentes complejos de red y aislamiento (como Envoy y gVisor).
* **Costos:** Aunque el software sea abierto, mantener la infraestructura de servidores necesaria para correr este sistema no suele ser gratis (sin confirmar: el costo dependerá del proveedor de nube que uses).

## ¿Sirve para sus proyectos?
**No.**
AX es una herramienta corporativa y de infraestructura pesada pensada para aislar y ejecutar agentes en clústeres de servidores grandes. Para proyectos personales con APIs de IA gratuitas, modelos locales o automatizaciones sencillas de páginas web, esta plataforma añade una dificultad técnica excesiva y no aporta utilidades directas para ese tipo de desarrollos.
