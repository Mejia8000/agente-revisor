# google/or-tools

_Se revisaron los cambios: 1 commits, 1 archivos._

EN UNA LÍNEA: Google OR-Tools agregó la creación automática de paquetes de Python para computadoras Linux con procesadores ARM de 64 bits.

UTILIDAD: Baja

## Qué es
OR-Tools es un conjunto de herramientas de código abierto de Google diseñado para resolver problemas de optimización matemática y logística (por ejemplo, calcular la mejor ruta de reparto o planificar horarios).

## Qué cambió
En el archivo de automatización del repositorio (`.github/workflows/release.yml`), se configuró el sistema para que ahora compile y prepare automáticamente paquetes de Python (archivos *.whl*) para procesadores con arquitectura Linux ARM64 (usando máquinas virtuales `ubuntu-24.04-arm`). Esto cubre versiones de Python desde la 3.10 hasta la 3.15 en entornos `manylinux` y `musllinux`.

## Cosas útiles
* No incluye modelos de IA, APIs gratuitas ni ejemplos de código para copiar y pegar.
* El beneficio directo es que permite instalar la librería con `pip` en Linux ARM64 sin tener que compilarla manualmente desde cero (por ejemplo, en servidores ARM en la nube o miniordenadores compatibles, *sin confirmar compatibilidad con placas específicas*).

## Avisos
* **Requisitos:** Requiere Python (desde 3.10) y solo aplica si utilizas sistemas Linux con chips ARM de 64 bits.
* **Costos y Licencia:** OR-Tools es gratuito y de código abierto (licencia Apache 2.0, *sin confirmar en este fragmento*).
* **Límites:** El cambio no añade nuevas funciones a la herramienta; es únicamente una mejora técnica en la forma en que distribuyen sus paquetes.

## ¿Sirve para sus proyectos?
No. Sus proyectos están orientados a inteligencia artificial (conectores de APIs o modelos propios), aplicaciones web y automatizaciones. OR-Tools está pensado para resolver cálculos matemáticos de logística y operaciones, no para tareas de IA generativa o desarrollo web estándar. Además, esta actualización solo cambia la forma en que se distribuye el paquete en procesadores ARM.
