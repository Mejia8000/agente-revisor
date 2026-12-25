# google/error-prone

_Se revisaron los cambios: 92 commits, 300 archivos._

EN UNA LÍNEA: Error Prone es una herramienta de Google que encuentra errores comunes en código Java mientras se compila.

UTILIDAD: baja

## Qué es
- Repositorio: google/error-prone, con 7298 estrellas.
- Descripción oficial: atrapar errores comunes de Java como errores de compilación.
- Es una herramienta para el compilador de Java (javac).
- Licencia visible en los archivos: Apache License 2.0.

## Qué cambió
- Se agregó soporte para Markdown Javadoc (JEP 467).
- Se movieron verificaciones de expresiones regulares a RegexMatchers.
- Se agregó soporte para JUnit 5 en assertThrows.
- Se eliminó la verificación CatchingUnchecked.
- Se agregó la clase ContextCache para caché por compilación.
- Las banderas de severidad ahora respetan el orden de la línea de comandos.
- CI usa JDK 21 y JDK 25; se quitó JDK 23.
- Dependabot espera 14 días entre actualizaciones (antes 7).
- Las instantáneas se publican en GitHub Packages, no en Sonatype.
- Se actualizaron dependencias (Dagger 2.61, checker-qual 4.5.0).

## Cosas útiles
- Código abierto bajo licencia Apache 2.0.
- Ejemplos de verificadores y pruebas para código Java.
- Archivos pom.xml que indican uso con Maven.
- APIs internas para crear verificadores propios de Java (BugChecker, VisitorState).

## Avisos
- Requisito: funciona solo con código Java y el compilador javac.
- Requisito: se necesita JDK (CI usa JDK 21 y 25).
- Licencia: Apache 2.0.
- Costo: el código es gratuito; no se menciona costo de uso.
- Límites: no sirve para lenguajes que no sean Java.
- Riesgos: cambiar la configuración de severidad puede ocultar o mostrar más advertencias.

## ¿Sirve para sus proyectos?
No. Es una herramienta exclusiva para Java y sus proyectos (IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones) no indican que usen Java (sin confirmar).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
