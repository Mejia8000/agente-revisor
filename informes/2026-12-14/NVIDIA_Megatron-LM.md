# NVIDIA/Megatron-LM

_Se revisaron los cambios: 3 commits, 11 archivos._

EN UNA LÍNEA: NVIDIA añadió configuraciones para preentrenar el modelo masivo Beam usando clústeres de 64 y 128 tarjetas gráficas de gama alta, además de ajustes internos en sus pruebas.

UTILIDAD: Baja

## Qué es
Megatron-LM es una herramienta avanzada desarrollada por NVIDIA diseñada para entrenar modelos gigantescos de inteligencia artificial repartiendo el trabajo pesado entre cientos o miles de tarjetas gráficas (GPUs) conectadas en red.

## Qué cambió
- **Nuevas recetas de entrenamiento para el modelo Beam:** Se incluyeron archivos de configuración para preentrenar el modelo `reflection/Beam-1.0-501B-A23B`. Hay dos versiones: una configurada para 64 chips NVIDIA GB200 y otra para 128 chips NVIDIA H200.
- **Mejoras en el sistema de pruebas internas:** Se corrigió la forma en que los procesos de prueba automatizados (GitHub Actions con Testmon) descargan y restauran archivos temporales para evitar errores de ejecución en los servidores.
- **Archivos ignorados en Git:** Se añadieron al archivo `.gitignore` instrucciones privadas de agentes de programación (`CLAUDE.local.md` y `AGENTS.override.md`).

## Cosas útiles
- **Referencia a modelo:** Se identifica la ruta del modelo `reflection/Beam-1.0-501B-A23B` en la plataforma Hugging Face (el código solo lee su estructura y tokenizador de forma automática).
- Fuera de eso, no se añadieron APIs gratuitas ni componentes reutilizables para entornos pequeños.

## Avisos
- **Requisitos de hardware extremos:** Estas configuraciones exigen un mínimo de 64 o 128 GPUs profesionales (GB200 / H200), imposibles de ejecutar en un ordenador personal.
- **Costos:** Alquilar semejante cantidad de hardware en la nube tiene costos de miles de dólares (precio exacto por hora sin confirmar).
- **Licencia:** El código nuevo está publicado bajo la licencia permisiva Apache-2.0.
- **Riesgos y límites técnicos:** Los propios comentarios del código advierten que la receta para H200 aún no está del todo optimizada y que tuvieron que forzar ciertos cálculos en formato FP32 para evitar un fallo interno del sistema (*Megatron Core bug*).

## ¿Sirve para sus proyectos?
No. Está diseñado para centros de datos y supercomputadoras que crean modelos desde cero con hardware empresarial multimillonario. Para proyectos personales con IA gratuita, automatizaciones, APIs externas o aplicaciones web convencionales, este código no se puede aprovechar.
