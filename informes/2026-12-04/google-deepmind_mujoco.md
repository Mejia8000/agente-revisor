# google-deepmind/mujoco

_Se revisaron los cambios: 8 commits, 39 archivos._

EN UNA LÍNEA: MuJoCo es un simulador de física de Google DeepMind que agregó soporte para objetos deformables interpolados en contacto IPC, corrigió espejos, sensores y rayos, y fixó varios errores de simulación.

UTILIDAD: media

## Qué es
Hecho: MuJoCo (Multi-Joint dynamics with Contact) es un simulador de física de propósito general del repositorio público google-deepmind/mujoco, con 18 719 estrellas.
Hecho: Simula cuerpos rígidos y objetos deformables llamados "flexes" (cables, telas, mallas), con contacto y colisiones.
Hecho: El material muestra cambios en código fuente C/C++, Python, documentación y pruebas.
Suposición: sin confirmar que todo el software sea gratuito o de código abierto, porque el material no menciona la licencia ni los costos.

## Qué cambió
Hechos (según los archivos del repositorio):
- Se agregó soporte para flexes interpolados (dof="trilinear" y dof="quadratic", en modo volumen y superficie) en el modo de contacto experimental IPC (<flag ipc="enable"/>).
- Se corrigió la renderización de espejos de caja en Filament: ahora reflejan en su cara frontal y ocultan objetos detrás de ellos.
- Se corrigieron fallos en los sensores táctiles y de tacto, y en rayos lanzados a geoms SDF en precisión simple.
- Se corrigieron aceleraciones NaN en el integrador discreto cuando tolerance es 0.
- Se rechazan valores negativos de rigidez y amortiguación de aristas de flexes.
- Se optimizó el cálculo de cajas envolventes (AABB) y el reajuste del BVH dinámico para flexes.
- Se corrigió un error de CUDA (error 701) en solucionadores Newton dispersos con muchos contactos y pocos mundos.
- Se corrigió la proyección de cajas en SDF para evitar errores de redondeo lejos de la caja.
- Se agregó detección de rayo contra sitios de tipo malla (mj_raySiteMesh).
- Se actualizaron la documentación (XMLreference, changelog, SKILL.md) y muchas pruebas unitarias.

Suposiciones:
- sin confirmar que todos estos cambios estén ya en una versión publicada estable, porque el material muestra commits y diffs sin un número de versión único para el conjunto.

## Cosas útiles
- Código fuente en C/C++ con bindings de Python.
- Ejemplos de XML para flexes (ropas, telas, mallas tetraédricas) en documentación y pruebas.
- Funciones reutilizables: mj_flexInterpNodes, mj_flexInterpVert, mj_raySiteMesh, mjc_ipcOwnsFlexFlex, mjc_ipcOwnsFlexGeom.
- Modo IPC para contacto sin intersecciones en objetos deformables, sin necesidad de descomposición convex ni SDFs.
- Tests de ejemplo en test/engine/ y test/user/ que muestran uso de flexes, IPC, sensores y rayos.

## Avisos
- El modo IPC es experimental según la documentación.
- Algunos cambios de CUDA mencionan requisitos de registros y versiones (CUDA 13.2 ptXas) para kernels de Warp.
- El material no menciona licencia, costos ni requisitos de instalación específicos.
- Los flexes interpolados tienen límites: banda de detección fija de 3 mm, velocidad de convergencia 0.05 m/s, y asumen modelos en metros con grosores en milímetros.
- No se debe combinar el modo IPC con las banderas fwdinv o sleep, y el solucionador no puede ser PGS en ese modo.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones. MuJoCo es un simulador de física escrito principalmente en C/C++, no un conector a APIs web ni una herramienta para crear apps web. Solo sería útil si necesitan simular entornos físicos realistas para entrenar o probar modelos de IA de robótica, lo cual no parece ser el enfoque principal de sus proyectos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
