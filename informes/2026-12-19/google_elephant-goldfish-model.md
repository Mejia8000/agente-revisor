# google/elephant-goldfish-model

_Se revisaron los cambios: 1 commits, 7 archivos._

EN UNA LÍNEA: Se actualizó la documentación para aclarar que el plugin EGM ya se puede instalar y usar en la versión web de ChatGPT, no solo en la de escritorio.

UTILIDAD: Baja

## Qué es
Es un plugin de código abierto (`elephant-goldfish-model` o EGM) creado por Google. Sirve para revisar especificaciones, planes y código de software utilizando agentes de inteligencia artificial en varias aplicaciones compatibles (como ChatGPT, Codex, Claude Code o Antigravity).

## Qué cambió
Solo cambió la documentación y textos de la página web del proyecto:
- Se quitó la advertencia que decía que el enlace de ChatGPT funcionaba únicamente en la aplicación para computadoras (escritorio).
- Ahora se indica formalmente que el plugin se puede instalar directamente tanto en ChatGPT web como en la aplicación de escritorio.
- Se menciona que dentro de ChatGPT (web o escritorio) se puede usar `egm-in-chat` para hacer revisiones directamente dentro de la conversación actual.

## Cosas útiles
- **Enlace del plugin:** Se proporciona la página directa para instalarlo en ChatGPT: `https://chatgpt.com/plugins/plugins_6aeb90f47ec88191a3c107e01d3eb357`.
- **Comando de prueba:** Mencionan un script para empaquetar el plugin y probarlo de forma privada: `python3 scripts/pack_plugin.py --target openai --output /tmp/egm-chatgpt`.

## Avisos
- **Requisitos de cuenta:** El uso de plugins en ChatGPT suele requerir suscripciones de pago de OpenAI (*sin confirmar en este texto*).
- **Limitaciones técnicas:** Para revisiones completas e independientes se requieren sistemas capaces de ejecutar subagentes aislados; en ChatGPT web las revisiones se limitan a la conversación activa mediante `egm-in-chat`.
- **Costos y licencias:** El cambio no especifica costos de uso de las IAs ni cambios en licencias; depende de las plataformas donde se instale (*sin confirmar*).

## ¿Sirve para sus proyectos?
No. El cambio es únicamente una corrección de texto en manuales de instalación para usuarios de ChatGPT. No proporciona código reutilizable para crear tus propias aplicaciones, no ofrece conectores ni APIs gratis, ni modelos propios que puedas descargar o integrar en tus automatizaciones personales.
