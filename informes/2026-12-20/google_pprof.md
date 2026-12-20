# google/pprof

_Se revisaron los cambios: 5 commits, 10 archivos._

EN UNA LÍNEA: Herramienta de análisis de rendimiento que mejora su seguridad contra archivos maliciosos y corrige la compatibilidad en computadoras Mac con procesadores Apple Silicon (ARM64).

UTILIDAD: Baja

## Qué es
Es una herramienta oficial (creada en el entorno de Google y Go) que sirve para medir, visualizar y analizar el rendimiento de programas (por ejemplo, ver en qué gasta tiempo el procesador o cuánta memoria RAM consume una aplicación).

## Qué cambió
* **Seguridad al guardar archivos:** Se limpian los nombres internos de los datos recibidos para evitar que un archivo malicioso use rutas como `../` para guardarse en carpetas no autorizadas del sistema.
* **Protección contra descompresión infinita:** Al leer archivos comprimidos en formato `.gzip`, ahora se fija un límite máximo de 2 GB. Esto evita que un archivo comprimido malicioso bloquee o agote la memoria del sistema.
* **Corrección para Mac ARM64:** En procesadores ARM64 (como los chips M1, M2 o M3 de Apple), ahora selecciona correctamente la sección adecuada de los archivos binarios combinados ("fat Mach-O").
* **Limpieza de código antiguo:** Se eliminó una función en desuso que sustituía variables antiguas (`$attr`) en mapas de memoria legados.
* **Mantenimiento interno:** Se actualizó una herramienta técnica de pruebas (`actions/setup-go`).

## Cosas útiles
* **Ejemplos de código seguro en Go reutilizables:**
  * Una función para limpiar textos y nombres de archivo quitando caracteres peligrosos (función `sanitize` usando `strings.Map`).
  * Un método para descomprimir archivos `.gzip` de forma segura limitando los bytes leídos (`io.LimitReader`) para no saturar la memoria.
* *Nota:* No incluye modelos de inteligencia artificial ni APIs gratuitas de IA.

## Avisos
* **Límite nuevo:** Cualquier archivo de perfil comprimido que supere los 2 GB al descomprimirse dará error y será rechazado.
* **Compatibilidad:** Quienes dependían del reemplazo de `$attr` en mapas de memoria de formatos muy antiguos perderán esa funcionalidad.
* **Requisitos:** Requiere el lenguaje Go para compilarse o usarse como librería.
* **Licencia:** No se especifica en los cambios mostrados (habitualmente este proyecto usa licencias libres de Google, *sin confirmar en este extracto*).

## ¿Sirve para sus proyectos?
No. Sus proyectos están orientados a automatizaciones, aplicaciones web e integración con modelos y APIs de inteligencia artificial. Esta herramienta no ofrece funciones de IA ni de automatización de tareas cotidianas; es únicamente una utilidad técnica para medir el rendimiento interno y consumo de recursos de software.
