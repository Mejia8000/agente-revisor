# NVIDIA/Megatron-LM

_Se revisaron los cambios: 9 commits, 56 archivos._

EN UNA LÍNEA: Megatron-LM incorpora correcciones clave de seguridad en su servidor de inferencia y optimiza el consumo de memoria en el entrenamiento de modelos a gran escala.

UTILIDAD: Baja

## Qué es
Es un sistema desarrollado por NVIDIA para entrenar y ejecutar modelos de inteligencia artificial gigantes (como la arquitectura de ChatGPT) repartiendo el procesamiento entre decenas o miles de tarjetas gráficas (GPUs) conectadas en red.

## Qué cambió
* **Correcciones de seguridad en el servidor de inferencia:**
  * **Cierre de accesos externos por defecto:** El servidor web y los canales internos de conexión ahora solo aceptan órdenes de la propia máquina (`127.0.0.1` en vez de `0.0.0.0`), ya que no cuentan con contraseñas ni cifrado.
  * **Protección contra manipulación de archivos:** Se corrigió un fallo donde el parámetro `debug_fname` permitía guardar archivos fuera de la carpeta permitida (escape de directorios).
  * **Límite contra saturación (ataques DoS):** Se añadió un filtro que limita el número de peticiones simultáneas y el peso total de datos en memoria para que el servidor no se caiga ante avalanchas de tráfico.
* **Ahorro de memoria y rendimiento:**
  * Se optimizó el proceso para transferir gradientes de peso directamente a los búferes de comunicación sin crear copias intermedias innecesarias.
  * Se redujo el consumo de memoria RAM/VRAM temporal al importar y descompactar modelos en formato comprimido MXFP4.
  * Se corrigió la lógica para guardar y cargar el estado del generador de números aleatorios (RNG) al salvar checkpoints del modelo.

## Cosas útiles
* **Ejemplo de limitador de tráfico web:** El código de la clase `_InflightHTTPLimit` (ubicado en `text_generation_server.py`) es un ejemplo útil de middleware en Python (ASGI) para proteger aplicaciones web basadas en Quart contra saturación de peticiones y memoria.
* **Conversión de pesos MXFP4:** La función `dequantize_mxfp4` sirve como referencia matemática y de código PyTorch para descomprimir pesos cuantizados a precisión estándar.

## Avisos
* **Hardware:** Requiere infraestructura pesada con tarjetas gráficas NVIDIA (generalmente clústeres de servidores); no está pensado para ejecutarse en computadoras estándar.
* **Riesgo en redes abiertas:** Si se decide abrir el servidor a otras máquinas configurando `0.0.0.0`, debe hacerse estrictamente dentro de una red privada protegida, pues la comunicación interna del motor carece de autenticación.
* **Licencia:** Apache 2.0 (código abierto de uso libre comercial y personal).

## ¿Sirve para sus proyectos?
**No.** Sus proyectos se enfocan en aplicaciones web, automatizaciones y conectores a APIs gratuitas o modelos ligeros. Megatron-LM es una herramienta de ingeniería pesada creada para centros de datos y supercomputadoras que entrenan modelos desde cero, por lo que resulta innecesariamente compleja y costosa para su entorno.
