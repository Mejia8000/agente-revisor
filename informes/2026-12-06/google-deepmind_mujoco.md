# google-deepmind/mujoco

_Se revisaron los cambios: 3 commits, 25 archivos._

EN UNA LÍNEA: Actualización del motor de física MuJoCo que acelera la detección de colisiones con SIMD, corrige contactos duplicados en mallas deformables y ajusta sensores de contacto.

UTILIDAD: Baja

## Qué es
Es un simulador de física de propósito general desarrollado en C/C++ (propiedad de Google DeepMind), utilizado principalmente en investigación de robótica, biomecánica y aprendizaje por refuerzo.

## Qué cambió
* **Aceleración SIMD en mallas:** Se empaquetan las aristas de envolventes convexas en bloques de 4 elementos (estructura de arreglos / SoA) dentro de `mjModel` para mallas de al menos 10 vértices, optimizando la búsqueda geométrica mediante instrucciones vectoriales (SIMD).
* **Deduplicación de contactos en IPC (`mj_ipc`):** Se eliminan pares de contacto idénticos y coincidentes en las costuras o bordes durante la resolución interna, cálculo de mérito y fricción en simulaciones deformables, evitando picos artificiales de rigidez.
* **Límite en sensores táctiles:** Se aplica el corte o límite de rango (`sensor_cutoff`) a los sensores de contacto táctil en el módulo acelerado por GPU (`mujoco_warp`).
* **Actualización de enlaces (bindings):** Los nuevos campos del modelo se sincronizaron en las interfaces de Python, Unity (C#) y WebAssembly (Wasm).

## Cosas útiles
* **Bindings actualizados:** Quienes usen MuJoCo desde Python, Unity o navegadores web (Wasm) cuentan automáticamente con las nuevas propiedades en la estructura `mjModel`.
* No se incluyen nuevos modelos de IA, APIs gratuitas ni funciones reutilizables fuera del contexto de este simulador de física.

## Avisos
* **Compatibilidad de modelos binarios/estructuras:** Se modificó la estructura `mjModel` con nuevos campos (`nmeshhullvert`, `mesh_hullblk`, etc.), lo que altera el diseño en memoria en C, C#, Python y WebAssembly.
* **Licencia:** Apache 2.0 (código abierto y gratuito).
* **Requisitos:** Requiere compiladores C/C++ modernos compatibles con extensiones SIMD (AVX/NEON) si se compila desde el código fuente.

## ¿Sirve para sus proyectos?
No. Sus proyectos están enfocados en aplicaciones web, automatizaciones y conectores con APIs de inteligencia artificial. MuJoCo es una herramienta especializada en simulación de física avanzada y robótica; no aporta funciones para desarrollo web estándar, automatización de flujos de trabajo ni consumo de modelos de lenguaje. (Sin confirmar: únicamente tendría utilidad si a futuro desarrolla una aplicación web orientada a simulación física 3D en el navegador usando WebAssembly).
