# google/skills

_Se revisaron los cambios: 12 commits, 292 archivos._

EN UNA LÍNEA: El repositorio google/skills agregó nuevas habilidades para Earth Engine y ML Diagnostics, y cambió muchos enlaces de documentación de .md.txt a .md.

UTILIDAD: media

## Qué es
Hechos:
- Es un repositorio público de Google llamado google/skills con 25 922 estrellas.
- Contiene "Agent Skills": guías e instrucciones para que agentes de IA usen productos y tecnologías de Google.
- Incluye archivos SKILL.md, referencias, scripts y ejemplos de código para servicios como Google Ads, BigQuery, Cloud Run, API Gateway, Earth Engine y ML Diagnostics.
Suposiciones:
- sin confirmar: que todas las skills están listas para usar sin errores.

## Qué cambió
Hechos:
- Se agregó la skill earth-engine-basics para instalar, autenticar y registrar el cliente de Python de Google Earth Engine.
- Se agregó la skill mldiagnostics-byo-profile (versión 0.1.0) para importar trazas .xplane.pb de XProf desde Cloud Storage o disco local a Cloud XProf gestionado.
- Se agregó la skill mldiagnostics-profile-capture (versión 0.1.0) para capturar perfiles XProf en vivo en ML Diagnostics.
- Se agregó la referencia binary_authorization_prod_policy para google-cicd-pipeline-design.
- Se actualizó el workflow link-checker.yml para usar enlaces .md en lugar de los obsoletos .md.txt.
- Se actualizaron muchos enlaces en skills de Google Ads, Analytics, API Gateway, BigQuery, Cloud Run y otros de .md.txt a .md.
- Se documentó que google-cicd-pipeline-design habilitó SLSA provenance en Cloud Build pero no recomendó Binary Authorization al desplegar, dejando servicios Cloud Run y GKE abiertos a imágenes de contenedor no verificadas.
- Se agregaron entradas nuevas al README para mldiagnostics-profile-capture, mldiagnostics-byo-profile y earth-engine-basics.
Suposiciones:
- sin confirmar: que los cambios de .md.txt a .md se deben a que Google dejó de usar la extensión .md.txt.
- sin confirmar: que las nuevas skills funcionan sin modificaciones en cualquier entorno.

## Cosas útiles
Hechos:
- Script scripts/initialize_ee.py para verificar la inicialización de Earth Engine.
- Script scripts/stage_byo_profile.sh para preparar trazas .xplane.pb antes de importarlas.
- Comandos gcloud alpha mldiagnostics para capturar perfiles en vivo.
- Ejemplo de YAML de política para Binary Authorization en producción.
- Documentación de Google en formato .md, más sencilla de leer que .md.txt.
- Ejemplos de código en Python, Bash, YAML y Terraform dentro de las skills.
Suposiciones:
- sin confirmar: que estos ejemplos se pueden copiar y usar directamente sin cambios.

## Avisos
Hechos:
- Muchas skills requieren Google Cloud CLI (gcloud), autenticación y un proyecto de Google Cloud.
- Algunas skills requieren una cuenta de facturación activa (por ejemplo, Earth Engine uso comercial, API Gateway).
- ML Diagnostics necesita gcloud versión 594.0.0 o superior con el componente alpha.
- API Gateway Remote MCP Server está en versión pública preliminar (Public Preview).
- google-cicd-pipeline-design no recomendaba Binary Authorization antes, lo cual es un riesgo de seguridad para imágenes no verificadas en producción.
- No todo es gratis: varios servicios de Google Cloud tienen costos.
Suposiciones:
- sin confirmar: que todas las skills son gratuitas para proyectos personales.

## ¿Sirve para sus proyectos?
Sí, pero con condiciones. Sirve para apps web y automatizaciones que usen APIs de Google, como BigQuery, Cloud Run, API Gateway o Earth Engine, y hay ejemplos de código reutilizables. Sin embargo, no todo es gratis: muchos servicios de Google Cloud cobran, se necesita una cuenta de Google Cloud y saber usar gcloud. Algunas skills son de Google Ads o seguridad, menos útiles para proyectos personales de IA gratis.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
