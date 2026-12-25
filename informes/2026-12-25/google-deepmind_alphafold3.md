# google-deepmind/alphafold3

_Se revisaron los cambios: 13 commits, 8 archivos._

EN UNA LÍNEA: AlphaFold 3 es un programa gratuito de Google que predice la forma de moléculas biológicas y se actualizó para gastar menos memoria y funcionar mejor en Mac.

UTILIDAD: baja

## Qué es
Hechos:
- Es un repositorio público de Google DeepMind llamado alphafold3.
- Su descripción dice que es un canal de inferencia, es decir, un programa que usa un modelo ya entrenado para hacer predicciones.
- Tiene 8915 estrellas.
- Está escrito en Python y necesita Python 3.12 o una versión más nueva.
Suposiciones:
- Ninguna.

## Qué cambió
Hechos:
- Se agregó un archivo .gitignore para que el programa no guarde archivos temporales de Python ni archivos .msgpack creados por él mismo.
- Se actualizó la librería jax-mps, usada en computadoras Mac con procesador Apple, de la versión 0.10.9 a la 0.10.11.
- Se modificó un programa que crea archivos msgpack (ccd_msgpack_gen.py) para que procese la información por partes y use aproximadamente la mitad de memoria RAM.
- Se cambió la búsqueda de plantillas de proteínas para que use solo la base de datos UniRef90, igual que el artículo científico y el servidor de AlphaFold.
- Se eliminó una opción llamada num_chains y otra llamada pad_num_chains del código y de las pruebas.
- Se actualizó el archivo de dependencias (uv.lock) con nuevas versiones y reglas más simples para instalar en cada sistema operativo.
Suposiciones:
- Que estos cambios hacen que el programa funcione mejor o más rápido (sin confirmar).
- Que la versión nueva de jax-mps corrige problemas en Mac (sin confirmar).

## Cosas útiles
- Código del canal de inferencia de AlphaFold 3 en Python.
- Un programa de ejemplo para crear archivos msgpack grandes sin gastar mucha memoria RAM; puede reutilizarse en otros proyectos que lean archivos CIF.
- Un archivo .gitignore como ejemplo para proyectos de Python.
- Lista de librerías gratuitas que usa: JAX, RDKit, NumPy, Msgpack y otras.
Suposiciones:
- Que se puede copiar este código en otros proyectos sin problemas legales (sin confirmar, porque no se muestra la licencia).

## Avisos
- Requisitos: Python 3.12 o superior y varias librerías específicas, como JAX y RDKit.
- En computadoras Mac con procesador Apple se necesita la librería jax-mps.
- En Linux con tarjeta gráfica NVIDIA se necesita la versión jax con soporte cuda12.
- No se muestra la licencia en el material revisado, así que no se sabe si se puede usar en proyectos de pago o comerciales (sin confirmar).
- No se mencionan costos, pero al ser código público probablemente se puede descargar sin pagar (sin confirmar).
- Puede que necesite una computadora potente o tarjeta gráfica para funcionar bien, aunque eso no está escrito explícitamente en el material (sin confirmar).

## ¿Sirve para sus proyectos?
No. Es un programa especializado para predecir la forma de moléculas biológicas, no una herramienta para hacer conectores a interfaces de otros programas, apps web o automatizaciones generales. Además, requiere instalar muchas librerías pesadas y Python 3.12+, lo que no encaja con proyectos personales ligeros con IA gratis.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
