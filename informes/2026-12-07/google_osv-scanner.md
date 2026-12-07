# google/osv-scanner

_Se revisaron los cambios: 5 commits, 186 archivos._

EN UNA LÍNEA: osv-scanner es un escáner de vulnerabilidades escrito en Go que consulta la base de datos pública de osv.dev.
UTILIDAD: media

## Qué es
- Herramienta de seguridad escrita en Go que busca vulnerabilidades conocidas en dependencias de software.
- Usa la API pública de https://osv.dev.
- El repositorio tiene 11.720 estrellas.
- La versión mostrada en el material es 2.7.1.
- Incluye una herramienta relacionada llamada osv-scalibr (versión 0.5.4 en el material).
- Soporta muchos ecosistemas: npm, Maven, Go, Alpine, Ubuntu, Rocky Linux, crates.io y otros.

## Qué cambió
- Se actualizó osv-scalibr de la versión 0.5.3 a la 0.5.4.
- Se actualizó la librería tidwall/pretty (da formato al JSON).
- Se actualizaron archivos de prueba (snapshots y cassettes) para coincidir con el nuevo formato.
- Los paquetes en las consultas a la API ahora se envían en una sola línea en lugar de varias.
- Se agregaron nuevas identificaciones de vulnerabilidad (por ejemplo, RLSA-2026:...) a los datos de prueba.
- En pruebas de imágenes de contenedores, la cantidad de vulneridades corregibles cambió (por ejemplo, de 69 a 73 en una imagen de Ubuntu).

## Cosas útiles
- Consulta la API pública de api.osv.dev (sin confirmar si el acceso es siempre gratuito).
- Comando "fix" que sugiere cómo corregir vulnerabilidades.
- Escanea imágenes de contenedores (Docker).
- Lee archivos de dependencias como package-lock.json y pom.xml.
- Código abierto en Go, puede reutilizarse en proyectos propios.

## Avisos
- El comando "fix" puede ser riesgoso en proyectos no confiables (señalado en el material).
- Requiere conexión a internet para consultar api.osv.dev.
- Está escrito en Go; se necesita instalar Go o compilar el binario.
- No se muestra la licencia ni los costos en el material (sin confirmar si es libre para uso comercial).
- Los cambios revisados son principalmente de pruebas y formato, no nuevas funciones principales.

## ¿Sirve para sus proyectos?
Sí. Es útil para apps web y automatizaciones porque escanea dependencias en busca de vulnerabilidades usando una API pública. También sirve para conectores a APIs, ya que consulta api.osv.dev. No es una herramienta de IA, por lo que su utilidad directa en proyectos de IA gratis es limitada.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
