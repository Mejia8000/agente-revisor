# google/flatbuffers

_Se revisaron los cambios: 10 commits, 21 archivos._

EN UNA LÍNEA: Biblioteca de serialización de datos de alto rendimiento cuyos cambios recientes solo incluyen mantenimiento de documentación, pruebas automáticas y formularios de GitHub.

UTILIDAD: Baja

## Qué es
FlatBuffers es una herramienta creada por Google para empaquetar y transmitir datos entre programas de manera eficiente en memoria. A diferencia de formatos como JSON, permite leer los datos directamente desde la memoria sin tener que desempaquetarlos o transformarlos previamente. Admite múltiples lenguajes de programación (C++, Python, Java, Go, TypeScript, Swift, Rust, entre otros).

## Qué cambió
No se agregaron funciones al código principal del producto; todos los cambios son tareas internas de mantenimiento:
- **Mejoras en pruebas automáticas (CI):** Se optimizó la ejecución de pruebas en GitHub Actions para que solo evalúen los lenguajes de programación afectados por cada cambio y compilen en paralelo, haciéndolas más rápidas.
- **Formularios de reporte:** Se crearon nuevos formularios estructurados en GitHub para reportar fallos y solicitar funciones.
- **Documentación:** Se trasladó la explicación del esquema de versiones (que usa fechas en formato `Año.Mes.Día` en lugar del versionado semántico tradicional) de la Wiki de GitHub al sitio oficial de documentación (`flatbuffers.dev`).
- **Actualización de dependencias:** Se actualizaron versiones de acciones de GitHub (como `checkout` y `action-gh-release`) y librerías en los ejemplos de Go con gRPC y pruebas de TypeScript.
- **Gestión de incidencias:** Se configuró el bot de tareas inactivas para que no cierre automáticamente los reportes marcados como errores (`bug`) o temas de seguridad (`security`).

## Cosas útiles
- **Herramienta gratuita y abierta:** Todo el código es de uso libre (licencia Apache 2.0).
- **Ejemplos de código:** El repositorio contiene carpetas de ejemplos (como la integración con gRPC en Go recientemente actualizada), útiles como referencia si se decide implementar FlatBuffers.
- No ofrece modelos de IA ni APIs web gratuitas integradas.

## Avisos
- **Complejidad adicional:** Para usar FlatBuffers es obligatorio definir esquemas (`.fbs`) y compilarlos con una herramienta llamada `flatc`, lo que añade pasos extra en comparación con el intercambio de datos estándar (como JSON).
- **Esquema de versiones propio:** Usan numeración por fechas (`YY.M.D`), por lo que un cambio de número no indica necesariamente incompatibilidades o rupturas de código.
- **Impacto de las pruebas:** Se redujeron las combinaciones probadas en las solicitudes de cambio (PR) para ganar velocidad (sin confirmar: esto asume que la reducción de pruebas no deja escapar errores menores antes de integrar a la rama principal).

## ¿Sirve para sus proyectos?
No. 
Para proyectos personales de automatizaciones, aplicaciones web estándar o conexiones a APIs de inteligencia artificial, el formato estándar JSON o los tipos de datos nativos de cada lenguaje son mucho más sencillos de implementar y mantener. FlatBuffers está pensado para situaciones de rendimiento crítico (como videojuegos, procesamiento masivo o sistemas embebidos), y además esta tanda de cambios solo abarca mantenimiento interno del proyecto sin impacto en esas funciones.
