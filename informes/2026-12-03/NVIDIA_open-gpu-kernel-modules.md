# NVIDIA/open-gpu-kernel-modules

_Se revisaron los cambios: 1 commits, 90 archivos._

EN UNA LÍNEA: NVIDIA publicó la versión 620.85.02 de sus módulos abiertos del kernel de Linux para GPUs, con cambios en energía, memoria y soporte de hardware.

UTILIDAD: baja

## Qué es
Es el código fuente abierto que permite usar tarjetas gráficas NVIDIA en Linux. Esta revisión muestra lo que cambió entre la versión 620.73.04 y la 620.85.02.

## Qué cambió
- Se actualizó el número de versión del driver a 620.85.02.
- Se agregó una función para ajustar automáticamente el umbral de migración de memoria en la GPU (Dynamic Migration Threshold), que sube o baja ese umbral según cuántos datos se mueven y cuánta memoria libre queda.
- Se reorganizó la gestión de energía: se creó un archivo nuevo (`nv-pm.c`) y se dejó de leer un archivo de configuración de PCI antiguo.
- Se agregó soporte para nuevas GPUs NVIDIA Vera Rubin NVL4 (varios códigos de chip).
- Se hicieron cambios en DisplayPort para evitar fallos al encender la pantalla si el monitor no responde (se agregó una opción para desactivar una comprobación temprana).
- Se agregaron nuevos estados de salud para NVLink (red entre GPUs) y soporte para que una GPU se envíe datos a sí misma.
- Se cambiaron los registros internos de GSP para que algunas tareas usen memoria no contigua.
- Se eliminaron bloques de código que siempre estaban activos y se limpiaron varias partes del programa.
- Se espera que el ajuste automático de memoria mejore el rendimiento en algunas tarjetas (sin confirmar).
- Se agregaron códigos para GPUs Vera Rubin NVL4, pero no se confirma que esas tarjetas ya estén disponibles (sin confirmar).

## Cosas útiles
- Código fuente bajo licencia MIT para los archivos nuevos de energía y ajuste de memoria.
- Ejemplo técnico de cómo cambiar umbrales de migración en tiempo real en una GPU (sirve como referencia, no como código listo para copiar en otro proyecto).
- Nuevos identificadores de hardware para futuras tarjetas NVIDIA.

## Avisos
- Requiere una tarjeta NVIDIA compatible y el driver de usuario de la versión 620.85.02.
- Requiere firmware GSP.
- Es código del kernel de Linux; compilarlo e instalarlo es avanzado y puede causar problemas si se hace mal.
- Algunas partes tienen licencia MIT, pero el conjunto completo puede tener otras reglas de NVIDIA.
- No incluye modelos de inteligencia artificial ni APIs de IA.

## ¿Sirve para sus proyectos?
No. Sus proyectos son de inteligencia artificial gratis, aplicaciones web y automatizaciones. Este repositorio solo tiene el driver de kernel de NVIDIA para Linux; no ofrece modelos de IA, conectores a APIs ni herramientas para desarrollo web o automatización.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
