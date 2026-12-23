# google/ax

_Se revisaron los cambios: 1 commits, 10 archivos._

EN UNA LÍNEA: Google agregó un ejemplo nuevo en su proyecto ax donde un agente mejora solo un programa de empaquetado usando rondas de prueba y la API de Gemini.

UTILIDAD: media

## Qué es
Hechos:
- ax es un programa gratuito de Google para organizar agentes (programas que actúan solos).
- El proyecto tiene 15 399 estrellas.
- Se agregó una carpeta llamada examples/research-loop con 10 archivos nuevos.
- Ese ejemplo muestra un ciclo: un agente edita un archivo llamado solver.py, otro programa lo califica sin ver los datos de prueba, y se queda solo con las versiones que obtienen un puntaje menor.
- El agente usa por defecto el modelo gemini-4-hydrogen-low.
- Se puede probar la parte de calificación en tu computadora sin instalar el grupo de computadoras (clúster), ejecutando python3 examples/research-loop/evaluate.py.
- Todo el código está bajo licencia Apache 2.0.

Suposiciones:
- Que el ejemplo funcione en una computadora personal sin instalar nada más: sin confirmar (el ciclo completo pide un grupo de computadoras ax y la herramienta ax).
- Que se pueda usar con modelos propios en lugar de Gemini: sin confirmar (el ejemplo está preparado para Gemini, aunque se puede cambiar el nombre del modelo en la configuración).

## Qué cambió
Hechos:
- Se agregó el ejemplo research loop.
- Se agregaron archivos: README.md, evaluate.py, example_test.go, gateway.yaml, program.md, run.sh, solver.py, task-verifier.yaml.tmpl, task-worker.yaml.tmpl, workspace.yaml.tmpl.
- El cambio se titula "examples: add research loop example (#904)".

Suposiciones:
- Ninguna.

## Cosas útiles
- evaluate.py: programa en Python que califica un solucionador y se puede ejecutar en tu computadora sin grupo de computadoras.
- solver.py: punto de partida escrito en Python con solo librería estándar.
- run.sh: script que muestra cómo organizar rondas de agentes, guardar resultados y quedarse con la mejor versión.
- Plantillas de configuración para crear tareas, espacios de trabajo y pasarelas en ax.
- Pruebas en Go que revisan que los archivos de configuración cumplan las reglas de ax.
- Ejemplo de cómo separar la tarea que escribe código de la tarea que califica, para que el agente no pueda trucar el puntaje.

## Avisos
- Requiere un grupo de computadoras ax en ejecución (por ejemplo, ax local start) y la herramienta de línea de comandos ax más nueva que la versión v0.4.0.
- Requiere una clave de API de Gemini guardada como un Secreto en el sistema.
- El uso de la API de Gemini puede tener costo o límites de uso: sin confirmar si es gratis en tu caso.
- solver.py no puede superar los 8192 bytes.
- Cada tarea completa debe quedar por debajo de 31 KiB.
- Un ciclo de tres rondas tarda unos 30 minutos, hasta 45 si se agotan los tiempos de espera.
- El archivo de instrucciones advierte que no es una barrera de seguridad contra un solver.py escrito para atacar la tarea de calificación.
- La documentación y los comentarios están en inglés.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, apps web y automatizaciones. Este ejemplo necesita un grupo de computadoras ax específico, una clave de API de Gemini (que puede tener costo) y no está diseñado para apps web. Solo la parte de evaluate.py se puede usar sin grupo de computadoras, pero eso por sí solo no es un conector de IA ni una automatización completa para sus proyectos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
