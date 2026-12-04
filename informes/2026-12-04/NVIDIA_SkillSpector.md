# NVIDIA/SkillSpector

_Se revisaron los cambios: 1 commits, 14 archivos._

EN UNA LÍNEA:
Lanzamiento de SkillSpector 2.13.9 que corrige errores en el escáner de seguridad para agentes de IA y añade controles estrictos para publicar el paquete.

UTILIDAD: Media

## Qué es
Es una herramienta de código abierto que audita y escanea la seguridad de herramientas y habilidades ("skills") para agentes de inteligencia artificial (como extensiones MCP o Claude Code) antes de instalarlas. Revisa si hay código malicioso, vulnerabilidades en librerías o riesgos de inyección de instrucciones (*prompt injection*).

## Qué cambió
- **Ajustes en el escáner:** Corrige la lectura de documentos Markdown, hojas grandes de Excel, comandos de consola (`printf`), enlaces defectuosos y la ubicación exacta de fallos en archivos de configuración MCP.
- **Gestión de memoria y modelos:** Divide las solicitudes grandes para no superar los límites de tokens de los modelos de lenguaje y corrige un bloqueo (*deadlock*) al limpiar metadatos de modelos.
- **Control de dependencias:** Añade compatibilidad para consultar vulnerabilidades mediante copias locales de la base de datos OSV y mantiene el tope de alertas por paquete.
- **Seguridad en la publicación:** Añade scripts obligatorios en GitHub Actions para verificar que las versiones cuenten con la aprobación de otro desarrollador y pasen pruebas de regresión automáticas antes de subirse a PyPI o GitHub.

## Cosas útiles
- **Escaneo local gratuito:** Permite auditar carpetas o herramientas de agentes desde la terminal de forma estática y sin costo usando el parámetro `--no-llm`.
- **Código reutilizable para CI/CD:** Los archivos `check_release_approval.py` y `check_release_regressions.py` sirven como ejemplo de cómo validar aprobaciones de GitHub y comparar versiones empaquetadas (*wheels*) contra versiones anteriores.

## Avisos
- **Requisitos:** Requiere Python (utiliza 3.12 en sus pruebas) y la herramienta de gestión `uv`.
- **Licencia:** Apache-2.0 (permite uso personal y comercial).
- **Costos:** El escáner es gratis si se ejecuta en modo estático (`--no-llm`). Si se activa el análisis con modelos de lenguaje, requiere claves de API de pago (OpenAI, Anthropic, etc.).
- **Nombres de modelos:** La documentación hace referencia a modelos como "gpt-6.1-sol" o "claude-5.5" (sin confirmar si son nombres de prueba o soporte para futuras versiones aún no públicas).

## ¿Sirve para sus proyectos?
**Sí**, si en tus automatizaciones o aplicaciones web piensas integrar herramientas externas mediante el protocolo MCP o darles acceso a ejecutar código. Te servirá para analizar esas funciones de forma gratuita (sin gastar saldo de API con `--no-llm`) y asegurarte de que no incluyan instrucciones maliciosas. Si tus proyectos son únicamente conectores simples o interfaces web sin agentes autónomos, no lo necesitas.
