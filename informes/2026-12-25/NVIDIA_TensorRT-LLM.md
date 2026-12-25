# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 3 commits, 27 archivos._

EN UNA LÍNEA: El repositorio NVIDIA TensorRT-LLM actualizó su sistema interno de pruebas automatizadas para GPUs NVIDIA, pasando de leer configuraciones en Groovy a un archivo JSON central y ajustando cómo se dividen y limpian las pruebas.

UTILIDAD: baja

## Qué es
Hechos:
- TensorRT-LLM es un software de NVIDIA para ejecutar modelos de lenguaje grande (LLM) de forma eficiente en tarjetas gráficas NVIDIA (GPUs).
- Tiene una API de Python para definir modelos y componentes para crear entornos de ejecución (runtimes) en Python y C++.
- El repositorio tiene 15,360 estrellas.
- Los cambios mostrados pertenecen al sistema de pruebas automáticas internas (CI/CD) de NVIDIA, no al motor de IA en sí.

Suposiciones (sin confirmar):
- Que estos cambios hacen que las pruebas de NVIDIA sean más rápidas o estables.

## Qué cambió
Hechos:
- Se agregó el archivo jenkins/scripts/test_stage_configs.json con la lista de etapas de prueba, plataformas, cantidad de GPUs y divisiones.
- Se modificaron los scripts de Jenkins L0_MergeRequest.groovy y L0_Test.groovy para leer ese JSON y calcular dinámicamente cuántas divisiones usar en cada etapa.
- Se cambió el tiempo objetivo por división de aproximadamente 2 horas a aproximadamente 1 hora.
- Se modificó la limpieza de recursos en Slurm: ahora se borran inmediatamente archivos con credenciales y se deja la poda de imágenes compartidas a un trabajo programado.
- Se quitó el parámetro useClusterDurations de varias funciones de ejecución de pruebas.
- Se agregó en _node_share.py una espera de hasta 5 segundos para que un hilo de servidor termine al cerrar.
- Se agregaron y modificaron pruebas unitarias para validar estos cambios.

Suposiciones (sin confirmar):
- Que el archivo JSON reemplaza por completo al archivo Groovy para definir etapas (el material sugiere que es la fuente principal, pero algunos mapas aún quedan en Groovy).

## Cosas útiles
Hechos:
- El código está bajo licencia Apache 2.0 (se ve en los encabezados de los archivos modificados).
- Hay ejemplos de código en Python para leer configuraciones de etapas, calcular divisiones de pruebas y manejar hilos de servidor (en _node_share.py y en los scripts de cbts).
- El repositorio incluye una API de Python para TensorRT-LLM (según la descripción del repositorio).

Suposiciones (sin confirmar):
- Que estos ejemplos se pueden reutilizar fuera de la infraestructura de NVIDIA.

## Avisos
Hechos:
- El software está diseñado para GPUs NVIDIA; el material no menciona soporte para otras marcas de tarjetas gráficas.
- Entender los cambios requiere conocimientos de Jenkins, Groovy, Python, Slurm y Kubernetes.
- Algunos comentarios mencionan credenciales (tokens de Hugging Face/GitHub, OpenSearch, Artifactory) que se borran inmediatamente por seguridad.
- Licencia: Apache 2.0.

Suposiciones (sin confirmar):
- Que usar este código fuera de NVIDIA requiere tener acceso a su infraestructura de pruebas (Jenkins, Slurm, clústeres de GPU).

## ¿Sirve para sus proyectos?
No.
Por qué: Los cambios mostrados son parte del sistema interno de pruebas automatizadas de NVIDIA para sus propios clústeres de GPU y herramientas Jenkins/Slurm. No son modelos de IA, ni APIs para conectar modelos propios, ni herramientas para crear apps web o automatizaciones personales. Para proyectos personales con IA gratis, conectores a APIs o modelos propios, este material no ofrece utilidad directa.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
