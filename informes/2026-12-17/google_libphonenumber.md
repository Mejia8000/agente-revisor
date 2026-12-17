# google/libphonenumber

_Se revisaron los cambios: 7 commits, 61 archivos._

EN UNA LÍNEA: Actualización (versión 9.0.46) de la herramienta de Google para validar y dar formato a números telefónicos de todo el mundo.

UTILIDAD: Media

## Qué es
Es una librería de código creada por Google disponible para Java, C++ y JavaScript. Su función principal es leer, validar y dar el formato correcto a números de teléfono de diferentes países.

## Qué cambió
- Se publicó la versión 9.0.46 y se inició la preparación de la 9.0.47.
- En la versión de JavaScript, se puso un límite de 250 letras/números a la función que revisa el texto, para que funcione igual que en Java y C++.
- Se corrigió un fallo que provocaba que el formateo en tiempo real (mientras el usuario escribe) se desactivara antes de tiempo.
- En la versión de C++, se mejoró la velocidad para buscar números dentro de textos muy largos.
- Se actualizaron las listas de prefijos y reglas de teléfonos para varios países y territorios (como Alemania, Austria, Brasil, Noruega, Pakistán, Taiwán y Turquía, entre otros), además de datos sobre empresas telefónicas y zonas horarias.

## Cosas útiles
- **Librería gratuita:** Código listo para usar en proyectos de JavaScript (Node.js o navegador), Java o C++.
- **Página de pruebas:** Cuenta con una demo web en línea para probar cómo valida y formatea los números telefónicos.
- *(Sin confirmar)*: No incluye modelos de inteligencia artificial ni servicios en la nube; opera de forma directa con reglas y expresiones regulares locales.

## Avisos
- **Requisitos:** Necesitas programar en Java, C++ o JavaScript para integrarla.
- **Costos y límites:** Es totalmente gratuita. No sirve para hacer llamadas, enviar mensajes SMS ni saber si un número existe en la vida real; solo revisa si la estructura matemática y el prefijo son válidos.
- **Licencia:** *(Sin confirmar)* Generalmente este proyecto usa licencia Apache 2.0 (código abierto), aunque el fragmento analizado no incluye el texto de la licencia.

## ¿Sirve para sus proyectos?
**Sí** para apps web y automatizaciones, pero **no** para el núcleo de proyectos de IA.
- **Por qué sirve para apps web y automatizaciones:** Es la mejor opción si tienes formularios web o flujos de trabajo donde los usuarios ingresan números de teléfono y necesitas corregir el formato o asegurarte de que el código de país sea válido antes de guardarlo en una base de datos.
- **Por qué no para IA:** No contiene funciones de inteligencia artificial, modelos de lenguaje ni conectores con APIs de IA.
