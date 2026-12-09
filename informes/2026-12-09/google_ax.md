# google/ax

_Se revisaron los cambios: 1 commits, 8 archivos._

EN UNA LÍNEA: Google agregó una guía rápida para ejecutar un agente de programación en su sistema AX de orquestación de agentes en un clúster local.

UTILIDAD: baja

## Qué es
Hecho: AX es un programa de código abierto de Google para organizar y ejecutar agentes de inteligencia artificial. El repositorio tiene más de 15 mil estrellas. El cambio agrega una guía rápida llamada Antigravity que muestra cómo hacer correr un agente que corrige una prueba fallante en un entorno aislado (sandbox) en tu propia computadora, usando Kubernetes local.
Suposición: ninguna.

## Qué cambió
Hecho: Se agregó un archivo de guía (docs/quickstart.md), una carpeta de ejemplos (examples/antigravity) con archivos de configuración YAML, y una fila nueva en la tabla del archivo README. El cambio consiste en un solo commit (#843).
Suposición: ninguna.

## Cosas útiles
Hecho: Ejemplos de código YAML que se pueden reutilizar: workspace.yaml, gateway.yaml, task-agent.yaml y task-probe.yaml. Guía paso a paso para instalar la herramienta de comandos `ax`, iniciar un clúster local, guardar una clave de API en un Secreto de Kubernetes y ejecutar tareas de agente. El ejemplo muestra cómo mantener una clave de API fuera del entorno aislado usando un Gateway que reemplaza encabezados de las solicitudes. La herramienta `ax` y el runtime AX son de código abierto.
Suposición: Que estos ejemplos sirven para hacer conectores a APIs o apps web (sin confirmar).

## Avisos
Hecho: Requisitos: una computadora con Linux o macOS, unas 4 CPUs y 8 GB de memoria libre; un motor de contenedores como Docker Engine, Docker Desktop, OrbStack o Colima, con kernel Linux 6.8 o más reciente. Se necesita una clave de API de Gemini de Google AI Studio en un proyecto de nivel pago. El modelo predeterminado usado en las pruebas (Gemini 3.1 Pro) no tiene nivel gratuito. AX está en versión 0.4, una vista previa para desarrolladores; sus comandos y APIs pueden cambiar antes de la versión 1.0. La opción `debug: true` es solo para desarrollo local. El Gateway adjunta la clave a todas las solicitudes al host de Gemini; el código dentro del entorno aislado puede usar la clave y gastar su cuota. Al promover una tarea a un clúster remoto, `ax promote` no copia los Secretos. No se menciona la licencia en el material revisado.
Costo: No se menciona costo de usar AX, pero se requiere una clave de Gemini de pago.
Suposición: Que todo el uso es gratis (sin confirmar). Que funciona en Windows (sin confirmar). Que soporta modelos propios de inteligencia artificial (sin confirmar).

## ¿Sirve para sus proyectos?
No. El ejemplo requiere una clave de Gemini de nivel pago y un modelo sin nivel gratuito, además de un clúster local de Kubernetes con varios gigabytes de memoria. No está enfocado en apps web ni en conectores simples, y el material no confirma que sirva para modelos propios ni para automatizaciones ligeras sin costo.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
