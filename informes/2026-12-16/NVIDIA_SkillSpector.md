# NVIDIA/SkillSpector

_Se revisaron los cambios: 38 commits, 16 archivos._

EN UNA LÍNEA: Herramienta de seguridad de NVIDIA que analiza extensiones y herramientas para agentes de IA para detectar código dañino o robo de datos antes de instalarlas.

UTILIDAD: Media

## Qué es
Es un programa de seguridad (un analizador o escáner) desarrollado por NVIDIA. Su función es revisar carpetas, archivos y proyectos creados para asistentes y agentes de IA (como Claude Code o servidores del protocolo MCP) antes de que los instales en tu ordenador, comprobando si contienen virus, instrucciones peligrosas ocultas, robo de contraseñas o comandos destructivos.

## Qué cambió
En esta actualización (versión 2.14.0, que integra mejoras acumuladas de la versión 2.13):
- **Mejor lectura de archivos:** Ahora detecta con más precisión comandos ocultos dentro de textos explicativos (archivos Markdown), scripts de Python sin extensión y código de consola (Bash y PowerShell), reduciendo tanto falsas alarmas como revisiones incompletas.
- **Soporte para más formatos:** Puede inspeccionar archivos empaquetados y comprimidos (como archivos ZIP, `.pyz`, `.tar.gz` y libros de Excel).
- **Ajustes en los tiempos de espera:** Se corrigió el tiempo de espera del motor de reglas de detección (YARA) para que una pausa momentánea del procesador no cancele el análisis por error.
- **Mayor seguridad propia:** El contenedor del escáner ahora funciona sin permisos de administrador (usuario no privilegiado), aísla las descargas con Git y bloqueó el conector con el proveedor "Codex CLI" porque permitía leer claves privadas del sistema del usuario.
- **Control estricto de respuestas de IA:** Si se usa un modelo de IA para ayudar en la revisión y este responde de forma cortada o con errores, el escáner lo marca como "análisis incompleto" en lugar de dar un falso visto bueno de seguridad.

## Cosas útiles
- **Modo 100 % local y gratuito:** Puede ejecutarse sin conexión a modelos de pago (`use_llm: False`), realizando análisis de seguridad únicamente mediante reglas estáticas sobre el código y texto.
- **Detección sin ejecutar código:** Permite analizar paquetes sospechosos de forma pasiva, sin necesidad de abrirlos ni correr sus comandos.
- **Integraciones:** Ofrece soporte para reportes en formato estándar (SARIF y JSON) y terminal.

## Avisos
- **Licencia:** Código abierto bajo licencia Apache-2.0 (gratuita para uso personal y comercial).
- **Requisitos:** Requiere un entorno con Python para funcionar.
- **Problema conocido en Windows:** Debido a protecciones de escritura segura pensadas para sistemas tipo Linux/Mac (POSIX), guardar el informe directamente en un archivo con el parámetro `--output` da error en Windows; en ese sistema se debe enviar el resultado a la consola y redirigirlo a un archivo manualmente.
- **Costos con IA:** Si decides activar el análisis asistido por IA, requerirá tus propias claves de API y generará gastos según el proveedor configurado (por ejemplo, NVIDIA Build usa por defecto el modelo GLM-5.3).
- **Límites de seguridad:** El sistema advierte explícitamente que un análisis que termine sin alertas no garantiza al 100 % que una extensión sea inofensiva, solo que no superó los límites ni coincidió con los patrones dañinos conocidos.

## ¿Sirve para sus proyectos?
**No** para la creación directa de tus proyectos, pero **Sí** como herramienta secundaria de protección. 

- **Por qué No:** No es una librería para construir aplicaciones web, ni para conectar APIs, ni para entrenar o ejecutar tus propios modelos de IA. No añade funcionalidades a tus aplicaciones.
- **Cuándo Sí te sirve:** Únicamente si en tus automatizaciones o en tu entorno de trabajo acostumbras a descargar "skills", plugins o servidores MCP creados por terceros y quieres asegurarte de que no incluyan código malicioso antes de utilizarlos en tu máquina. *(Uso como filtro automático previo: sin confirmar).*
