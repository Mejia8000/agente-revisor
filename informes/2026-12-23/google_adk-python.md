# google/adk-python

_Se revisaron los cambios: 4 commits, 9 archivos._

EN UNA LÍNEA: Google actualizó su kit de herramientas Python para crear agentes de IA con varias correcciones de errores.
UTILIDAD: media

## Qué es
Hecho: Es un kit de herramientas de código abierto escrito en Python para crear, evaluar y desplegar agentes de IA con flexibilidad y control.
Hecho: El repositorio tiene 22 803 estrellas.
Suposición: Es un producto oficial de Google (sin confirmar).

## Qué cambió
Hecho: Al resumir eventos antiguos de una conversación, el programa ahora descarta el resumen si la IA lo dejó incompleto (por ejemplo, por límite de tokens o seguridad) y conserva el historial original.
Hecho: Los registros de respuesta ahora incluyen el texto generado por el modelo, recortado a 300 caracteres para no llenar el registro.
Hecho: La documentación del servicio de sesiones de Vertex AI corrige el ejemplo de tiempo mínimo: ahora indica 86 400 segundos (24 horas) en lugar de 7 200 segundos.
Hecho: Al crear archivos Docker para desplegar agentes, el programa revisa si hay dependencias locales y ajusta el orden en que se copian los archivos y se instalan los paquetes.

## Cosas útiles
(modelos, APIs o herramientas gratis, ejemplos de código que se puedan reutilizar)
Hecho: El material incluye pruebas de código que se pueden reutilizar para verificar resúmenes de conversación y registros de respuestas.
Hecho: Se agregó una función para acortar textos largos en registros.
Suposición: Hay modelos o APIs gratis disponibles para usar con este kit (sin confirmar; el material no lo menciona).

## Avisos
(requisitos, licencia, costos, límites, riesgos)
Hecho: Se necesita saber usar Python y el kit ADK.
Hecho: Según el código, Vertex AI exige al menos 24 horas de TTL para las sesiones.
Suposición: Usar este kit o servicios relacionados puede tener costo (sin confirmar; el material no menciona precios).
Suposición: La licencia es de código abierto, pero el tipo exacto no se indica en el material (sin confirmar).
Riesgo: Si el orden de instalación en Docker no es correcto, el agente desplegado podría no funcionar.

## ¿Sirve para sus proyectos?
(sus proyectos: proyectos personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones). Di sí o no y por qué.
Sí, si ya usan o quieren usar el kit ADK de Python para crear agentes, conectores a APIs o automatizaciones, porque las correcciones evitan perder historial de conversaciones y fallos al desplegar.
No, si buscan modelos de IA gratis listos para usar, porque este material no incluye modelos ni APIs gratuitas.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
