# NVIDIA/auto-ontology

_Se revisaron los cambios: 11 commits, 94 archivos._

EN UNA LÍNEA: NVIDIA Auto-Ontology eliminó su sistema previo de verificación de cobertura de entidades/preguntas y mejoró la limpieza de vectores en el historial de conversaciones.

UTILIDAD: Baja

## Qué es
Es un sistema en Python creado por NVIDIA para crear capas semánticas y grafos sobre bases de datos. Ayuda a que modelos de lenguaje (LLM) y agentes puedan consultar datos mediante SQL de forma más precisa y explicable.

## Qué cambió
* **Eliminación del sistema de cobertura y clarificación:** Se quitó por completo la canalización (*pipeline*) de `entity_coverage` y el flujo interactivo antiguo de BIRD-Interact. Esto causó la eliminación del punto de conexión de la API `/api/question-entity-coverage` y de la herramienta MCP `check_answerable`.
* **Mejora al guardar vectores de conversaciones:** Al reingresar o reiniciar un chat, ahora se conservan los vectores de turnos que el modelo rechazó o que siguen vigentes, borrando únicamente los turnos vacíos o viejos. La decisión de qué es texto en blanco ahora se toma directamente en Python.
* **Consultas solo sobre transcripciones:** Ahora se permite definir un ámbito (*target_db*) en peticiones que solo buscan memoria de conversaciones, sin obligar a tener conectado un almacén de datos SQL real.
* **Ajustes en la interfaz web:** La edición de "Prompts personalizados" ahora se realiza directamente en la línea de la página (en un área de texto integrada) y ya no en una ventana emergente (*pop-up*).
* **Entorno de pruebas hermético:** Se agregó un script (`dev_tools/run_tests.sh`) que levanta automáticamente un PostgreSQL desechable con `pgvector` en Docker (puerto 5433) para ejecutar pruebas locales sin alterar la base de datos principal.

## Cosas útiles
* **Script de pruebas desechables:** El archivo `dev_tools/run_tests.sh` sirve como ejemplo práctico para levantar y destruir contenedores temporales de PostgreSQL con Docker durante pruebas automatizadas.
* **Manejo de borrado selectivo en pgvector:** La función `delete_by_conversation` con el parámetro `keep_ids` en `auto_ontology/vdb/postgres.py` es un buen ejemplo de SQL para limpiar incrustaciones antiguas manteniendo las vigentes.

## Avisos
* **Ruptura de compatibilidad (Breaking change):** Cualquier integración que dependiera de la herramienta MCP `check_answerable` o de la ruta `/api/question-entity-coverage` fallará, ya que fueron eliminadas.
* **Requisitos:** Necesita Python (administrado con `uv`), Docker con Compose y una base de datos PostgreSQL con la extensión `pgvector`.
* **Licencia y costos:** Licencia Apache-2.0. El software depende principalmente de endpoints de NVIDIA NIM (como `nemotron`), los cuales requieren claves de API (`NVIDIA_API_KEY`) y pueden generar costos de uso (posibles capas gratuitas sujetas a los límites de build.nvidia.com, *sin confirmar*).

## ¿Sirve para sus proyectos?
No. La herramienta está pensada para entornos empresariales con esquemas relacionales complejos y requiere infraestructura pesada (PostgreSQL + pgvector + Docker + modelos de razonamiento avanzados). Para proyectos personales con IA gratuita, automatizaciones y aplicaciones web cotidianas, añade demasiada complejidad técnica y costos de llamadas a APIs, y los cambios recientes consistieron en retirar funciones y ajustar pruebas internas.
