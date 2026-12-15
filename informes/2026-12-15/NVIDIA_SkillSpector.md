# NVIDIA/SkillSpector

_Se revisaron los cambios: 47 commits, 30 archivos._

EN UNA LÍNEA: 
Actualización del escáner de seguridad para extensiones de agentes de IA con mejor detección de comandos shell, validación estricta de rutas en Windows y salida de error ante escaneos incompletos.

UTILIDAD: 
Media (útil como herramienta de auditoría de seguridad si utilizas agentes con herramientas externas o MCP, pero no aporta funcionalidad directa a tus aplicaciones web).

## Qué es
Es un escáner de seguridad de código abierto desarrollado por NVIDIA. Analiza "skills", extensiones y herramientas para agentes de Inteligencia Artificial (como las de MCP, Claude Code o Codex) antes de que las instales, detectando malware, comandos peligrosos, robo de datos e inyecciones de texto ("prompt injection").

## Qué cambió
- **Cierre estricto en la consola (CLI)**: A partir de ahora, si el escaneo no termina de analizar todo el contenido porque se le agotó el tiempo asignado o el límite de salida ("budget"), el comando CLI termina con código de salida `1` (fallo de seguridad) para evitar instalar componentes a ciegas. Se añadió la opción `--allow-budget-limits` si se desea volver al comportamiento anterior.
- **Inspección segura de rutas en Windows**: Se añadió un nuevo módulo (`windows_path.py`) que usa llamadas directas al sistema operativo Windows para comprobar si una carpeta o archivo es legítimo sin activar accesos ocultos a redes externas ni seguir accesos directos engañosos (uniones o "reparse points"). Se rechazan rutas a dispositivos de Windows y flujos de datos alternativos (ADS).
- **Rastreo de variables en comandos de Bash/Shell**: Ahora el analizador es capaz de rastrear variables y listas que luego se ejecutan (por ejemplo, cuando un script guarda un programa en `TOOL=echo` o `CMD=(...)` y después lo ejecuta con `exec "$TOOL"`).
- **Correcciones en Markdown y JSON**: Se ajustó el analizador para evitar confundir llaves `{}` de fragmentos JSON o textos entre paréntesis en tablas de Markdown con comandos ejecutables.
- **Archivos comprimidos (ZIP/TAR)**: Cualquier archivo binario o no reconocido dentro de un archivo comprimido ahora reduce el porcentaje de cobertura y se marca como incompleto, a menos que sea una imagen común válida (PNG, JPEG, BMP).
- **Detección de idioma**: Al escanear en lote, ahora se da prioridad al idioma usado en las instrucciones principales (`SKILL.md`) en lugar de promediar los archivos secundarios.

## Cosas útiles
- **Inspección sin costo de API**: El analizador estático y las reglas YARA funcionan completamente en local con la opción `--no-llm`, sin necesidad de gastar saldo en modelos de pago.
- **Código de verificación de archivos en Windows (`windows_path.py`)**: Ejemplo reutilizable en Python (con `ctypes`) para validar si una ruta en Windows es un archivo o directorio real sin caer en trampas de enlaces simbólicos o bloqueos de red.
- **Reglas de detección estática para Bash**: Lógica en Python para desarmar y verificar sintaxis de scripts Bash sin ejecutarlos.

## Avisos
- **Requisitos**: Requiere Python (probado en versiones recientes como 3.13) y Node.js si se utiliza la extensión de Pi. En Windows necesita acceso a un intérprete de Python válido para comprobar rutas locales.
- **Límites en scripts complejos**: Si un comando es demasiado dinámico o se construye en tiempo de ejecución de formas impredecibles, el analizador lo marcará como incompleto (lo que ahora provocará que falle el comando con código 1 salvo que se desactive).
- **Licencia**: Licencia Apache 2.0 (código abierto permisivo).
- **Costos**: El análisis de patrones estáticos es gratuito; el análisis semántico profundo requiere configurar un modelo LLM (*sin confirmar* si existe algún proveedor gratuito integrado por defecto; habitualmente requiere claves de API externas).

## ¿Sirve para sus proyectos?
**No** para la construcción diaria de tus aplicaciones web, conectores de API o modelos propios, ya que este repositorio no es una librería para crear funciones ni una base de datos. 
**Sí**, de forma preventiva, únicamente si tus automatizaciones o agentes de IA descargan y ejecutan "skills", herramientas de terceros o servidores MCP desconocidos, pues te permite escanearlos automáticamente antes de darles acceso a tu entorno.
