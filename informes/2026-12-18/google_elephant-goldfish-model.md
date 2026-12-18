# google/elephant-goldfish-model

_Se revisaron los cambios: 1 commits, 2 archivos._

EN UNA LÍNEA: Se añadió un script de pruebas para evaluar y calificar automáticamente (y sin conexión a internet) las decisiones que toman los agentes de software.

UTILIDAD: Baja

## Qué es
Es un proyecto de código abierto de Google (según la descripción, un complemento para diseñar y revisar software mediante agentes de inteligencia artificial). *(Propósito general del repositorio según la descripción; sin confirmar en este cambio específico).*

## Qué cambió
Se agregaron dos archivos en Python enfocados en la evaluación interna del sistema:
* **Script de evaluación (`scripts/score_review_evals.py`):**
  * Lee archivos de prueba en texto (Markdown) con casos que esperan una decisión: `"proceed"` (continuar) o `"hold"` (detener/esperar).
  * Califica si la respuesta fue correcta, si incluyó justificaciones válidas (evidencia), si hizo preguntas al responsable o si bloqueó el proceso sin soporte válido.
  * Calcula el porcentaje de aciertos o recuperación (*recall*) de respuestas correctas frente a casos defectuosos.
* **Pruebas automáticas (`tests/unit/test_review_eval_scorer.py`):** Pruebas unitarias para verificar que el evaluador funcione localmente y sin conexión a internet.

## Cosas útiles
* **Ejemplo de código reutilizable:** La función `score_case` y `compute_dataset_recall` en `score_review_evals.py` puede servir como plantilla en Python si necesitas medir qué tan bien clasifica un agente entre dos opciones ("avanzar" o "detener") y verificar que no genere bloqueos inventados.
* No se incluyen nuevos modelos ni conectores a APIs externas en esta actualización.

## Avisos
* **Licencia:** Apache-2.0 (permite uso comercial y modificaciones).
* **Requisitos:** Python moderno (utiliza sintaxis reciente de tipos como `list[dict]`) y `pytest` si se quieren ejecutar las pruebas.
* **Costos:** No tiene costo; el script corre en local de forma desconectada (*offline*).
* **Límites:** El código está diseñado de forma muy rígida para las etiquetas y casos específicos de este repositorio (`proceed`, `hold`).

## ¿Sirve para sus proyectos?
**No.** Este cambio contiene únicamente herramientas internas de evaluación y pruebas (*benchmarks/evals*) para el propio proyecto de Google. No ofrece conectores listos para APIs gratis, no incluye modelos de IA para descargar, ni añade funciones prácticas para montar aplicaciones web o flujos de automatización cotidianos.
