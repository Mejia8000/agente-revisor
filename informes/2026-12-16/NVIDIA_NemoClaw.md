# NVIDIA/NemoClaw

_Se revisaron los cambios: 2 commits, 7 archivos._

EN UNA LÍNEA: Se agregaron pruebas automatizadas y correcciones de documentación para ejecutar agentes de IA en equipos con chips ARM64 y tarjetas NVIDIA RTX bajo Windows/WSL2.

UTILIDAD: Baja

## Qué es
NemoClaw es un sistema de NVIDIA diseñado para ejecutar agentes de inteligencia artificial (como Hermes u OpenClaw) dentro de entornos aislados y seguros, gestionando la ejecución de los modelos de IA.

## Qué cambió
* **Pruebas automáticas en CI:** Se incluyó el entorno `rtx-spark` (máquinas con procesador ARM64 corriendo Windows con WSL2) en las pruebas automáticas que se ejecutan al enviar propuestas de código (Pull Requests). Antes, estas pruebas debían lanzarse de forma manual.
* **Estado de compatibilidad:** Se actualizó la documentación indicando que los agentes OpenClaw y Hermes ya pasaron las pruebas de inferencia local y limpieza de recursos en hardware RTX. El agente "Deep Agents" todavía no está certificado para este hardware.
* **Documentación técnica:** Se corrigieron notas sobre el funcionamiento de la memoria caché de los modelos, aclarando que la persistencia al reiniciar Windows o WSL2 aún no está validada.

## Cosas útiles
* Referencia a configuraciones de despliegue usando contenedores Docker con vLLM y modelos comprimidos en formato NVFP4 (específicamente ejemplos con Qwen3.6 35B). *(Nota: no incluye APIs gratuitas nuevas ni código directamente copiable para proyectos estándar).*

## Avisos
* **Hardware especializado:** Todo lo modificado se enfoca en arquitecturas muy particulares (ARM64 con aceleración NVIDIA RTX y WSL2, o sistemas DGX).
* **Limitaciones técnicas:** No está comprobado el consumo máximo de memoria con cargas de trabajo libres, ni la recuperación de la caché de modelos tras reiniciar el sistema operativo.
* **Licencia / Costos:** Requiere infraestructura con tarjetas gráficas NVIDIA dedicadas y configuraciones complejas de hardware. El tipo de licencia del repositorio no se menciona en estos cambios (*sin confirmar*).

## ¿Sirve para sus proyectos?
No. Los cambios son de mantenimiento interno (pruebas de integración continua y documentación de compatibilidad) dirigidos a infraestructura corporativa de hardware especializado de NVIDIA. No ofrece herramientas para automatizaciones comunes, ni APIs gratuitas, ni componentes web que puedas reutilizar directamente en proyectos personales pequeños.
