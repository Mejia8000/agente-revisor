# google-deepmind/mujoco

_Se revisaron los cambios: 18 commits, 37 archivos._

EN UNA LÍNEA: MuJoCo es un simulador de física de código abierto para cuerpos rígidos y objetos flexibles, y esta versión añade soporte para colisiones con geomas SDF estáticos, mejora el contacto entre cuerdas, telas y cuerpos blandos, y corrige errores en la herramienta sysid.

UTILIDAD: media

## Qué es
- Repositorio: google-deepmind/mujoco con 19 011 estrellas.
- Descripción oficial: simulador de física de propósito general para dinámica de múltiples cuerpos con contacto.
- Soporta objetos rígidos y objetos flexibles (1D cuerdas o varillas, 2D telas, 3D cuerpos blandos).
- Incluye motor en C, una versión para GPU llamada MuJoCo Warp y una librería de Python.
- Incluye la herramienta sysid para ajustar parámetros de modelos a partir de datos medidos.
- Licencia visible en los archivos: Apache License, Version 2.0.

## Qué cambió
- Se añade soporte para geomas SDF estáticos (mesh octree y plugins analíticos) en contacto IPC de objetos flexibles de dimensión 2 y 3; se agregó el archivo de ejemplo model/flex/bowl_sdf.xml.
- Se añaden colisiones analíticas narrowphase para caja-tetraedro 3D y para varilla 1D contra triángulo 2D o tetraedro 3D, en MuJoCo y MuJoCo Warp.
- Se corrigen errores de contacto en cápsulas (NativeCCD) en CPU y GPU.
- Se valida que jnt_actuatorid y tendon_actuatorid estén dentro de los límites al cargar un modelo binario.
- En sysid, las columnas de control con nombre ahora se reordenan para coincidir con el orden de los actuadores del modelo.
- En sysid, move_off_bound ya no modifica componentes con límites infinitos.
- En sysid, build_residual_fn reenvía sensor_weights a la función de residual si se proporciona.
- En sysid, split rechaza chunk_size cero o negativo con un error.
- Se actualizan la documentación de referencia XML, el registro de cambios y la guía de objetos flexibles.
- Se añaden pruebas para colisiones flexibles, SDF y sysid.

## Cosas útiles
- model/flex/bowl_sdf.xml: ejemplo de simulación con dos telas y una bola blanda cayendo en un cuenco definido por SDF.
- model/flex/README.md: catálogo de modelos flexibles con tiempos estimados de simulación.
- Código de prueba en test/engine/ y test/user/ que muestra cómo usar colisiones SDF, objetos flexibles y sysid.
- python/mujoco/sysid/: código Python reutilizable para identificación de sistemas y ajuste de parámetros.
- MuJoCo Warp: módulo para ejecutar la simulación en GPU (mencionado en los cambios de código).

## Avisos
- Requisitos: partes del código requieren compilación de C/CUDA; MuJoCo Warp menciona CUDA 12.4 y capturas de grafo de CUDA (sin confirmar si es obligatorio para todos los usos).
- Licencia: Apache 2.0 (uso gratuito, pero hay que respetar la licencia).
- Límites del material:
  - Los geomas SDF estáticos se prueban solo en los vértices del objeto flexible, sin usar bordes o esquinas del geoma contra caras del flex; crestas o bordes afilados más estrechos que el espaciamiento de la malla pueden atravesar el objeto (se sugiere refinar la malla o usar rigid="true").
  - El podado broad-phase para plugins SDF asume que el gradiente del campo de distancia cumple ||∇φ|| ≤ 2.
  - Los contactos con cuerpos en movimiento y otros tipos de geoma mantienen sus filas de restricción nativas.
- Riesgos: los cambios incluyen fechas de diciembre de 2026 y una versión 4.1.0 fechada el 1 de diciembre de 2026, lo que sugiere una versión muy reciente o futura; sin confirmar si es estable para producción.
- Costo: no se menciona costo explícito; es de código abierto, pero la aceleración por GPU puede requerir hardware NVIDIA (sin confirmar).

## ¿Sirve para sus proyectos?
No. Sus proyectos son conectores a APIs, modelos propios de IA, apps web y automatizaciones. MuJoCo es un simulador de física local para robótica y simulación de cuerpos rígidos y flexibles; no es un conector a APIs web, no es una herramienta de IA generativa ni está diseñado para apps web. Solo sería útil si necesita generar datos de simulación física realista para entrenar sus propios modelos, lo cual no parece ser el enfoque principal de sus proyectos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
