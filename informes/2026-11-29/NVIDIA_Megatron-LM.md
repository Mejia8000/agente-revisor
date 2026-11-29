# NVIDIA/Megatron-LM

_Se revisaron los cambios: 2 commits, 37 archivos._

EN UNA LÍNEA: Actualización en Megatron-LM que añade reducciones ordenadas y soporte de memoria simétrica para lograr resultados numéricos idénticos (bit a bit) entre entrenamiento e inferencia en paralelismo tensorial.

UTILIDAD: Baja

## Qué es
Es un conjunto de herramientas y código base desarrollado por NVIDIA para entrenar y ejecutar modelos de lenguaje masivos (tipo GPT o MoE) distribuidos a lo largo de múltiples tarjetas gráficas (GPUs).

## Qué cambió
- **Reducciones invariantes por lotes ("Batch-invariant TP reductions"):** Se añadieron operaciones (`ordered_reduce.py`, `ordered.py`, `vocab_sum.py`) para que las sumas en operaciones distribuidas (Tensor Parallelism con 3 o más GPUs) se realicen en un orden fijo. Esto garantiza que el cálculo matemático dé exactamente los mismos bits independientemente del tamaño de lote o si se ejecuta en entrenamiento o inferencia.
- **Entrenamiento con búfer directo / memoria simétrica:** Soporte para escribir salidas de multiplicación de matrices directamente en búferes compartidos (`SymmetricMemoryManager`), reduciendo copias en memoria y mejorando compatibilidad con Triton NVLS.
- **Liberación de memoria en MoE:** Se limpian referencias a metadatos de enrutamiento (`routing_map`, `token_probs`, etc.) en `HybridEP` tras combinar tokens, liberando memoria.

## Cosas útiles
- Para usuarios de computación de alto rendimiento: kernels en Triton para operaciones de reducción ordenada (`_ordered_fold_kernel`, `_ordered_pull_kernel`). No incluye modelos preentrenados nuevos, APIs gratuitas ni funciones reutilizables fuera de entornos con clústeres de GPUs NVIDIA.

## Avisos
- **Requisitos de hardware extremos:** Requiere múltiples GPUs NVIDIA conectadas en paralelo (muchas de las pruebas exigen 4 o más GPUs, y las funciones de memoria simétrica requieren arquitecturas Hopper SM90+ o Blackwell [sin confirmar]).
- **Dependencias:** Requiere bibliotecas avanzadas como PyTorch con soporte distribuido (`torch.distributed`), Triton, y Transformer Engine (`transformer_engine`).
- **Licencia:** Código distribuido bajo la licencia corporativa de Megatron-LM (habitualmente Apache 2.0 / Copyright NVIDIA [sin confirmar]).

## ¿Sirve para sus proyectos?
No. Sus proyectos están orientados a conectores de APIs, desarrollo de aplicaciones web y automatizaciones personales. Megatron-LM es un framework especializado en entrenar modelos gigantes en grandes centros de datos con múltiples GPUs de nivel corporativo, por lo que no es aplicable a desarrollos web, automatizaciones o consumo de APIs gratuitas.
