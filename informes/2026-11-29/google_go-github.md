# google/go-github

_Se revisaron los cambios: 1 commits, 5 archivos._

EN UNA LÍNEA: Esta librería de Go permite usar la API de GitHub y se corrigió el nombre de un campo en las invitaciones de equipos.
UTILIDAD: media

## Qué es
Es una librería escrita en el lenguaje de programación Go. Sirve para conectarse a la API versión 3 de GitHub. El repositorio tiene 11 351 estrellas.

## Qué cambió
Hechos: Se cambió el nombre de un campo en la estructura de datos de invitaciones. Antes se llamaba `InvitationTeamURL` y ahora se llama `InvitationTeamsURL`. También se cambió su etiqueta JSON de `invitation_team_url` a `invitation_teams_url`. Se actualizaron las funciones que obtienen ese valor y varias pruebas automáticas del código.
Suposición sin confirmar: Que este cambio hace que la librería coincida con el nombre real que usa la API de GitHub.

## Cosas útiles
Es una herramienta gratuita y de código abierto. Incluye ejemplos de código y pruebas que se pueden reutilizar para conectar con la API de GitHub desde programas en Go.

## Avisos
Requisito: se necesita saber programar en Go.
El material no muestra el costo, la licencia ni los límites de uso.
Riesgo sin confirmar: Que cambiar el nombre del campo rompa programas que ya usen la versión anterior de esta librería.

## ¿Sirve para sus proyectos?
No, a menos que usen el lenguaje Go. Sus proyectos incluyen conectores a APIs y automatizaciones, pero esta librería es solo para Go. Si no programan en Go, no les sirve directamente.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
