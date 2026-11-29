# NVIDIA/warp

_Se revisaron los cambios: 4 commits, 53 archivos._

EN UNA LÍNEA:
Actualización de mantenimiento interno que amplía las reglas para desarrolladores y limpia el código de pruebas y comentarios.

UTILIDAD:
Baja

## Qué es
NVIDIA Warp es una herramienta de programación en Python diseñada para realizar simulaciones físicas, robótica y cálculos matemáticos complejos acelerados por tarjetas gráficas (GPU).

## Qué cambió
* **Nuevas guías de desarrollo:** Se añadieron instrucciones detalladas en `AGENTS.md`, `CONTRIBUTING.md` y la carpeta de registro de cambios sobre cómo redactar pruebas, medir el rendimiento, escribir documentación y estructurar mensajes de confirmación de cambios (*commits*).
* **Limpieza de comentarios:** Se retiraron las menciones a números de errores o solicitudes antiguas (como `GH-1234`) del código fuente y de los nombres de las funciones de prueba.
* **Optimización de pruebas:** Se eliminaron llamadas repetitivas e innecesarias de sincronización de la tarjeta gráfica (`wp.synchronize()`) en los archivos de prueba.
* **Publicaciones añadidas:** Se incorporaron referencias a nuevas investigaciones científicas que utilizan Warp en robótica y movimiento 3D.
* **Ajustes menores de sintaxis:** Pequeñas correcciones en cómo se declaran los parámetros de dispositivos en funciones internas.

## Cosas útiles
* No se incluyen modelos de IA descargables, APIs web ni nuevas herramientas gratuitas.
* Los ejemplos de código del cambio son exclusivos para el mantenimiento de su propio sistema de pruebas internas.

## Avisos
* **Licencia:** Código abierto bajo la licencia Apache 2.0.
* **Requisitos:** Requiere Python y está optimizado principalmente para equipos con tarjetas gráficas NVIDIA (CUDA), aunque incluye funciones básicas para procesadores comunes (CPU).
* **Límites y riesgos:** Las guías advierten explícitamente evitar comandos que puedan dejar la memoria de la GPU en estados de error (*traps*), lo que podría afectar a otros procesos.

## ¿Sirve para sus proyectos?
No. Warp está especializado en simulación física para robótica y gráficos por computadora avanzados. No está diseñado para conectar APIs de texto/visión, crear aplicaciones web ni gestionar automatizaciones de tareas. Además, las modificaciones recientes son solo de orden interno del repositorio.
