# NVIDIA/nccl

_Se leyeron 15,000 de 321,956 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: NCCL es una biblioteca de NVIDIA para hacer que varias GPUs se comuniquen rápido entre sí.
UTILIDAD: baja

## Qué es
NCCL es una biblioteca independiente de rutinas de comunicación para GPUs. Implementa operaciones como all-reduce, all-gather, reduce, broadcast, reduce-scatter y envío/recepción de mensajes. Está optimizada para alto ancho de banda en PCIe, NVLink, NVswitch, InfiniBand y TCP/IP. Soporta muchas GPUs en un solo servidor o en varios servidores, y se puede usar en programas de un proceso o varios procesos, por ejemplo con MPI.

## Qué hay nuevo
El material no incluye notas de versión ni lista de cambios recientes, por lo que no se pueden confirmar novedades específicas.

## Cosas útiles
- Funciones de API listas para usar: ncclAllGather, ncclAllReduce, ncclBroadcast, ncclReduce, ncclGather, ncclScatter, ncclAlltoAll, ncclSend, ncclRecv y otras.
- Código fuente en C++ y CUDA que se puede revisar y reutilizar.
- Builds oficiales probados para descargar desde el sitio de desarrolladores de NVIDIA, sin necesidad de compilar.
- Pruebas de rendimiento en un repositorio separado (nccl-tests).
- Variables de entorno para configurar depuración, redes y otros parámetros.

## Avisos
- Requiere CUDA instalado para compilar y usar la biblioteca.
- El código usa funciones de CUDA, por lo que se asume que se necesita hardware compatible con NVIDIA, pero el material no indica precios ni modelos exactos de GPU (sin confirmar).
- Licencia: Apache-2.0 (se lee en los encabezados de los archivos).
- Si se compila desde el código fuente, se necesitan herramientas como make y, en algunos sistemas, paquetes de Debian o RedHat.
- Las pruebas no vienen incluidas en este repositorio; están en otro proyecto aparte.
- No es una herramienta para páginas web ni para conectar a APIs externas; su propósito es comunicación de bajo nivel entre GPUs (sin confirmar si podría adaptarse para otros usos).

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, aplicaciones web y automatizaciones. NCCL está diseñado para comunicación rápida entre múltiples GPUs en servidores, requiere CUDA y no está enfocado en desarrollo web ni en conectores a APIs externas.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
