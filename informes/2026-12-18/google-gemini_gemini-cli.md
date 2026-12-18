# google-gemini/gemini-cli

_Se revisaron los cambios: 4 commits, 19 archivos._

EN UNA LÍNEA: Correcciones internas en Gemini CLI que mejoran la estabilidad de servidores MCP, el recorte de textos en JSON y la configuración del agente de navegador.

UTILIDAD: Media

## Qué es
Es una herramienta de código abierto de Google para utilizar agentes de inteligencia artificial basados en Gemini directamente desde la consola o terminal del sistema operativo.

## Qué cambió
- **Tiempos de espera y fallos rápidos en MCP:** Se separó el tiempo límite de espera (*timeout*) para descubrir herramientas en servidores MCP (ahora es de 10 segundos por defecto, frente a los 60 segundos de conexión y 10 minutos de ejecución). Si el servidor devuelve identificadores erróneos o se cierra la conexión, el sistema cancela el proceso de inmediato en lugar de quedarse congelado esperando.
- **Control estricto de tamaño en salidas de herramientas:** Al recortar las respuestas de herramientas externas para que no sobrepasen el límite de bytes en memoria (64 KB), ahora se calcula el tamaño real que ocuparán una vez convertidas al formato JSON (donde ciertos caracteres especiales y comillas ocupan más espacio).
- **Ajustes del agente de navegador:** Se corrigió un problema donde el agente web no tomaba en cuenta las configuraciones personalizadas del archivo `settings.json` (como el límite de turnos o el modelo asignado).
- **Nombres de contenedores Docker:** Se corrigió la lectura del nombre de la imagen Docker en entornos aislados (*sandbox*) cuando la dirección incluye un número de puerto (por ejemplo, `localhost:5000/imagen`).

## Cosas útiles
- **Ejemplos de lógica reutilizable:** La función para medir cuántos bytes ocupará un texto al convertirse a JSON (`jsonEscapedByteLength`) sin necesidad de llamar siempre a funciones pesadas es una técnica útil para controlar el consumo de memoria en cualquier aplicación con LLMs.
- **Manejo de MCP:** El código muestra cómo gestionar desconexiones limpias y límites de tiempo (*timeouts*) diferenciados al comunicarse con herramientas bajo el protocolo MCP.

## Avisos
- **Licencia:** Apache-2.0 (código abierto permisivo).
- **Costos:** Requiere conexión con la API de Google Gemini; dependiendo del modelo y del volumen de uso, puede consumir cuota gratuita de Google AI Studio o generar costos de pago por uso (sin confirmar según la cuenta del usuario).
- **Requisitos:** Requiere entorno Node.js / TypeScript para compilar y Docker si se ejecutan herramientas en contenedores aislados.

## ¿Sirve para sus proyectos?
Sí. Si utilizas la terminal para automatizaciones con Gemini o estás desarrollando conectores que usen el protocolo MCP, estas correcciones evitan bloqueos de 10 minutos cuando un servidor secundario falla y previenen errores al enviar datos largos a las APIs. No obstante, si tus proyectos son aplicaciones web independientes que no usan esta herramienta de consola específica, los cambios solo te servirán como referencia técnica de código.
