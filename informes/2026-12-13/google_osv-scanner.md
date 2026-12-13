# google/osv-scanner

_Se revisaron los cambios: 6 commits, 24 archivos._

EN UNA LÍNEA: Escáner de seguridad para dependencias que mejora el recorte de texto en pantalla, endurece la validación de licencias y actualiza librerías internas por seguridad.

UTILIDAD: Media

## Qué es
Es una herramienta desarrollada en el lenguaje Go que revisa las librerías y componentes de tus proyectos de software para detectar fallos de seguridad conocidos (vulnerabilidades) y revisar el tipo de licencias que usan. Para encontrar estos fallos, consulta la base de datos pública y gratuita de https://osv.dev.

## Qué cambió
* **Corrección en el recorte de texto:** Se arregló la función que acorta las descripciones largas en la vista vertical de la terminal para que nunca supere el límite exacto fijado, calculando adecuadamente el espacio de los puntos suspensivos (`...`).
* **Mejoras en el lector de licencias (SPDX):** Ahora rechaza expresiones de licencia mal estructuradas o con texto sobrante (por ejemplo, paréntesis de cierre huérfanos como `MIT)` o frases que inicien de forma inválida con conectores como `AND`, `OR` o `WITH`).
* **Actualización de dependencias internas:** Se actualizó la librería interna `golang.org/x/net` a la versión `v0.64.0` (marcada como corrección de seguridad) y `golang.org/x/crypto`.
* **Mantenimiento de pruebas:** Se actualizaron datos y capturas de prueba (*snapshots*) para paquetes de Rust.

## Cosas útiles
* **Herramienta gratuita de auditoría:** Permite analizar listas de paquetes (archivos tipo *lockfile* de varios lenguajes) contra vulnerabilidades reportadas públicamente.
* **Integración con API pública:** Hace consultas por lotes a la API abierta y gratuita de `api.osv.dev`.
* **Lógica de recorte de cadenas:** La función `truncate` en el archivo `internal/output/vertical.go` sirve como ejemplo para cortar texto respetando palabras completas y caracteres especiales en Go.

## Avisos
* **Licencia:** El repositorio utiliza la licencia Apache 2.0 (permite uso libre y comercial).
* **Costos:** La herramienta y las consultas estándar a la base de datos OSV son gratuitas.
* **Comportamiento más estricto:** Si antes tenías dependencias con descripciones de licencia mal formateadas, el nuevo analizador ahora marcará error explícito en vez de ignorar los caracteres sobrantes.
* **Requisitos:** Requiere el entorno de Go si se compila desde el código fuente; se asume que también distribuyen binarios ejecutables (*sin confirmar*).

## ¿Sirve para sus proyectos?
Sí. Aunque no genera contenido con IA ni es un modelo en sí, es muy útil para revisar y proteger el código de tus apps web, conectores a APIs y automatizaciones. Te permite comprobar de forma automática y gratuita que las librerías de terceros que descargas para tus proyectos no tengan huecos de seguridad reportados.
