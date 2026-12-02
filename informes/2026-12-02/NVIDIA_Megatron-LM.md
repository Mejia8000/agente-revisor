# NVIDIA/Megatron-LM

_Se revisaron los cambios: 3 commits, 6 archivos._

EN UNA LÍNEA: NVIDIA actualizó su código para entrenar modelos de lenguaje en muchas GPUs, corrigiendo cómo se guarda y restaura el progreso del entrenamiento.

UTILIDAD: baja

## Qué es
Hecho: Megatron-LM es un repositorio público de NVIDIA con 18,609 estrellas. Su descripción dice que sirve para investigación sobre cómo entrenar modelos transformer (tipo lenguaje) a gran escala, usando muchas tarjetas gráficas (GPUs) a la vez.
Suposición: sin confirmar que sea fácil de instalar o usar en una computadora personal.

## Qué cambió
Hechos:
- Se editó un archivo de horarios de guardia (oncall) con nombres y fechas de personas responsables.
- En el optimizador distribuido, se cambió una línea para copiar el contador de pasos (step) al restaurar un punto de control (checkpoint), en lugar de asignarlo directamente.
- Se agregó un archivo de pruebas nuevo que verifica que el optimizador Adam de PyTorch restaura correctamente su estado y sigue entrenando igual que antes.
- Se modificaron scripts de pruebas automáticas para manejar mejor las pruebas que usan una sola GPU (single_rank) al dividir el trabajo en fragmentos (shards).

Suposiciones:
- sin confirmar que estos cambios eviten todos los errores al restaurar modelos en sistemas con muchas GPUs.
- sin confirmar que el cambio de horarios de guardia afecte a alguien fuera de NVIDIA.

## Cosas útiles
- Código de ejemplo en Python y PyTorch para guardar y restaurar el estado del optimizador Adam (archivo test_distrib_optimizer_torch_step.py).
- Scripts de shell para ejecutar pruebas en varias GPUs y dividirlas en shards (run_ci_test.sh).
- Todo está disponible públicamente en el repositorio.

Suposiciones:
- sin confirmar que estos ejemplos funcionen sin hardware potente o sin cuenta de NVIDIA.

## Avisos
- Requiere muchas GPUs y conocimientos avanzados de entrenamiento distribuido; no está pensado para una computadora común.
- Está enfocado en investigación, no en productos listos para usar.
- No se menciona el costo en el material, pero usar muchas GPUs puede ser caro.
- No se menciona la licencia en el material proporcionado (sin confirmar).
- Riesgo: cambios en el optimizador pueden afectar entrenamientos en curso si no se prueban bien.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Megatron-LM está hecho para entrenar modelos grandes desde cero en clústeres de muchas GPUs, no para conectar APIs existentes ni para crear apps web sencillas.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
