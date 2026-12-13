# google-gemini/gemini-cli

_Se revisaron los cambios: 1 commits, 2 archivos._

EN UNA LÍNEA: Corrección en el análisis de comandos Bash para evitar que órdenes ocultas o maliciosas se salten las políticas de seguridad.

UTILIDAD: Media

## Qué es
Es la herramienta oficial de terminal (CLI) de Google que permite usar el asistente de inteligencia artificial Gemini directamente desde la línea de comandos.

## Qué cambió
Se corrigió un fallo de seguridad interno en la forma en que la herramienta analiza comandos de Bash (`packages/core/src/utils/shell-utils.ts`):
- Se alineó la detección de comentarios (`#`), espacios en blanco especiales y saltos de línea con el comportamiento real de Bash.
- Antes, ciertas combinaciones de caracteres (como tabuladores escapados, retornos de carro de Windows o caracteres de control) podían engañar al analizador haciéndole creer que una orden era un comentario seguro, cuando en realidad Bash sí la ejecutaba.
- Se agregaron validaciones estrictas y más de 1.100 líneas de pruebas para bloquear o pedir confirmación al usuario ante estas discrepancias sintácticas.

## Cosas útiles
- **Para usuarios generales:** Ninguna novedad de cara al usuario final (no hay APIs nuevas ni modelos nuevos).
- **Para desarrolladores:** Si programas herramientas en Node.js/TypeScript que analizan y ejecutan comandos de terminal de forma segura, los archivos modificados contienen una implementación avanzada con Tree-sitter para detectar trampas de sintaxis en Bash.

## Avisos
- **Riesgo solucionado:** Esta actualización mitiga riesgos de seguridad donde un comando peligroso podía colarse y ejecutarse sin permiso. Es recomendable mantener la herramienta actualizada.
- **Licencia:** Apache-2.0 (código abierto).
- **Costos:** La herramienta se conecta a los modelos de Gemini; el acceso a la API puede ser gratuito según el nivel de uso (sin confirmar), pero está sujeto a los límites de cuenta de Google.

## ¿Sirve para sus proyectos?
- **Proyectos personales con IA gratis:** Sí, sirve como una interfaz lista para interactuar con Gemini desde la terminal sin tener que programar un cliente desde cero.
- **Apps web y automatizaciones:** No directamente. El cambio mostrado es un parche interno para su ejecutable de terminal; no es una librería diseñada para construir páginas web ni sustituye a la API oficial de Gemini para tus propios servidores.
