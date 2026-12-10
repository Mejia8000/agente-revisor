# google-deepmind/mujoco

_Se revisaron los cambios: 24 commits, 119 archivos._

EN UNA LÍNEA: Actualización del motor de física de DeepMind con mejoras de rendimiento en objetos deformables (telas y cuerpos blandos) y correcciones para simulaciones aceleradas por GPU.
UTILIDAD: Baja

## Qué es
MuJoCo es un simulador de física avanzado, gratuito y de código abierto creado originalmente para robótica, biomecánica y animación. Permite calcular con gran precisión cómo chocan, se mueven o se doblan diferentes objetos mecánicos y materiales flexibles. Es muy utilizado por investigadores para entrenar sistemas de inteligencia artificial (aprendizaje por refuerzo) que deben interactuar con el mundo físico.

## Qué cambió
* **Nueva estructura para cáscaras y telas:** Se cambió el método matemático para representar superficies deformables delgadas (reemplazando la interpolación anterior por jaulas de triángulos ajustadas), lo que elimina errores de rigidez y mejora el cálculo de flexión y elasticidad.
* **Mejora de velocidad en deformables:** Se optimizó el cálculo interno de fuerzas y matrices, logrando simulaciones en CPU entre un 11% y un 20% más rápidas para objetos flexibles.
* **Correcciones en la aceleración por GPU (MJX y MuJoCo Warp):**
  * Se corrigieron errores que producían valores inválidos (NaN) al calcular gradientes en tendones complejos.
  * Se aseguró que los sensores de aceleración reporten datos correctos cuando no hay contactos o colisiones activas.
* **Integración física más estable:** Se corrigió el cálculo de amortiguación en tendones y motores que conectan ramas distintas del mecanismo cinemático, evitando fuerzas artificiales que desestabilizaban la simulación.
* **Identificación de sistemas (SysID):** Se corrigió un fallo donde los parámetros marcados como fijos ("congelados") no se aplicaban, y se evitó la pérdida de decimales al procesar señales que vienen originalmente en números enteros.

## Cosas útiles
* **Ejemplos descargables listos para usar:** Incluye archivos de prueba nuevos y actualizados en la carpeta `model/flex/` que modelan conectores físicos reales (cables USB-C, Ethernet RJ45, latiguillos de fibra) y telas en movimiento.
* **Herramientas de Python gratuitas:** Paquetes como `mujoco`, `mujoco.rollout` y `mjx` (para correr miles de simulaciones en paralelo en tarjetas gráficas usando JAX) disponibles vía `pip`.

## Avisos
* **Rompe compatibilidad con modelos antiguos:** Si usabas simulaciones de cáscaras deformables con las opciones `dof="quadratic"` o `equality="strain"`, ahora fallarán; el proyecto exige cambiar a `dof="trilinear"` y `elastic2d="both"`.
* **Licencia y costos:** Es completamente gratuito bajo licencia Apache 2.0.
* **Requisitos técnicos:** Para compilar desde código fuente requiere herramientas de C++ y CMake; para su versión acelerada por GPU requiere entornos compatibles con CUDA/JAX.
* **Riesgos:** La simulación de físicas continuas es muy pesada en consumo de procesador o tarjeta gráfica si no se configuran bien los límites de paso de tiempo.

## ¿Sirve para sus proyectos?
**No.** 
Sus proyectos están enfocados en aplicaciones web, automatizaciones y conectores de APIs o modelos de IA (como procesamiento de lenguaje o visión). MuJoCo no es una biblioteca para crear flujos web ni para conectar modelos de lenguaje; es un motor matemático pesado exclusivo para simulación física, robótica o gemelos digitales 3D. A menos que sus automatizaciones requieran específicamente simular el movimiento de un brazo robótico o probar piezas mecánicas en 3D, no le aportará utilidad.
