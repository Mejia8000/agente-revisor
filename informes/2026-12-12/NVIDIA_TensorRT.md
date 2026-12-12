# NVIDIA/TensorRT

_Se revisaron los cambios: 4 commits, 5 archivos._

EN UNA LÍNEA: Pequeñas correcciones técnicas en Polygraphy (herramienta de TensorRT) para interpretar mejor números de NumPy y mejorar mensajes de aviso.

UTILIDAD: Baja

## Qué es
TensorRT es un conjunto de herramientas de NVIDIA diseñado para acelerar al máximo la ejecución de modelos de inteligencia artificial en tarjetas gráficas (GPU) de la marca NVIDIA. Este repositorio contiene las partes de código abierto del proyecto, incluyendo utilidades como Polygraphy, que sirve para probar, comparar y depurar modelos.

## Qué cambió
En esta actualización solo hubo ajustes menores dentro de la herramienta Polygraphy:
- **Corrección con dimensiones de NumPy:** Se corrigió una función (`DataLoader`) que cambiaba por error el tamaño fijo de los datos cuando se usaban números enteros de la librería NumPy, confundiéndolos con tamaños dinámicos.
- **Mensaje de aviso más claro:** Al comparar dos ejecuciones de prueba con diferente cantidad de repeticiones (iteraciones), el mensaje en pantalla ahora explica claramente cuántas iteraciones se llegaron a comparar y cuáles se ignoraron.
- **Pruebas automáticas:** Se añadieron pruebas para asegurar que las dimensiones con enteros de NumPy no vuelvan a fallar.
- **Documentación:** Según el registro de cambios, se añadió documentación sobre verificación de archivos de Polygraphy.

## Cosas útiles
- **Código de ejemplo para pruebas:** El archivo `tests/comparator/test_data_loader_shapes.py` muestra cómo definir tamaños de entrada (`TensorMetadata`) y usar el cargador de datos (`DataLoader`) con distintos tipos de datos numéricos.
- **Herramienta gratuita:** Todo el código mostrado es de libre acceso bajo licencia Apache-2.0.

## Avisos
- **Requisitos de hardware:** TensorRT en general necesita una tarjeta gráfica NVIDIA compatible (*sin confirmar* si partes de Polygraphy pueden correr sólo en procesador/CPU sin GPU).
- **Licencia:** Apache-2.0 (permite uso comercial y modificaciones).
- **Costos:** El software es gratuito, pero ejecutar modelos pesados con TensorRT suele requerir comprar hardware NVIDIA o pagar servidores en la nube con GPU.
- **Límites:** Estos cambios son de mantenimiento interno y no ofrecen nuevas funciones para el usuario general.

## ¿Sirve para sus proyectos?
**No.**
Tus proyectos se enfocan en aplicaciones web, automatizaciones y conectores a APIs de IA gratuitas. TensorRT está pensado para optimizar modelos que se ejecutan directamente en servidores o computadoras con tarjetas gráficas NVIDIA de alto rendimiento. Para consumir APIs externas o hacer páginas web y automatizaciones, no necesitas TensorRT ni estas herramientas de bajo nivel.
