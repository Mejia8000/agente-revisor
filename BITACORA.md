# BITÁCORA — Agente revisor

## Estado actual
Código listo (23 nov. 2026). En marcha desde el 25 nov. 2026, con dos corridas al día. Corre gratis en GitHub Actions; Gemini lee y escribe los informes, Nemotron (OpenRouter) es el respaldo. No usa tokens de Claude.

## Cómo funciona
- Todos los días a las 3:17 a. m. (Managua) busca repositorios con cambios en las organizaciones de `fuentes.json` (google, google-gemini, google-deepmind, NVIDIA).
- Repositorio nuevo: clona y le pasa a Gemini el código completo (hasta 15 000 líneas; se cambia en `fuentes.json`).
- Repositorio ya revisado: solo le pasa lo que cambió desde la vez anterior.
- Revisa primero los de más estrellas, 15 por corrida; lo que espera más de 14 días se descarta.
- Informes en `informes/AAAA-MM-DD/`; `RESUMEN.md` tiene una línea por repositorio.

## Agregar más
Editar `fuentes.json`: `organizaciones`, `repositorios` (dueño/nombre) o `webs` (direcciones). Para revisar algo ya: Actions → Agente revisor → Run workflow → escribir el repositorio o la web.

## Dónde quedó y qué sigue
- 21 dic. 2026, 8:12 p. m.: Mejía pidió que la línea de derechos diga «Mejía» como en sus apps («Sí, cámbiala»). LICENSE ahora dice «Copyright (c) 2026 Mejía» y el README «Creado por **Mejía**». Nada más cambió.
- 15 dic. 2026, 4:56 p. m. (revisión de bitácoras): las últimas 8 corridas salieron bien (la más reciente, 15 dic. 9:25 a. m.). Hay informes del 25 nov. al 15 dic. (21 carpetas en `informes/`). Los 21 issues «Hallazgos útiles» siguen abiertos (#1 al #21; el #21 es del 15 dic.). Sigue pendiente ajustar `repos_por_corrida` (sigue en 15).
- 13 dic. 2026, 7:30 p. m.: GitHub mostraba a la cuenta «x» (de otra persona) como colaborador porque 8 cambios del 23 al 26 nov. se guardaron con el correo x@users.noreply.github.com. Se reescribieron solo el autor y el correo de esos 8 cambios con el correo noreply de Mejia8000 (sin tocar archivos) y se subió el historial de nuevo; todos los códigos de cambio desde el 23 nov. son nuevos. El flujo de Actions ya usaba su propio correo; ningún archivo del repo tenía el correo «x».
- 12 dic. 2026, 7:55 a. m. (revisión de bitácoras): corre dos veces al día y las últimas 6 corridas salieron bien. Hay informes del 25 nov. al 12 dic. (18 carpetas en `informes/`). Casi cada día abre un issue «Hallazgos útiles»; están abiertos del #9 al #18 (el #18 es del 12 dic.). Sigue pendiente ajustar `repos_por_corrida` (sigue en 15).
- 25 nov. 2026, 3.ª corrida: hizo 15 informes pero no los pudo subir porque se subieron cambios al repo mientras corría. Arreglado: ahora actualiza antes de subir y reintenta.
- 25 nov. 2026: cada informe trae UTILIDAD (alta/media/baja); `informes/INDICE.md` ordena los últimos 14 días; si hay utilidad alta se abre un issue «Hallazgos útiles» (notifica en la app de GitHub). Se quitaron del código los nombres de sus proyectos; opcional: secreto `MIS_PROYECTOS` con la descripción. Licencia MIT y README con su nombre.
- 25 nov. 2026, 2.ª corrida: 15 informes buenos. Gemini dio 429 (límite por minuto) en 12 de 15 por el tamaño del código; los hizo Nemotron. Había 555 repos en cola. Cambios: solo repos con 100+ estrellas (`min_estrellas`), 60 s entre repos, 2 corridas al día (3:17 a. m. y p. m.).
- 25 nov. 2026: repo y secretos listos. La 1.ª corrida trabajó 69 min pero no guardó nada: `git add` fallaba porque la carpeta `.webs` no existía. Corregido (`git add -A`) y ahora se guarda `ultima-corrida.log` para diagnosticar.
- Después de la primera semana: ajustar `repos_por_corrida` según el límite diario gratis de Gemini (sin confirmar cuántas solicitudes da hoy).
