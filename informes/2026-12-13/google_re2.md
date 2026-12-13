# google/re2

_Se leyeron 15,000 de 40,384 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: RE2 es una biblioteca de expresiones regulares rápida y segura escrita en C++.
UTILIDAD: media

## Qué es
- Es una biblioteca de expresiones regulares escrita en C++.
- Fue creada por Google y se usa en producción desde 2006.
- Su objetivo principal es la seguridad: permite usar expresiones regulares de usuarios no confiables sin riesgo.
- Garantiza que el tiempo de búsqueda crece de forma lineal con el tamaño del texto de entrada.
- No soporta referencias inversas (backreferences) ni afirmaciones de mirada (look-around), porque esas funciones requieren retroceso y pueden ser lentas o inseguras.
- Tiene dos modos: POSIX y Perl (el predeterminado es Perl).
- El repositorio tiene 9862 estrellas.

## Qué hay nuevo
- El material no describe novedades recientes.
- El paquete de Python tiene la versión 1.1.20261208 (sin confirmar si es la versión más reciente del repositorio).

## Cosas útiles
- Código fuente completo en C++ para compilar y usar.
- Wrapper oficial para Python llamado `google-re2` (publicado en PyPI).
- Ejemplos de código C++ para buscar coincidencias completas o parciales y extraer partes del texto.
- Carpeta `app/` con un ejemplo de aplicación web que usa WebAssembly para analizar expresiones regulares en el navegador.
- Herramientas para ejecutar pruebas y medir rendimiento (benchmarks).
- Documentación de sintaxis en `doc/syntax.html`.
- Wrappers no oficiales para otros lenguajes, como Node.js, Ruby, Java y JavaScript.
- Licencia de estilo BSD, que suele permitir uso gratuito.

## Avisos
Requisitos:
- Para compilar desde código fuente se necesita un compilador C++17 y la biblioteca Abseil.
- Para ejecutar pruebas se necesitan GoogleTest y Benchmark.
- Está escrito en C++; para usarlo desde otros lenguajes se necesita un wrapper.

Límites:
- No soporta referencias inversas ni look-around assertions.
- Las repeticiones contadas (como `x{n,m}`) rechazan valores mínimos o máximos mayores a 1000.
- No hace normalización de Unicode; si se necesita, hay que normalizar el texto y la expresión antes de usarla.
- Usa un presupuesto de memoria configurable; si se agota, falla de forma controlada.

Licencia y costos:
- Los archivos indican una licencia de estilo BSD (sin confirmar si es completamente gratuita para todos los usos).
- El material no menciona costos de uso.

Riesgos:
- El repositorio no acepta solicitudes de extracción (pull requests) de GitHub; los cambios se discuten en el rastreador de problemas y la lista de correo.

## ¿Sirve para sus proyectos?
Sí, con límites.
Por qué:
- Puede ser útil en automatizaciones y apps web para validar o extraer texto con expresiones regulares de forma rápida y segura.
- Tiene wrapper para Python y un ejemplo de WebAssembly, lo que ayuda en apps web y scripts personales.
- No es una herramienta de inteligencia artificial ni tiene conectores listos para APIs de IA, por lo que no sirve directamente para proyectos de IA con modelos propios.
- Requiere saber C++ o usar un wrapper en otro lenguaje.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
