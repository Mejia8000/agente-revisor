# NVIDIA/Megatron-LM

_Se revisaron los cambios: 7 commits, 34 archivos._

EN UNA LÍNEA: NVIDIA actualizó Megatron-LM, su programa para entrenar y ajustar modelos de IA generativa en muchas tarjetas gráficas a la vez, con mejoras en la seguridad de los tokenizadores, soporte para Gemma 4, cierre más seguro de servidores de inferencia y cuantización MXFP8.

UTILIDAD: baja

## Qué es
Hechos:
- Megatron-LM es un programa de NVIDIA para pre-entrenamiento distribuido y post-entrenamiento de modelos de IA generativa.
- El repositorio tiene 18,802 estrellas.
- Incluye código para modelos Gemma 4, tokenizadores, servidores de inferencia, cambio de pesos y pruebas.

Suposiciones (sin confirmar):
- Las estrellas son de GitHub.
- El programa está pensado para grupos de muchas tarjetas gráficas NVIDIA.

## Qué cambió
Hechos:
- Seguridad de tokenizadores: se agregó la opción `trust_remote_class`. Solo dos clases de tokenizador son seguras por defecto; cualquier otra requiere confianza explícita porque ejecuta código.
- Gemma 4: ahora permite usar más de un grupo de contexto en modelos densos si se usa atención de Transformer Engine.
- Servidores de inferencia: se agregó `exit_distributed_server` para cerrar grupos de procesos solo si todo sale bien; si hay un error, imprime el fallo y cierra el programa de inmediato.
- Motor Dynamo: ahora reporta la razón real por la que terminó la generación ("stop" o "length").
- MXFP8 refit: la cuantización de pesos ahora parte desde la raíz del modelo y no solo del decodificador.
- Se corrigió el programador de pruebas de integración continua (CI).
- Se aísla el caché de `torch._dynamo` en pruebas de GDN.

Suposiciones (sin confirmar):
- Que todos estos cambios pertenecen a la misma versión del repositorio.

## Cosas útiles
Hechos:
- Código de ejemplo de servidor de inferencia en `examples/inference/launch_inference_server.py`.
- Función `exit_distributed_server` en `megatron/inference/utils.py` para cerrar servidores distribuidos de forma segura.
- Función `check_if_safe_class` en `megatron/core/tokenizers/utils/utils.py` para validar clases de tokenizador.
- Ejemplos de uso de `trust_remote_class=True` en `megatron/core/tokenizers/megatron_tokenizer.py`.
- Pruebas unitarias que sirven de referencia, como `tests/unit_tests/inference/test_exit_distributed_server.py`.

Suposiciones (sin confirmar):
- Que este código se puede usar gratis (el material no muestra la licencia).

## Avisos
Hechos:
- Activar `trust_remote_class=True` permite ejecutar código arbitrario; solo debe usarse con archivos de confianza.
- Algunas funciones requieren Transformer Engine y CUDA (por ejemplo, la atención TE para Gemma 4 con más de un grupo de contexto).
- `exit_distributed_server` termina el programa de inmediato si hay un error, sin hacer limpieza normal.
- El material no muestra la licencia, los costos ni los requisitos mínimos de hardware.

Suposiciones (sin confirmar):
- Que se necesita una tarjeta gráfica NVIDIA para usar este programa.
- Que el uso es gratuito.

## ¿Sirve para sus proyectos?
No. Megatron-LM es un programa para entrenar modelos grandes de IA en muchas tarjetas gráficas a la vez. No es adecuado para proyectos personales ligeros, conectores a APIs, apps web o automatizaciones simples. Solo sería útil si se quiere entrenar o ajustar modelos propios grandes con un grupo de tarjetas gráficas, lo cual no parece ser el caso de proyectos personales con IA gratis.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
