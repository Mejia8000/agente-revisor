# google/magika

_Se revisaron los cambios: 18 commits, 63 archivos._

EN UNA LÍNEA: Magika es una herramienta de Google que identifica qué tipo de archivo es (imagen, audio, documento, etc.) mirando su contenido y usando inteligencia artificial.
UTILIDAD: alta

## Qué es
- Es un proyecto público de Google en GitHub llamado magika.
- Detecta el tipo de contenido de un archivo (tipo MIME, grupo, descripción y extensiones) sin basarse solo en la extensión del nombre.
- Usa un modelo de inteligencia artificial llamado standard_v3_3 junto con reglas y detectores de formato binario.
- Tiene versiones para Rust, Python, JavaScript/TypeScript y una herramienta de línea de comandos (CLI).
- La versión en desarrollo soporta 430 tipos de archivo; las versiones publicadas (CLI 1.1.0, Rust 1.1.0, Python 1.0.3) soportan 216 tipos.

## Qué cambió
Hechos:
- Se agregaron 30 tipos de archivo nuevos al catálogo, por ejemplo: Lotus 1-2-3, audio AMR, imagen de arranque de Android, archivo ASAR de Electron, DirectX shader, archivo de salto de Windows, MPEG, StuffIt, Unity AssetBundle y VCDIFF.
- Se agregaron 30 archivos de prueba para esos formatos.
- Se agregaron detectores en Rust para reconocer esos formatos por su contenido binario.
- Se actualizaron las definiciones de tipos en Python y JavaScript/TypeScript.
- Se corrigió la instalación automática en Windows en los procesos de prueba de GitHub (ahora usa PowerShell si no hay unzip).
- Se eliminaron pasos que creaban borradores de publicación en GitHub al lanzar paquetes de Python y JavaScript.
- Se simplificaron los flujos de integración continua (menos trabajos y menos permisos).
- Se agregó la librería tomli como dependencia para Python versiones menores a 3.11.
- La documentación web cambió de 401 a 430 tipos de contenido soportados.

Suposiciones (sin confirmar):
- Que todos los nuevos detectores funcionan sin errores en todos los sistemas operativos.
- Que los cambios en los procesos de publicación no afectan la entrega de paquetes a los usuarios.

## Cosas útiles
Hechos:
- Código fuente disponible en Rust, Python y JavaScript/TypeScript para copiar o adaptar.
- Lista de tipos de archivo en assets/content_types.yaml y archivos JSON generados.
- Ejemplos de cómo definir nuevos tipos de archivo en los archivos content.rs, content_type_label.py y content-type-label.ts.
- Herramienta de línea de comandos incluida para probar la detección de archivos.
- Modelo de inteligencia artificial incluido (standard_v3_3).

Suposiciones (sin confirmar):
- Que el código se puede reutilizar sin problemas legales (no se muestra el archivo de licencia en el material).
- Que el modelo de inteligencia artificial funciona sin conexión a internet.

## Avisos
Hechos:
- Para usar la librería nativa se necesita compilar código Rust (se usa maturin en los procesos de prueba).
- En Python versiones menores a 3.11 se necesita instalar tomli adicionalmente.
- Los procesos de publicación requieren permisos y cuentas en PyPI, TestPyPI o npm.
- Las versiones publicadas actualmente detectan menos tipos de archivo (216) que la versión en desarrollo (430).

Suposiciones (sin confirmar):
- Que el uso es gratuito (no se muestra el archivo de licencia en el material).
- Que no hay costos por usar el modelo de inteligencia artificial localmente.

## ¿Sirve para sus proyectos?
Sí.
Por qué:
- Es útil para proyectos personales con IA gratis porque permite clasificar archivos localmente sin depender de servicios externos (suponiendo que se ejecute localmente, sin confirmar).
- Sirve para apps web y automatizaciones porque tiene versiones para Python y JavaScript/TypeScript, y puede integrarse en flujos que necesitan saber qué tipo de archivo se subió o procesó.
- El código está disponible públicamente y se puede revisar antes de usarlo.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
