# google/langextract

_Se revisaron los cambios: 2 commits, 6 archivos._

EN UNA LÍNEA: Google actualizó su librería Python langextract para extraer datos organizados de texto con IA, corrigiendo cómo busca y carga los proveedores de modelos.

UTILIDAD: media

## Qué es
- langextract es una librería de Python.
- Extrae información estructurada (datos organizados) de texto sin estructura usando modelos de lenguaje (IA).
- Vincula cada dato extraído con su lugar original en el texto (source grounding).
- Tiene visualización interactiva.
- Tiene 39.407 estrellas en su repositorio.

## Qué cambió
- Se corrigió cómo se exportan las partes internas (__all__) de los paquetes providers y _compat.
- Ahora algunas partes se cargan solo cuando se necesitan (carga perezosa).
- Se corrigió el buscador de proveedores (router.resolve_provider) para que no oculte errores si falta un módulo (ImportError).
- Ahora busca proveedores sin distinguir mayúsculas ni minúsculas, también por el nombre de la clase.
- Se agregó un campo class_name al registro de proveedores.
- Se agregaron pruebas automáticas para verificar que las exportaciones funcionan y que los errores se reportan.

## Cosas útiles
- El código menciona proveedores: gemini, openai, ollama y schemas. (sin confirmar si son gratis o requieren pago)
- Hay ejemplos de código en las pruebas para registrar proveedores y crear modelos de IA.
- Se puede usar resolve_provider para elegir un proveedor por nombre o por nombre de clase.

## Avisos
- Requiere Python.
- Se necesita un modelo de lenguaje o un servicio de IA para usarlo; el material no dice si es gratis.
- El material no menciona la licencia.
- El material no menciona costos ni límites de uso.
- Los cambios son correcciones internas, no funciones nuevas principales para el usuario.

## ¿Sirve para sus proyectos?
Sí. Porque menciona proveedores como ollama (para modelos propios o locales), openai y gemini (para conectarse a APIs de IA), y la librería está hecha para extraer información con IA, lo que encaja con proyectos personales, apps web y automatizaciones. (sin confirmar que sea gratuito ni que funcione directamente en apps web sin trabajo adicional)

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
