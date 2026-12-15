# google/cadvisor

_Se revisaron los cambios: 1 commits, 2 archivos._

EN UNA LÍNEA: Herramienta de Google para medir el consumo de recursos de contenedores, que ahora corrige un fallo cuando un contenedor se borra muy rápido.

UTILIDAD: Baja

## Qué es
Es un programa para servidores Linux que analiza y mide cuánta memoria, procesador (CPU) y red están usando los contenedores de software (como Docker).

## Qué cambió
Se arregló un error en el código de vigilancia del sistema:
* Si un contenedor o grupo de recursos se crea y se borra casi al instante, antes provocaba un fallo. Ahora el sistema detecta si la carpeta ya no existe (`os.IsNotExist`) y simplemente ignora el evento sin lanzar un error.
* Se añadieron pruebas automáticas (`watcher_test.go`) para verificar que el sistema maneja bien los contenedores que desaparecen de golpe.

## Cosas útiles
* **Ejemplo de código en Go:** Muestra cómo capturar y silenciar limpiamente un error cuando una ruta ya no existe en el sistema operativo usando `os.IsNotExist(err)`.
* La herramienta en sí es gratuita y de código abierto para monitorizar servidores.

## Avisos
* **Licencia:** Apache-2.0 (permisiva, uso libre comercial y personal).
* **Requisitos:** Funciona específicamente en sistemas Linux (usa directivas `//go:build linux` y llamadas internas del núcleo de Linux como `cgroups` e `inotify`).
* **Límites:** No es una biblioteca para programar aplicaciones web ni una API de inteligencia artificial; es una herramienta de infraestructura y administración de servidores.

## ¿Sirve para sus proyectos?
No. No te sirve directamente porque no ofrece modelos de IA, no ayuda a conectar con APIs de inteligencia artificial, ni acelera el desarrollo de aplicaciones web o automatizaciones. Solo te sería de ayuda (sin confirmar) en un caso muy puntual: si más adelante decides montar tus propios servidores avanzados y necesitas vigilar cuánta memoria consume cada contenedor.
