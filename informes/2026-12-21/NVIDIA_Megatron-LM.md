# NVIDIA/Megatron-LM

_Se revisaron los cambios: 1 commits, 4 archivos._

EN UNA LÍNEA: NVIDIA modificó su framework Megatron-LM para unir datos de entrenamiento de forma más eficiente usando una copia vectorizada de gradientes.
UTILIDAD: baja

## Qué es
Megatron-LM es un framework de NVIDIA para entrenar y ajustar modelos de IA generativa en varias computadoras al mismo tiempo.

## Qué cambió
- Se agregó la función `cat_last_dim` en el archivo `fused_row_copy.py`. Esta función une dos tensores por su última dimensión, igual que `torch.cat` de PyTorch, pero al calcular el gradiente copia los resultados a memoria contigua con un kernel vectorizado.
- Se modificó la función `contiguous_rows` para que funcione con `torch.compile` y con datos complejos o vistas especiales.
- Se cambió el archivo `multi_token_prediction.py` para usar `cat_last_dim` en lugar de `torch.cat` al unir entradas y estados ocultos.
- Se agregaron pruebas automáticas que verifican que `cat_last_dim` da el mismo resultado que `torch.cat`, tanto en los valores como en los gradientes.

## Cosas útiles
- Código en Python y PyTorch para unir tensores y copiar gradientes de forma contigua, listo para reutilizar en proyectos que usen CUDA.
- Pruebas unitarias que sirven como ejemplo de cómo validar operaciones de tensores bit a bit.

## Avisos
- Requiere tarjeta de video NVIDIA con CUDA (hecho, según las pruebas que se saltan si no hay GPU).
- Requiere la librería Triton para usar la copia vectorizada (sin confirmar si es obligatoria en todos los casos, el código la usa cuando está disponible).
- No se muestra la licencia en el material (sin confirmar si permite uso gratuito en proyectos personales).
- No se mide cuánto mejora la velocidad en la práctica (sin confirmar que sea más rápido).
- Solo es relevante para quien entrene modelos grandes de IA con PyTorch; no sirve para apps web simples ni para conectar APIs sin entrenamiento propio.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Este cambio está enfocado en entrenamiento distribuido de modelos grandes, necesita GPU NVIDIA y no está diseñado para apps web ni para conectar APIs existentes.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
