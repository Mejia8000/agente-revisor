# NVIDIA/Megatron-LM

_Se revisaron los cambios: 11 commits, 128 archivos._

EN UNA LÍNEA: Actualización del entorno de supercomputación de NVIDIA con mejoras en inferencia distribuida por NVLink, optimizaciones MoE con Triton y estandarización interna de capas.

UTILIDAD: Baja

## Qué es
Megatron-LM es una biblioteca técnica avanzada desarrollada por NVIDIA para entrenar y ejecutar modelos de lenguaje gigantescos repartidos entre múltiples tarjetas gráficas (GPU) y servidores en clúster.

## Qué cambió
* **Lectura de memoria por NVLink multinodo:** Se añade soporte para transferir caché de claves/valores (KV) y estados de modelos híbridos (como Mamba) entre distintos servidores usando conexiones NVLink directas en lugar de pasar por la red tradicional.
* **Inferencia MoE con decodificación especulativa:** Se permite solapar el cálculo de expertos MoE con la predicción de múltiples tokens futuros.
* **Conteo rápido de tokens en MoE:** Se introduce un nuevo núcleo de código en Triton (`fused_tokens_per_expert`) que cuenta cuántos tokens van a cada experto en una sola pasada usando operaciones atómicas.
* **Control del generador aleatorio:** Se añade la función `preserve_rng_state()`, que permite ejecutar tareas temporales (como calentamiento del modelo) sin desincronizar los números aleatorios del entrenamiento.
* **Estandarización de capas en modelos híbridos:** Se unifica la forma en que las capas reciben parámetros mediante un paquete de datos llamado `AuxInputs` e implementan la interfaz `LayerInterface`.
* **Carga de modelos sin cálculo de derivadas:** En modo inferencia se desactivan los gradientes desde la creación del modelo para evitar que *Transformer Engine* reserve copias duplicadas de memoria de pesos.
* **Gestión unificada de puntos de control (checkpoints):** Se centraliza la lectura y resolución de carpetas de guardado paso a paso (`iter_*`) y de lanzamiento final (`release`).
* **Correcciones varias:** Ajustes en compilación dinámica con PyTorch Dynamo, corrección en el solapamiento de comunicaciones TP en capas lineales y liberación de memoria antes de duplicar procesos de lectura de datos Parquet.

## Cosas útiles
* **Gestor de estado aleatorio (`preserve_rng_state`):** El archivo `megatron/training/utils/rng.py` contiene una función de contexto en Python que guarda y restaura el estado aleatorio de Python (`random`), NumPy y PyTorch (CPU y CUDA), útil para pruebas aisladas o precalentamientos.
* **Kernel Triton para sumar columnas (`fused_tokens_per_expert`):** En `megatron/core/fusions/fused_tokens_per_expert.py` hay un ejemplo funcional y conciso en Triton para contar marcas booleanas en GPU con adiciones atómicas.
* **Ejemplo de capa personalizada:** El archivo `examples/custom_layer/example.py` muestra cómo estructurar una capa matemática personalizada en PyTorch respetando interfaces desacopladas.

## Avisos
* **Hardware restrictivo y muy costoso:** Casi todas las funciones nuevas requieren clústeres de servidores con tarjetas gráficas profesionales NVIDIA (H100, Blackwell GB200), puertos NVLink interconectados y entornos Linux de alto rendimiento.
* **Dependencias complejas:** Requiere paquetes especializados como `transformer_engine`, `triton`, `nixl` y `openucx`.
* **Riesgo de rotura en código personalizado:** Si se usaban capas personalizadas en modelos híbridos anteriores, el método `forward` ahora debe adaptarse para recibir `AuxInputs` o implementar `forward_interface`.
* **Licencia y costes:** El código es de código abierto (licencias BSD/Apache según el componente), pero operar esta infraestructura en la nube cuesta miles de dólares.

## ¿Sirve para sus proyectos?
**No.** 
Megatron-LM está enfocado en laboratorios de investigación y empresas con infraestructuras de supercomputación masiva. Para proyectos personales con APIs gratuitas, desarrollo de aplicaciones web o automatizaciones ligeras, este repositorio añade una complejidad innecesaria y no se puede ejecutar en servidores gratuitos ni en ordenadores convencionales. La única parte aprovechable sería copiar fragmentos aislados en Python, como el gestor de números aleatorios (`preserve_rng_state`).
