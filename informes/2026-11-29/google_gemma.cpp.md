# google/gemma.cpp

_Se leyeron 15,000 de 35,249 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: gemma.cpp es un motor gratuito en C++ para ejecutar modelos Gemma de Google solo en CPU, pensado para experimentar e integrar en otros programas.
UTILIDAD: media

## Qué es
Hechos:
- Es un programa de código abierto (licencia Apache 2.0) escrito en C++.
- Sirve para hacer inferencia (generar texto) con los modelos Gemma 2, Gemma 3 y PaliGemma 2 de Google.
- Funciona solo en CPU; el material no menciona soporte para GPU.
- Es ligero y sencillo: el núcleo tiene unas 2.000 líneas de código.
- Usa la librería Google Highway para aprovechar instrucciones SIMD del procesador.
- Tiene 7091 estrellas en el repositorio.
- No es un producto oficialmente soportado por Google.

Suposiciones:
- Que sea adecuado para uso comercial o empresarial: sin confirmar.

## Qué hay nuevo
Hechos (según el README):
- Incluye soporte para Gemma-2, Gemma-3 y PaliGemma-2.
- Permite comprimir pesos en formatos como fp8, bf16, fp32 y otros para ocupar menos espacio y ser más rápido.
- Tiene un formato de archivo único que puede incluir el modelo y el tokenizer juntos.
- Incluye una versión básica de Flash Attention para hacer la atención más rápida.
- Permite investigación con retropropagación (VJP) y optimizador Adam.
- El desarrollo activo está en la rama `dev`; la rama `main` es más estable.

Suposiciones:
- Que las nuevas versiones mejoren mucho la velocidad sin perder calidad: sin confirmar.

## Cosas útiles
Hechos:
- Modelos soportados: Gemma 2 (2B, 9B, 27B), Gemma 3 (1B, 4B, 12B, 27B, 270M), PaliGemma 2 (3B y 10B en resoluciones 224 y 448).
- Los pesos se descargan desde Kaggle; el README también menciona Hugging Face Hub.
- Código gratuito y reutilizable bajo licencia Apache 2.0.
- Ejecutable de línea de comandos (`gemma`) con modo interactivo.
- API en C++ con transmisión (streaming) para consultas individuales y por lotes.
- Enlaces para Python (pybind11) y proyectos independientes para Python, Lua y Godot.
- Ejemplo de cómo incluirlo como librería en un proyecto C++ con CMake.

Suposiciones:
- Que los enlaces de Python y Lua estén bien mantenidos: sin confirmar.

## Avisos
Hechos:
- Requisitos: CMake, compilador Clang con C++17 y `tar`. En Windows se recomienda WSL o herramientas de compilación de Visual Studio con Clang.
- Solo soporta CPU; no se menciona GPU.
- Para imágenes en PaliGemma, solo lee archivos PPM binarios (P6); hay que convertir otras imágenes antes.
- Las secuencias muy largas son lentas porque la atención cuesta cuadrático.
- No está pensado para producción en dispositivos edge; para eso recomiendan Python con JAX, Keras, PyTorch o Transformers.
- La conversión desde Safetensors no está publicada como código abierto.
- La rama `main` es más estable, pero el desarrollo activo está en `dev`.

Suposiciones:
- Que sea fácil de usar en Windows sin WSL: sin confirmar.
- Que no haya costos ocultos al descargar pesos de Kaggle: sin confirmar (puede requerir un formulario de consentimiento).

## ¿Sirve para sus proyectos?
Sí, para modelos propios locales y automatizaciones por línea de comandos, porque es gratis, de código abierto y corre en CPU sin necesidad de GPU. No directamente para conectores a APIs externas ni para apps web, porque es un motor local en C++ que requiere compilar código y manejar archivos de pesos; no es un servicio web listo para integrar.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
