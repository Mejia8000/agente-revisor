# google/elephant-goldfish-model

_Se revisaron los cambios: 8 commits, 32 archivos._

EN UNA LÍNEA: Herramienta de agentes de IA para revisar y documentar software que ahora es más segura al evitar ejecutar código ajeno y mejora el filtrado de sus reportes.

UTILIDAD: Baja

## Qué es
Es un complemento (*plugin*) de código abierto diseñado para asistentes de IA (como Claude Code, Codex o ChatGPT). Su función es ayudar a planificar, documentar y revisar diseños de software mediante agentes que analizan los documentos desde cero, sin estar influenciados por la conversación previa.

## Qué cambió
En las últimas modificaciones del repositorio:
- **Mayor seguridad al documentar proyectos:** La función para analizar código (`bootstrap`) ya no ejecuta formateadores externos (como `prettier`), scripts ni pruebas del proyecto. Ahora redacta el texto Markdown directamente y solo anota los comandos de verificación para que el humano los revise manualmente.
- **Reportes más estrictos:** En las revisiones completas, si un fallo crítico o grave (*Blocker* o *Major*) no incluye una cita exacta del documento revisado, se marca obligatoriamente como no verificado (*unverified*).
- **Evita menciones accidentales en GitHub:** El script que revisa cambios de código (*PRs*) ahora coloca un carácter invisible tras el `@` para evitar etiquetar o alertar a usuarios reales por error.
- **Actualización de guías y web:** Agregaron una sección de guías sobre cómo revisar documentos de diseño con IA, solucionaron avisos al generar su sitio web y añadieron ejemplos de prueba de aprobaciones (*proceed*) o pausas (*hold*).
- **Control de pruebas internas:** Se agregaron verificaciones para no permitir identificadores duplicados en las pruebas de sus habilidades.

## Cosas útiles
- **Función para desactivar menciones:** En `.github/scripts/review_pr.py` hay una técnica sencilla en Python que usa el carácter invisible `\u2060` para neutralizar menciones de usuario en Markdown sin romper el formato.
- **Lógica para bloques de código dinámicos:** En el mismo script hay código para calcular automáticamente cuántas tildes invertidas (``` ` ```) usar cuando se inserta código que ya contiene tildes invertidas dentro.
- **Técnicas de instrucciones para agentes:** En los archivos de habilidades (`SKILL.md`) hay ejemplos de cómo ordenarle a un modelo de lenguaje que solo lea archivos en rangos específicos y devuelva datos en JSON estricto sin inventar nombres ni ejecutar nada.
- *Nota sobre modelos o APIs gratis:* El proyecto no regala APIs ni incluye modelos descargables.

## Avisos
- **Licencia:** Apache 2.0 (código abierto). El proyecto aclara que no es un producto con soporte oficial de Google.
- **Costos y consumo:** Al utilizar múltiples agentes revisores en paralelo, el consumo de tokens (créditos o cuota de la IA que utilices) es considerablemente mayor que el de una conversación normal.
- **Límites de seguridad:** Las restricciones de escritura dependen de los permisos de la aplicación anfitriona (por ejemplo, tu terminal o editor), no del plugin por sí mismo.
- **Compatibilidad:** Requiere herramientas de desarrollo compatibles con subagentes (como Claude Code, Antigravity o Codex).

## ¿Sirve para sus proyectos?
**No.** 
Tus proyectos están enfocados en crear aplicaciones web, automatizaciones y conectores para APIs gratuitas o modelos propios. Este repositorio no es una librería de programación para integrar en tus apps ni ofrece modelos gratuitos; es una metodología con instrucciones (prompts y flujos) pensada para revisar arquitectura y planes técnicos dentro de entornos de pago o específicos como Claude Code o ChatGPT. Solo te resultaría útil (sin confirmar) si en el futuro decides adoptar su metodología para revisar la documentación de tus propios sistemas antes de programarlos.
