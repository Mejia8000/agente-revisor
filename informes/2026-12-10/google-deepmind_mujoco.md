# google-deepmind/mujoco

_Se revisaron los cambios: 3 commits, 31 archivos._

EN UNA LÍNEA: MuJoCo ahora permite que varillas 1D se doblen y giren permanentemente, y reserva memoria para cálculos dispersos solo cuando se necesita.
UTILIDAD: media

## Qué es
Hechos:
- MuJoCo es un simulador de física de propósito general para cuerpos rígidos y deformables con contacto.
- El repositorio tiene 18,884 estrellas.
- Se agregó soporte para plasticidad (deformación permanente) en varillas 1D mediante el parámetro yield en la etiqueta <elasticity>.
- El estado plástico se almacena en mjData.plastic.
- Se agregaron modelos de ejemplo: paperclip.xml y cable_knot.xml.
- Se cambió el análisis simbólico Cholesky disperso (effCholReserve) para que se ejecute solo la primera vez que se necesita, no al inicio.

Suposiciones (sin confirmar):
- Que estos cambios hacen las simulaciones más rápidas o más estables.
- Que los nuevos modelos de ejemplo funcionan correctamente en todos los sistemas.

## Qué cambió
Hechos:
- Documentación actualizada en doc/XMLreference.rst y doc/changelog.rst sobre yield para varillas 1D y láminas 2D.
- Código fuente modificado en src/engine/ para calcular doblado y torsión plástica en varillas 1D.
- Archivos de MuJoCo Warp (Python/CUDA) actualizados para soportar estos cálculos en GPU.
- Se agregaron los archivos model/plastic/paperclip.xml y model/plastic/cable_knot.xml.
- Se actualizó model/plastic/README.md con ocho modelos de ejemplo.
- Se cambiaron comentarios, constantes, includes y constness en user_objects.{h,cc} sin cambiar el comportamiento.
- Se agregaron pruebas automáticas en test/engine/ y test/xml/.

Suposiciones (sin confirmar):
- Que los cambios de estilo en el código no introducen errores.

## Cosas útiles
- Modelos gratis: model/plastic/paperclip.xml y model/plastic/cable_knot.xml.
- Documentación técnica: doc/XMLreference.rst y doc/changelog.rst.
- Código reutilizable: funciones en src/engine/engine_core_util.c y archivos de MuJoCo Warp para simular plasticidad en varillas.
- Licencia visible en archivos nuevos: Apache License 2.0 (sin confirmar para todo el repositorio).

## Avisos
- Requisitos: hay que compilar MuJoCo desde el código fuente para usar estos cambios.
- Licencia: solo se ven los encabezados de algunos archivos nuevos; no se confirma la licencia completa del repositorio en este material (sin confirmar).
- Costos: no hay información de precios en el material (sin confirmar).
- Límites: en varillas 1D, el estiramiento no se incluye en la plasticidad; usar restricciones de borde o rigidez de borde para eso.
- Riesgos: si el análisis Cholesky diferido falla, se usa un método alternativo (matrix-free), lo cual puede afectar el rendimiento o la precisión (sin confirmar magnitud).

## ¿Sirve para sus proyectos?
Sí, solo si sus proyectos personales con IA gratis incluyen simulación física de objetos blandos o cables que se doblan permanentemente, porque los modelos y el código son gratuitos y se pueden reutilizar. No, si solo hacen conectores a APIs, apps web o automatizaciones sin simulación física, porque MuJoCo es un simulador de física y no sirve para esas tareas.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
