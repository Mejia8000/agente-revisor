# google/elephant-goldfish-model

_Se revisaron los cambios: 1 commits, 4 archivos._

EN UNA LÍNEA: Se actualizaron las reglas de documentación para registrar la arquitectura y los motivos por los que el autor descarta alternativas de diseño.

UTILIDAD: baja

## Qué es
Es una herramienta (plugin) de código abierto para diseñar y revisar software utilizando agentes de inteligencia artificial mediante guías y formatos de documentos técnicos.

## Qué cambió
* **Registro de descartes:** En las especificaciones de diseño, si el autor decide no usar una alternativa técnica, basta con escribir `Rejected by author: [motivo técnico]` sin necesidad de incluir un enlace a internet (el enlace externo solo es obligatorio si el rechazo se le atribuye a otra persona).
* **Guía de arquitectura:** En el archivo de diseño (`design.md`), ahora se pide detallar la arquitectura (cómo se organizan los componentes, cómo fluyen los datos y el control) en cambios complejos, en lugar de anotar solo decisiones aisladas.
* **Pruebas internas:** Se actualizaron pruebas automáticas para verificar que estos nuevos textos y reglas existan en la documentación del repositorio.

## Cosas útiles
* No incluye modelos de inteligencia artificial, APIs gratis ni código ejecutable listo para copiar y pegar.
* Lo único que se puede tomar como referencia es la convención para anotar por qué descartaste una idea técnica en tus propios documentos de diseño (`Rejected by author: [motivo]`).

## Avisos
* El cambio solo afecta a archivos de texto con instrucciones (`.md`) y sus pruebas de formato.
* *Sin confirmar:* Para usar este repositorio en general, se asume que se requiere un entorno compatible con este plugin y configurar el acceso a modelos de agentes por separado.

## ¿Sirve para sus proyectos?
No. Esta actualización no incluye modelos de IA gratuitos, conectores de APIs, automatizaciones ni código funcional para aplicaciones web; únicamente contiene normas internas sobre cómo redactar documentos de diseño de software.
