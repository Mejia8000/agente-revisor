# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 3 commits, 11 archivos._

EN UNA LÍNEA: TensorRT-LLM es una herramienta de NVIDIA para ejecutar modelos de lenguaje grandes de forma eficiente en tarjetas gráficas NVIDIA mediante una API de Python.
UTILIDAD: baja

## Qué es
- Es un repositorio de NVIDIA llamado TensorRT-LLM con 15 213 estrellas.
- Según su descripción, ofrece una API de Python fácil de usar para definir modelos de lenguaje grandes (LLM).
- Incluye optimizaciones para hacer inferencia (respuesta del modelo) de forma eficiente en GPUs de NVIDIA.
- Tiene componentes para crear entornos de ejecución en Python y C++ que coordinan la inferencia.

## Qué cambió
- Se corrigieron enlaces relativos en el archivo README de Beam.
- Se actualizó un archivo con duraciones de pruebas basado en OpenSearch de los últimos 7 días.
- Se registró el archivo de bloqueo (lock file) más reciente del pipeline nocturno.
- Se actualizaron versiones de librerías en archivos poetry.lock, por ejemplo regex de 2026.12.2 a 2026.12.6, termcolor de 3.3.0 a 3.4.0, typeguard de 4.6.1 a 4.7.0 y blake3 de 1.0.11 a 1.0.12.
- Se cambió el commit y la fecha en el archivo metadata.json de escaneo de seguridad.
- Se ajustó la versión mínima de blake3 en pyproject.toml.
- Se ajustó la versión mínima de regex en triton_backend/pyproject.toml.

## Cosas útiles
- API de Python para definir y ejecutar LLM.
- Componentes para crear runtimes de inferencia en Python y C++.
- El material no muestra ejemplos de código listos para copiar ni modelos gratuitos descargables.

## Avisos
- Requiere tarjetas gráficas (GPU) de NVIDIA para funcionar según su descripción.
- El material no muestra la licencia, ni si hay costos, ni límites de uso.
- Los cambios recientes son principalmente de mantenimiento (dependencias y enlaces), no funciones nuevas confirmadas.
- No se confirma que sea gratuito para proyectos personales sin hardware NVIDIA.

## ¿Sirve para sus proyectos?
No. Sus proyectos son de IA gratis con conectores a APIs, modelos propios, apps web y automatizaciones. Esta herramienta está enfocada en optimizar inferencia en hardware NVIDIA y no se presenta como un conector gratuito a APIs ni como solución para apps web o automatizaciones sencillas sin GPU NVIDIA.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
