# google-deepmind/alphafold3

_Se leyeron 15,000 de 65,675 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: AlphaFold 3 es un programa gratuito de código abierto que predice la forma tridimensional de proteínas, ADN, ARN y moléculas pequeñas.

UTILIDAD: media

## Qué es
- Es el código de inferencia de AlphaFold 3, versión 3.0.5, publicado por Google DeepMind en GitHub.
- Predice estructuras tridimensionales de biomoléculas: proteínas, ARN, ADN, ligandos e iones.
- El código fuente está bajo licencia Apache 2.0.
- Los parámetros del modelo (pesos) se descargan por separado de Google y tienen sus propios términos de uso.
- Hay una versión web gratuita en alphafoldserver.com para uso no comercial, con menos ligandos y modificaciones covalentes.
- No es un producto oficialmente soportado por Google.

## Qué hay nuevo
- Repositorio con 8817 estrellas en GitHub.
- Incluye código listo para ejecutar con Docker.
- Soporta variantes del modelo: estándar, SynthID Bio-structure (predice estructuras con marca de agua) y AF3-LA (ajustado para manejo de átomos de salida).
- Entrada mediante archivo JSON con secuencias y semillas aleatorias.
- Salida en formato mmCIF, JSON de confianza, y opcionalmente embeddings y distogramas.
- Que represente una mejora importante frente a versiones anteriores: sin confirmar.

## Cosas útiles
- Ejemplo de archivo JSON de entrada (`fold_input.json`).
- Comando Docker listo para copiar y ejecutar.
- Script para descargar bases de datos (`fetch_databases.sh`).
- Scripts para montar discos SSD en Google Cloud y copiar bases de datos.
- Código de Python reutilizable para leer entradas, ejecutar predicción y escribir salidas.
- Usa bibliotecas abiertas como JAX, Haiku, RDKit, NumPy, DSSP y HMMER.
- Que el código sea fácil de reutilizar en otros proyectos sin cambios: sin confirmar.

## Avisos
- Requiere GPU con capacidad de cómputo 6.0 o superior para inferencia razonable; en CPU es posible pero mucho más lento.
- Requiere Python 3.12 o superior.
- Requiere instalar Docker y herramientas externas: jackhmmer, nhmmer, hmmalign, hmmsearch, hmmbuild y DSSP.
- Requiere descargar bases de datos grandes (PDB, UniRef90 y otras) por separado.
- Los parámetros del modelo solo se pueden obtener directamente de Google y están sujetos a términos de uso.
- El uso comercial puede requerir Google Cloud (Gemini Enterprise Agent Platform).
- No está validado ni aprobado para uso clínico; no debe usarse para consejos médicos.
- Las salidas son predicciones con distintos niveles de confianza y deben interpretarse con cuidado.
- Se distribuye "tal cual", sin garantía; el usuario asume los riesgos.
- Licencia del código: Apache 2.0. Licencia de los parámetros del modelo: términos separados de Google.
- Que haya costos ocultos de hardware o nube: sin confirmar.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. AlphaFold 3 no es una API lista para conectar; es un programa local pesado que necesita GPU potente, mucho espacio en disco para bases de datos y configuración compleja. Los parámetros del modelo tienen restricciones de uso y no están claros como acceso gratuito ilimitado. Además, el repositorio solo ejecuta el modelo de Google; no sirve para entrenar modelos propios desde cero ni para apps web ligeras. Que se pueda usar como conector a API sin infraestructura propia: sin confirmar.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
