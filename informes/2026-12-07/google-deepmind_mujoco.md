# google-deepmind/mujoco

_Se revisaron los cambios: 6 commits, 25 archivos._

EN UNA LÍNEA: Actualización del simulador de física MuJoCo que optimiza la velocidad del motor matemático y mejora la precisión en materiales deformables y renderizado 3D.

UTILIDAD: Baja

## Qué es
MuJoCo es un motor de simulación física de código abierto (desarrollado por Google DeepMind) diseñado principalmente para robótica, biomecánica y entrenamiento de inteligencia artificial mediante aprendizaje por refuerzo.

## Qué cambió
- **Aceleración de cálculos (entre 5% y 23% más rápido en ciertas escenas con deformables):** Al usar el método de resolución "Newton" en tiempo discreto, el motor ahora se salta por defecto el cálculo de aceleraciones sin restricciones (`qacc_smooth`) y términos intermedios (`efc_b`), ahorrando operaciones innecesarias.
- **Mejoras en varillas elásticas y deformables (1D flex):** Ahora se calcula y suma la energía de torsión y flexión en `mj_energyPos` tanto en la versión normal para procesador (CPU) como en la versión acelerada por tarjeta gráfica (MuJoCo Warp).
- **Corrección en el renderizado gráfico (Filament):** Los campos de elevación (*heightfields*) ahora se dibujan usando los mismos dos triángulos por celda que usa el motor de colisiones físicas, evitando discrepancias entre lo que se ve y lo que choca.
- **Mayor precisión numérica:** Se añadió un paso de ajuste final en la conversión de matrices de rotación a cuaterniones (`mju_mat2Rot`) para evitar saltos o impurezas numéricas microscópicas, y se corrigió el manejo de cuaterniones no normalizados en articulaciones esféricas/libres.
- **Estabilidad en contactos (IPC):** Se ajustó la rigidez de contacto en mallas interpoladas para que la física no cambie de comportamiento simplemente por hacer la malla visual o geométrica más fina.

## Cosas útiles
- **Código de física y matemáticas:** Rutinas optimizadas en C y Python (Warp) para cálculo de matrices y dinámica deformable.
- **Instrucción de migración de código:** Si usas la API en C o Python y necesitas el valor `qacc_smooth`, debes invocar la función `mj_fwdAcceleration` justo después de `mj_forward`.
- No ofrece modelos de lenguaje, ni APIs web de texto/visión gratuitas.

## Avisos
- **Riesgo de compatibilidad (Breaking change):** Si un programa existente dependía de leer directamente `mjData.qacc_smooth` o `mjData.efc_b` bajo el integrador discreto con Newton, ahora encontrará estos valores en cero a menos que ejecute la función correspondiente bajo demanda.
- **Requisitos:** Requiere entorno de ejecución en C/C++ o Python, y dependencias especializadas de compilación gráfica o cálculo matricial.
- **Licencia:** Apache 2.0 (código abierto, gratuito y de uso comercial permitido).

## ¿Sirve para sus proyectos?
No. Sus proyectos están enfocados en aplicaciones web, conectores para APIs de inteligencia artificial y automatizaciones. MuJoCo es un simulador físico orientado a robótica y cálculos mecánicos pesados, por lo que no aporta componentes utilizables para desarrollo web estándar ni flujos de datos con APIs. Solo tendría utilidad si a futuro decides crear un entorno de simulación 3D o robótica (sin confirmar).
