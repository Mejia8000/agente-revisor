# google/adk-python

_Se revisaron los cambios: 8 commits, 44 archivos._

EN UNA LÍNEA:
Actualización de seguridad y estabilidad en el kit de agentes de Google que bloquea archivos externos no autorizados en comunicación entre agentes (A2A), pagina herramientas MCP y asegura la autenticación OAuth2.

UTILIDAD: Media

## Qué es
Es el kit de herramientas oficial de Google en Python (`google/adk-python`) para programar, conectar y desplegar agentes de inteligencia artificial mediante código. Permite coordinar llamadas a modelos, conectar herramientas externas (como servidores MCP) y comunicar agentes entre sí mediante el protocolo Agent-to-Agent (A2A).

## Qué cambió
* **Seguridad en archivos compartidos entre agentes (A2A):** Anteriormente, un usuario o agente externo podía enviar un enlace a un archivo (`file_uri`, por ejemplo de Google Cloud Storage) y el modelo lo abría usando las credenciales del propio agente receptor. Ahora se incluye `FileUriPolicy`, que por defecto bloquea todos los archivos externos no verificados y los sustituye por un texto de aviso, permitiendo autorizar únicamente carpetas o dominios de confianza.
* **Soporte completo de paginación en MCP:** Si un servidor MCP tiene muchas herramientas y las devuelve en varias páginas, el cliente ahora lee todas las páginas seguidas (hasta un tope de 100 páginas y controlando bucles) en lugar de quedarse solo con la primera.
* **Protección contra ataques en OAuth2 (CSRF):** Al reanudar una sesión que requería autenticación OAuth2, ahora se valida estrictamente y en tiempo constante (`secrets.compare_digest`) que el parámetro `state` coincida con el generado originalmente por el servidor.
* **Corrección en la cadena de plugins:** Los plugins que no modificaban un evento devolvían el objeto tal cual en vez de `None`, lo que bloqueaba la ejecución de los siguientes plugins en la lista. Se corrigió para que la cadena continúe.
* **Validación de flujos de trabajo (`Workflow`):** Si defines un flujo pasando un grafo preconstruido directamente (`graph=...`), ahora se valida su estructura (nodos desconectados o inalcanzables) igual que si se hubiera creado paso a paso con aristas (`edges`).
* **Cálculo de tokens en caché:** En respuestas de varios saltos (multi-hop), se corrigió un error que inflaba el tamaño estimado de la memoria caché al sumar tokens de entrada repetidos.

## Cosas útiles
* **Control de acceso a archivos (`FileUriPolicy`):** Puedes restringir qué enlaces de archivos puede procesar tu agente, evitando que lea datos privados del servidor:
  ```python
  from google.adk.a2a.converters import FileUriPolicy
  from google.adk.a2a.executor.config import A2aAgentExecutorConfig

  # Permitir solo archivos dentro de una carpeta específica de Google Cloud Storage
  config = A2aAgentExecutorConfig(
      file_uri_policy=FileUriPolicy.allow_prefixes('gs://mi-bucket-publico/entradas/'),
  )
  ```
* **Lógica de paginación para MCP:** El código en `mcp_toolset.py` sirve como referencia práctica para recorrer cursores de paginación (`next_cursor`) al consumir servidores MCP en Python.

## Avisos
* **Cambio de comportamiento por defecto:** Si ya usabas comunicación entre agentes (A2A) enviando archivos adjuntos mediante enlaces (`file_uri`), estos empezarán a ser bloqueados a menos que configures explícitamente una política de permisos con `FileUriPolicy.allow_prefixes(...)` o `FileUriPolicy.allow_all()`.
* **Licencia y Costos:** La librería tiene licencia de código abierto (Apache 2.0). Usarla es gratis, pero las llamadas a modelos de Google (Gemini API o Vertex AI) dependen de las cuotas de Google Cloud (Gemini ofrece niveles gratuitos con límites de uso por minuto, pero requiere tarjeta de crédito para activar ciertas funciones en la nube; *sin confirmar* costos para cuentas nuevas en Vertex AI).

## ¿Sirve para sus proyectos?
**Sí.** Es relevante para tus proyectos si vas a crear automatizaciones o aplicaciones web con agentes en Python que consuman APIs mediante el estándar MCP o la API gratuita de Gemini. La corrección en la paginación de herramientas MCP y la mejora en la cadena de plugins evitan fallos si integras múltiples servicios externos. Si no usas el ecosistema de Google ni el protocolo A2A y prefieres modelos locales (vía Ollama u otros frameworks más ligeros), su utilidad será baja y te bastará con librerías estándar.
