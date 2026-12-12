# google/flatbuffers

_Se revisaron los cambios: 3 commits, 17 archivos._

EN UNA LÍNEA: Actualización interna de FlatBuffers para limpiar variables en desuso, reforzar la seguridad de sus pruebas y definir reglas estrictas para contribuciones hechas con IA.

UTILIDAD: Baja

## Qué es
FlatBuffers es una biblioteca de Google diseñada para empaquetar y leer datos entre diferentes lenguajes de programación de manera muy rápida y con mínimo uso de memoria (permite acceder a los datos sin tener que desempaquetar todo el bloque primero).

## Qué cambió
* **Normas para asistentes de IA:** Se agregaron los archivos `AGENTS.md` y `.gemini/styleguide.md` con lineamientos estrictos para revisiones automáticas y aportes hechos con ayuda de IA. Prohíben expresamente incluir a inteligencias artificiales como autores o coautores en los registros del código.
* **Limpieza de código:** Se eliminaron variables y líneas de texto sin uso dentro de los generadores de código para múltiples lenguajes (C++, Python, Swift, TypeScript, Java, Dart y Kotlin).
* **Seguridad en flujos automáticos:** Se restringieron los permisos del flujo de trabajo de GitHub (`label.yml`) y se fijó una versión exacta de la acción para evitar riesgos de seguridad al procesar solicitudes externas.
* **Ajustes de pruebas y dependencias:** La prueba para el lenguaje Swift en Linux ahora usa contenedores directos, se corrigió la alineación de memoria en un archivo de prueba de 64 bits y se agregó un tiempo de espera de 7 días antes de que Dependabot genere ciertas actualizaciones.

## Cosas útiles
* No hay modelos de IA, APIs gratuitas ni funciones listas para copiar a tus aplicaciones.
* **Texto de referencia:** Las instrucciones en `AGENTS.md` pueden servirte como plantilla o ejemplo si en el futuro necesitas definir políticas de control de calidad y uso de IA en tus propios repositorios.

## Avisos
* **Requisitos para colaborar:** Si alguien aporta a este repositorio, el equipo exige responsabilidad humana total sobre cada línea y rechaza contribuciones que tengan etiquetas de coautoría atribuidas a herramientas de IA.
* **Licencia:** El proyecto utiliza la licencia Apache 2.0.

## ¿Sirve para sus proyectos?
No. 
Estos cambios son únicamente de mantenimiento técnico interno y normas de colaboración. Además, FlatBuffers en sí está pensado para sistemas donde el rendimiento y los microsegundos son críticos (como motores de videojuegos o sistemas embebidos); para aplicaciones web, automatizaciones y conectores de APIs de IA, suele ser más práctico y sencillo usar formatos habituales como JSON.
