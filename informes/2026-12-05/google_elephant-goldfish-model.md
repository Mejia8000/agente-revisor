# google/elephant-goldfish-model

_Se revisaron los cambios: 3 commits, 3 archivos._

EN UNA LÍNEA: Este repositorio es un complemento de código abierto para diseñar y revisar software con agentes.
UTILIDAD: media

## Qué es
Hechos:
- Es un complemento (plugin) de código abierto.
- Su propósito es diseñar y revisar software usando agentes.
- Pertenece al repositorio google/elephant-goldfish-model.
- Tiene 25 010 estrellas en GitHub.

## Qué cambió
Hechos:
1. Guía de lluvia de ideas (docs/designs/brainstorm.md): se agregó una sección llamada "Alternatives Weighed" para listar opciones rechazadas durante la ideación y la razón de cada rechazo.
2. Preguntas frecuentes (docs/faq.md): se agregó una respuesta sobre cómo compartir un ejemplo de revisión de forma segura. Dice que el complemento escribe archivos localmente y no publica ni envía datos (según el archivo privacy.md, que no se muestra aquí). Antes de compartir, hay que quitar secretos, credenciales, nombres personales, rutas internas, URLs y datos privados del proyecto. Se debe revisar tanto el diseño como los hallazgos, porque los resultados pueden repetir texto de las entradas. No se deben publicar transcripciones completas de la sesión. Se sugiere incluir: diseño antes de la revisión, hallazgo y evidencia, decisión del dueño del documento y razón (incluyendo hallazgos rechazados), diseño después si cambió, duración y costo. Se pueden compartir ejemplos limpios en la categoría de discusiones llamada "Show and tell" de GitHub.
3. Pruebas de enlaces (tests/unit/test_link_integrity.py): se actualizó el código para verificar enlaces entre archivos Markdown. Ahora acepta guiones bajos en las etiquetas de encabezado (slugs) como hace GitHub. Se agregó una prueba que comprueba que los guiones bajos se mantienen. Se agregó una verificación de que el ancla (texto después de # en un enlace) coincida con un encabezado del archivo de destino. Se agregó una prueba que falla si el ancla no existe.

## Cosas útiles
- Ejemplo de código reutilizable: pruebas en Python para validar que los enlaces internos y las anclas de archivos Markdown funcionen correctamente.
- Plantilla del FAQ: una lista de qué incluir al compartir un ejemplo de revisión (diseño antes y después, hallazgo, evidencia, decisión, duración y costo).
- No se mencionan modelos, APIs ni herramientas gratis en el material mostrado.

## Avisos
- No se muestra la licencia, por lo que no se sabe si permite uso comercial (sin confirmar).
- No se muestran requisitos de instalación ni costo (sin confirmar).
- El FAQ dice que el complemento no publica ni envía datos, pero el archivo de privacidad (privacy.md) no se incluye en este material, por lo que no se puede verificar desde aquí (sin confirmar).
- Riesgo: los resultados de la revisión pueden repetir texto de las entradas, por lo que hay que revisarlos antes de compartir para no filtrar información privada.
- Las pruebas de enlaces solo cubren archivos Markdown y rutas locales en disco.

## ¿Sirve para sus proyectos?
No. Sus proyectos requieren IA gratis, conectores a APIs y modelos propios, pero este material no confirma que el complemento sea gratuito, ni que incluya conectores a APIs, ni que soporte modelos propios (sin confirmar). Podría ser útil para revisar diseños de apps web o automatizaciones, pero no hay evidencia suficiente en esta revisión.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
