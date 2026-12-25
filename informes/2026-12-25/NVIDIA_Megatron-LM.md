# NVIDIA/Megatron-LM

_Se revisaron los cambios: 2 commits, 6 archivos._

EN UNA LÍNEA: Corrección en la lectura de archivos de configuración YAML y limpieza de código en el manejo experimental de memoria para múltiples tarjetas gráficas.

UTILIDAD: Baja

## Qué es
Megatron-LM es una herramienta de código abierto desarrollada por NVIDIA para entrenar modelos muy grandes de inteligencia artificial repartiendo el trabajo entre muchas tarjetas gráficas de alta potencia (entrenamiento distribuido).

## Qué cambió
- **Carga de archivos de configuración:** Se corrigió la forma en que el sistema reemplaza variables de entorno dentro de archivos de configuración (`.yaml`). Ahora usa un cargador seguro propio para evitar conflictos con otras herramientas y se agregaron pruebas automáticas para verificar que funcione bien.
- **Limpieza interna en memoria distribuida:** Se reorganizó el código de funciones experimentales (`allgather`, `reduce_scatter`) y se creó una función compartida (`window_offset`) para no repetir cálculos matemáticos sobre la memoria compartida entre tarjetas gráficas.

## Cosas útiles
- **Ejemplo de código reutilizable:** Una técnica en Python para permitir que archivos de configuración `.yaml` lean variables del sistema (como `${NOMBRE_VARIABLE}`) de forma segura usando la librería `PyYAML`.
- No incluye modelos listos para descargar ni servicios de API gratis.

## Avisos
- **Requisitos extremos:** Requiere servidores con múltiples tarjetas gráficas NVIDIA profesionales; no está pensado para computadoras domésticas ni servidores básicos.
- **Software experimental:** Los cambios de memoria modificados están en una carpeta marcada como experimental, por lo que su funcionamiento puede ser inestable o cambiar pronto.
- **Librerías:** Requiere tener instalados PyTorch y PyYAML.
- **Costos:** Aunque el código se puede descargar libremente, el hardware necesario para usar Megatron-LM tiene costos muy elevados (servidores en la nube o clusters de GPU). Su tipo de licencia exacta no aparece detallada en este texto (sin confirmar).

## ¿Sirve para sus proyectos?
**No.** 
Megatron-LM está pensado únicamente para empresas o investigadores que entrenan modelos gigantescos desde cero usando grandes centros de datos. Para proyectos personales con herramientas gratuitas, conectores a APIs existentes, páginas web o automatizaciones, esta herramienta es innecesariamente compleja y no aporta nada práctico.
