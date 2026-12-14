# Fuente Ministerio de Relaciones Exteriores (Cancillería) — diseño

**Fecha:** 2026-12-14
**Entidad:** Ministerio de Relaciones Exteriores | Cancillería (`cancilleria`,
sigla propuesta `MRE`)
**Estado:** pendiente de aprobación del administrador. No hay código: este
documento es sólo el diseño (paso 3 de `docs/guia-integracion-fuentes.md`).

> El usuario sólo dio la portada (`www.cancilleria.gov.co`). **Ese host
> (`www.`) está detrás de un desafío administrado de Cloudflare** en todas
> las rutas (portada, `robots.txt`, páginas y PDF): `403` con
> `cf-mitigated: challenge` y la página "Just a moment…". No se intentó
> resolverlo. En cambio, **el dominio raíz `cancilleria.gov.co` (sin `www`)
> responde `200` sin desafío**, con o sin `User-Agent` de navegador, y es el
> host **canónico** del propio sitio (`<link rel="canonical"
> href="https://cancilleria.gov.co/">`). Es el mismo Drupal 11 y sirve los
> mismos archivos. Esta propuesta usa **sólo** `https://cancilleria.gov.co`
> (pregunta 1).
>
> La normatividad propia del Ministerio con archivo original está repartida
> en **una sola página editada a mano** ("Resoluciones generales expedidas",
> 2022-2026, 128 entradas) y en varias páginas de **actos de personal**
> (nombramientos, alternaciones, encargos). El "Normograma" del sitio es una
> compilación de Avance Jurídico en **HTML transcrito** (sin PDF) y no cubre
> todo; no hay sección de circulares, conceptos ni decretos propios con PDF.

## Objetivo

Familia de scraper nueva `cancilleria`, desde **2015** (fecha de
expedición). Propuesta de alcance (preguntas 2 a 4):

| Sección | URL (host `cancilleria.gov.co`) | tipo | título | Entradas desde 2015 |
|---|---|---|---|---|
| Resoluciones generales | `/el-ministerio/resoluciones-generales-expedidas` | `Resolución` | `R_MRE_{número}_{año}` | 123 (2022-2026; no hay anteriores) |
| Decretos en esa misma página | ídem | `Decreto` | `D{número:04d}{año%1000:03d}` (código común de `core/naming.py`, sin sigla) | 4 (444/2022, 657/2023, 1808/2023, 1882/2023) |

Propuestos **fuera** salvo que el administrador diga otra cosa:

| Sección | URL | Entradas | Por qué |
|---|---|---|---|
| Actos administrativos de nombramiento | `/el-ministerio/actos-administrativos-de-nombramiento-{2017-i, 2017-ii, 2018-i, 2019…2026}` (11 páginas) | 1.858 (2017-2026; 2015-2016 no están publicados) | Actos individuales de personal: resoluciones del MRE (~1.050) y **decretos presidenciales** de nombramiento en el servicio exterior (~810). Cada entrada lleva nombre de una persona. Pregunta 3. |
| Alternaciones | `/el-ministerio/alternaciones-{2024,2025}` | 119 | Igual: traslados de funcionarios de carrera diplomática (resoluciones y 8 decretos). |
| Encargos | `/el-ministerio/encargos-2026` | 22 | Igual (sólo existe 2026). |
| Normograma (Avance Jurídico) | `/normograma/compilacion/…` → `docs/resolucion_minrelaciones_NNNN_AAAA.htm`, `circular_minrelaciones_…htm` | ~28 resoluciones de 2026, 47 circulares de 2025, ~40 actos sueltos en temas | Son **transcripciones HTML** (`.htm`), formato que `core/verificacion_archivos.py` no acepta; selección parcial hecha por un tercero; sin PDF original. Pregunta 4. |
| Autos aprobatorios | `/el-ministerio/asuntos-juridicos-internos/autos-aprobatorios` | 170 | Autos de jueces y tribunales que aprueban conciliaciones: no son actos del MRE. |
| Proyectos normativos, agenda regulatoria | `/el-ministerio/proyectos-normativos`, `/el-ministerio/agenda-regulatoria` | — | Borradores y planeación, no actos expedidos. |
| Constancias de cancelación del registro de carrera | `/el-ministerio/vinculacion-de-terceros-cancelacion-…-{2021…2026}` | 8 (2025) | Comunicaciones a terceros, no actos normativos (mismo criterio que ANSV). |
| Normatividad de trámites | `…/apostilla-y-legalizacion-en-linea/normatividad`, `…/determinacion-condicion-refugiado/normativa-vigente`, `…/nacionalidad/normatividad` | 14 / 4 / 0 | Leyes, decretos y convenios de otras autoridades y enlaces al normograma; la única resolución propia (03969 de 2026, apostilla) no está en la lista general (ver Riesgos). |
| Resoluciones en noticias | `/sala-de-prensa/noticias/resolucion-…` | ~12 | Sueltas, sin sección. |
| Fondo Rotatorio del MRE (resoluciones `…F`) | sólo en noticias | — | Otra serie (sufijo `F`), sin listado. |

Familia **con anexos** (`_A01`) para la única entrada con dos documentos
(Resolución 11904 de 2024 y "su anexo técnico"); sin actuaciones, sin
`family_params`.

## Construcción del sitio

- **Drupal 11** (`X-Generator: Drupal 11`) detrás de **Cloudflare**
  (Rocket Loader, caché `cf-cache-status`). Sin cookies de sesión.
- **Dos hosts, dos comportamientos** (comprobado 3 veces en el día, con y
  sin `User-Agent`):

  | Host | Respuesta |
  |---|---|
  | `https://www.cancilleria.gov.co/...` | `403`, `cf-mitigated: challenge` (desafío JavaScript administrado), en **todas** las rutas, incluidos `robots.txt` y `/sites/default/files/*.pdf`. |
  | `https://cancilleria.gov.co/...` | `200`, sin desafío. Es el canónico de la página. |
  | `http://cancilleria.gov.co/...` | `301` → `https://cancilleria.gov.co/...` |
  | `https://cancilleria.gov.co/resoluciones-generales-expedidas` (alias viejo) | `301` → `http://www.cancilleria.gov.co/el-ministerio/…` → desafío. **No se usa el alias**: se pide directo la ruta `/el-ministerio/…`. |

  El scraper **no sigue** redirecciones hacia `www.`; si alguna vez la
  página o un PDF responde con el desafío (`403` con `cf-mitigated` o el
  título "Just a moment"), se avisa por `on_progress` y la sección termina
  sin documentos. Nunca se intenta resolver el desafío.
- **`robots.txt`** (el de `cancilleria.gov.co`): el de Drupal por defecto.
  No prohíbe `/el-ministerio/`, `/normograma/` ni `/sites/default/files/`.
  Nota: el `sitemap.xml` del sitio (21 páginas, ~42.000 URL) anuncia todas
  las URL con `www.`, que hoy están desafiadas.
- **TLS válido** en `cancilleria.gov.co`: certificado de Google Trust
  Services (WE1), SAN `cancilleria.gov.co` y `*.cancilleria.gov.co`, vence
  2027-02-11 (renovación automática de Cloudflare); `Verify return code: 0`.
  **No hace falta `verify=False`.**
- **No hay API**: `/jsonapi` → `404`. La página es un nodo básico de Drupal
  con un solo campo `body` (texto enriquecido) que contiene **un `<ul>` con
  un `<li>` por acto**, en orden descendente aproximado por año (hay dos
  entradas de 2023 metidas entre las de 2024). Sin paginación: **una sola
  petición** de ~110 KB trae todo.
- **Cada `<li>`**: texto libre "Resolución N del D de MES de AAAA
  “epígrafe”" con uno o varios `<a href>` a
  `/sites/default/files/{FOTOS2020|FOTOS2023|FOTOS2024|FOTOS2025|2023-07}/<nombre>.pdf`.
  Variantes reales del texto: "Resolución No. 308 de 2022 …",
  "Resolución No 5396 del 19 de julio de 2022 …", "Resolución 15369 de
  02-Dic-2025 …", "Resolución 75 del 5 de enero de 2022 …",
  "Resolución 2425 del 5 abril de 2022 …" (sin "de"), "Resolucion" sin
  tilde, "Decreto 657 del 28 de abril de 2023. …".
- **Enlaces fragmentados por el editor** (pegado desde Word): en 2 entradas
  el texto está partido en 4-10 `<a>` que alternan **dos archivos
  distintos**, uno de ellos de **otra resolución** (0092 de 2022):
  - 2127 de 2022: `<a>` a `Resolución No. 0092 del 6 de enro de 2022.pdf`
    y a `2127 del 24 de marzo de 2022.pdf`.
  - 0341 de 2022: `<a>` a `Resolución 0341 del 17 de enero de 2022.pdf` y a
    `Resolución No. 0092 …pdf`.

  Regla: de los `<a>` del `<li>`, el documento es el primero **cuyo nombre
  de archivo contiene el número** (comparando por valor numérico); si
  ninguno lo contiene (12 entradas con nombres como `20240425132937673.pdf`,
  `PPDA FONDO ROTATORIO.pdf`, `Asignacion vehiculos.pdf`), el **primero**.
  Los demás enlaces se ignoran salvo que el texto del `<a>` diga "anexo"
  (→ `_A01`). Con esta regla 2127 y 0341 toman su propio PDF, y la 0092
  (que también tiene su propia entrada) no se duplica.
- **Enlaces absolutos a `www.`** (9 entradas, `http://` o `https://`): se
  reescriben a `https://cancilleria.gov.co` + la ruta (los mismos archivos
  responden `200` en el dominio raíz; en `www.` dan `403`).
- **Entrada vacía**: un `<li>` con sólo `&nbsp;` (entre 2023 y 2024). Se
  ignora en silencio.
- **Archivos**: todos PDF (130 enlaces). Muestra de 15 `HEAD` en el dominio
  raíz: `200`, `application/pdf`, `Content-Length`, `ETag` y
  `Last-Modified`, sin redirecciones; la revisión de republicación por tamaño
  sirve (`checks_for_republication = True`, por defecto). PDF escaneados
  **sin capa de texto** (muestra: 634 de 2022), así que no se puede leer la
  fecha del PDF. Tamaño medio ~1,5 MB → **≈ 0,2 GB** en total.
- **Familia modelo:** `mindeporte` / `mincit` (ministerio, HTML, código común
  de decretos). No hay familia con "lista en una sola página de cuerpo
  libre" idéntica; el parseo es más sencillo que en ambas.

## Fechas y filtro

- `f_public = f_providencia` = fecha de expedición, en cascada:
  1. **Texto del `<li>`** (primeros ~120 caracteres, antes del epígrafe):
     "D de MES de AAAA", "D MES de AAAA", "DD-Mmm-AAAA" con
     `core/fecha_es.parse_fecha_providencia_es` (o el mismo patrón de
     `mindeporte`), aceptando el typo "enro". **103 de 127** entradas.
  2. **Nombre del archivo**: `AAAA-MM-DD …` (16083 de 2025:
     `2025-12-19 Resolucion 16083…`), `… de DD-MM-AAAA.pdf` (10 de 2023:
     `Resolución 9243 de 15-11-2023.pdf`, `Decreto 1882 de 07-11-2023.pdf`),
     `… del D de MES de AAAA.pdf` (8251, 8073 de 2022). **13 más**, siempre
     que el año coincida con el del texto.
  3. Si no: **`{año}-01-01`** con aviso (precedente: `colpensiones`,
     `superfinanciera`, `minsalud`). Quedan ~11 (2022: 308, 634, 1035,
     1134, 2814, 2861, 5693, 7943; 2023: 7261, 10452; 2026: 10394, cuyo
     archivo empieza por `2026-08-03`, que coincide con su `Last-Modified` y
     es fecha de carga, no se usa). Pregunta 6.
- **Piso:** 2015 (en la práctica la página empieza en 2022).
- **Retraso de carga** (`Last-Modified` del PDF − expedición, muestra de 12):
  0, 1, 1, 1, 2, 3, 6, 16, 19, 35, 51 y 64 días. La página se lee **entera
  en cada corrida** (una petición), así que mirar atrás no cuesta nada:
  **`scheduled_min_lookback_days = 400`**, que también alcanza las entradas
  con fecha de respaldo `{año}-01-01` subidas a fin de año.
- **Identidad del documento:** `doc_id_uses_publication_date = False`
  (`doc_id` = sólo el enlace, como `ansv`, `dps`, `icbf`). Las fechas salen
  de texto editado a mano y pueden corregirse; con la fecha dentro del
  `doc_id`, una corrección volvería a bajar el PDF. El enlace se guarda ya
  reescrito al dominio raíz, para que no cambie si el editor alterna
  `www.`/relativo.
- **Salud de fuentes:** la página es poco activa: 24 resoluciones en 2025,
  **1 en 2026** (la última carga es del 2026-08-03). **`alerta_margen_dias
  = 180`** tentativo (pregunta 7).

## Número y nombre canónico

- **Sigla `MRE`** (pregunta 5): la usa la propia entidad (el normograma
  rotula "Resolución 15388 de 2026 MRE" y el menú del sitio dice
  "Funcionarios y Contratistas del MRE"). No choca con ninguna sigla existente (`grep` en `core/`: 0
  coincidencias). Los demás ministerios usan siglas de 2-4 letras (`MCIT`,
  `MDEP`, `ME`, `MME`, `MJ`, `MVCT`).
- **Número** = primer número tras "Resolución|Resolucion|Decreto" y un "No."
  / "No" opcional, **tal cual** (regla del administrador del 2026-11-26: sin
  quitar ni poner ceros): `0634` → `R_MRE_0634_2022`; `75` →
  `R_MRE_75_2022`; `15369` → `R_MRE_15369_2025`. Para **comparar** (dedup,
  elegir el archivo) se usa el valor numérico. Largo real: 2-5 cifras (la
  numeración del MRE es consecutiva única para todos sus actos, incluidos los
  de personal: llega a ~16.000 por año).
- **Año** = el de la fecha resuelta; si sólo hay año, el del texto.
- **Decretos** (4): `codigo_ley_decreto("D", número, año)` → `D0444022`,
  `D0657023`, `D1808023`, `D1882023` (sin sigla, para que se deduplique con
  otras fuentes que traigan el mismo decreto, como en `mincit` y
  `mindeporte`). Son decretos del Gobierno nacional sobre la estructura y
  planta del MRE (pregunta 2).
- Entrada sin número reconocible (hoy ninguna): texto saneado del `<li>` con
  `title_unverified=True` y aviso.
- **Anexos:** sólo la 11904 de 2024 ("… y su anexo técnico") →
  `R_MRE_11904_2024` + `R_MRE_11904_2024_A01`.
- `detalle` = epígrafe: el texto del `<li>` desde la primera comilla
  (`"`, `“`) o el primer " - " / ". " después de la fecha, sin comillas.
- `link = {"url": "https://cancilleria.gov.co" + ruta, "method": "GET"}`
  (ruta con `quote` sobre la versión decodificada, para no codificar dos
  veces los `%CC%81` de tildes combinantes que trae algún nombre).
- `save_path = storage_path(_SOURCE, fecha, tipo, f"{title}(extension)")`.
- `_SOURCE = "Ministerio de Relaciones Exteriores"` (pregunta 5: nombre en el
  seed; "Cancillería" quedaría en la descripción de la familia).

## Casos raros del sitio

| Caso | Qué se hace |
|---|---|
| `<li>` con enlaces partidos que alternan el PDF propio y el de la Resolución 0092 de 2022 (2127/2022, 0341/2022) | Regla del archivo que contiene el número (ver Construcción). Prueba propia. |
| 12 archivos cuyo nombre no lleva el número (`20240425132937673.pdf`, `PPDA FONDO ROTATORIO.pdf`, `04.12.24-PROYECTO RES. GESTORES DEL CAMBIO.pdf`…) | Se toma el primer enlace. Ojo con 12523 de 2024: el nombre dice "PROYECTO"; no se descargó en la investigación: se revisa a mano en la corrida real que sea el acto firmado. |
| Enlaces absolutos a `www.` (9) | Se reescriben al dominio raíz. |
| Dos entradas de 2023 entre las de 2024 | Sin efecto: se lee todo y se filtra por fecha. |
| `<li>` vacío | Se ignora. |
| Mismo (prefijo, número, año) dos veces | Hoy no pasa. Si pasa: se queda la primera entrada de la página y se avisa. Mismo enlace en dos entradas: dedup en silencio (lo hace el worker). |
| Página responde con el desafío de Cloudflare | Aviso "la Cancillería exige verificación de navegador" y 0 documentos; no se reintenta. |

## Volumen esperado (por año del acto)

| Sección | 2022 | 2023 | 2024 | 2025 | 2026 | Total |
|---|---|---|---|---|---|---|
| Resoluciones generales | 37 | 32 | 29 | 24 | 1 | 123 (+1 anexo) |
| Decretos (misma página) | 1 | 3 | | | | 4 |
| *Nombramientos (fuera)* | 77 | 242 | 200 | 266 | 284 | 1.858 desde 2017 |
| *Alternaciones + encargos (fuera)* | | | 39 | 80 | 22 | 141 |

Corrida completa: **1 petición** de listado más ~128 descargas (≈ 0,2 GB).
Corrida diaria: 1 petición y casi siempre 0 archivos nuevos.

## Riesgos

1. **Cloudflare.** El dominio raíz está hoy sin desafío, pero es la misma
   zona de Cloudflare: si la Cancillería extiende la regla al dominio raíz,
   la fuente deja de funcionar y **se pausa** (como Minhacienda y
   Superservicios); no hay plan B que no pase por el desafío. El scraper lo
   detecta y avisa (no falla en silencio).
2. **Cobertura incompleta del propio sitio.** La página "Resoluciones
   generales expedidas" es una selección manual y está atrasada: en 2026
   tiene **1** resolución, mientras el normograma transcribe **28**
   resoluciones generales del MRE de 2026 (p. ej. 15388 de 2026, prima
   técnica, publicada en el Diario Oficial 53.701) y la Resolución 03969 de
   2026 (apostilla) sólo está en la página del trámite. No hay forma de
   conseguir esos PDF desde el sitio.
3. **Sin histórico 2015-2021** de resoluciones generales en el sitio.
4. Texto editado a mano: cualquier cambio de formato del editor (tablas en
   vez de lista, otro orden) rompe el parseo; las pruebas usan el HTML real.

## Relación con otras fuentes

- **Decretos** (4): con el código común `D…` se deduplican en el worker con
  cualquier otra fuente que traiga el mismo decreto (p. ej. si algún día se
  integra Presidencia o el DAFP los trae).
- **Migración Colombia** (adscrita al MRE) publica sus propias resoluciones;
  no aparecen en esta página.

## Fuera de alcance (v1)

- Todo lo de la segunda tabla de Objetivo (actos de personal, normograma,
  autos, proyectos, constancias, normatividad de trámites, noticias, Fondo
  Rotatorio).
- El host `www.cancilleria.gov.co` (desafiado).
- Circulares, conceptos y directivas: **el sitio no los publica como PDF**;
  las únicas circulares propias visibles son transcripciones del normograma
  (47 de 2025 y ~26 sueltas 2015-2025).

## Integración

**Archivos nuevos:** `core/scrapers/families/cancilleria.py`
(`@register_family("cancilleria")`), `tests/families/test_cancilleria.py`.

**Archivos que se tocan:** `core/scrapers/families/__init__.py`,
`core/seed.py` (`_SOURCE = "Ministerio de Relaciones Exteriores"`,
`family_params={}`), `tests/test_seed.py` (conteos), ficha en
`docs/guia-despliegue-sistemas.md` (incluido el aviso de `www.` vs. dominio
raíz).

Sin cambios fuera de la familia, sin migración. En producción:
`python -m core.seed` una vez.

## Pruebas

`tests/families/test_cancilleria.py`, con `responses` y el HTML real de la
página:

1. Parseo del `<ul>`: 128 `<li>`, el vacío se ignora.
2. Número: "Resolución No. 308", "No 5396", "Resolucion …", "Decreto 657";
   tal cual (`0634`, `75`).
3. Fecha: texto ("5 abril de 2022", "02-Dic-2025", "6 de enro de 2022"),
   nombre de archivo (`AAAA-MM-DD`, `DD-MM-AAAA`, "del 31 de octubre de
   2022"), respaldo `{año}-01-01` con aviso.
4. Elección del archivo: 2127 y 0341 de 2022 toman su PDF, no el de la
   0092; sin número en el nombre → primer enlace; anexo de la 11904 →
   `_A01`.
5. Reescritura `http(s)://www.cancilleria.gov.co/...` → dominio raíz;
   `quote` sin doble codificación.
6. Decretos → `D0444022`.
7. Página con desafío de Cloudflare (`403` + `cf-mitigated: challenge`) →
   aviso y 0 documentos, sin excepción; redirección a `www.` no se sigue.
8. Filtro por fecha y piso, `stop_event`, `limit`,
   `scheduled_min_lookback_days`, `doc_id_uses_publication_date is False`,
   `alerta_margen_dias`.

## Preguntas para el administrador

1. **Host sin `www`.** `www.cancilleria.gov.co` exige el desafío de
   Cloudflare; `cancilleria.gov.co` (el canónico del propio sitio) no. ¿Se
   acepta usar el dominio raíz (propuesto: no se salta ningún desafío, es la
   URL oficial que el sitio declara), o se trata como fuente bloqueada y se
   pausa desde ya?
2. **Alcance:** ¿sólo la página "Resoluciones generales expedidas"
   (123 resoluciones + 4 decretos, 2022-2026, propuesto)? ¿Los 4 decretos
   de estructura y planta se traen con el código común `D…` (propuesto) o se
   dejan fuera por ser del Gobierno nacional?
3. **Actos de personal** (nombramientos 2017-2026: 1.858; alternaciones
   2024-2025: 119; encargos 2026: 22): ¿fuera (propuesto), o se traen como
   sección aparte? Traen nombres de personas y la mitad de los nombramientos
   son decretos presidenciales. Si se traen, sería una segunda fase con su
   propio diseño corto (las páginas tienen número y fecha limpios: "Resolución
   0068 del 3 de enero de 2025 - Nombre").
4. **Normograma (Avance Jurídico):** tiene resoluciones de 2026 y circulares
   de 2025 que el sitio no publica en PDF, pero sólo como `.htm`. ¿Se deja
   fuera (propuesto) o se considera admitir HTML en
   `core/verificacion_archivos.py` (cambio fuera de la familia)?
5. **Sigla `MRE`** y nombre de la fuente "Ministerio de Relaciones
   Exteriores": ¿se aprueban?
6. **Fecha sólo con año** (~11 entradas, PDF escaneados sin texto):
   ¿`{año}-01-01` con aviso (propuesto) o se omiten?
7. **Salud de fuentes:** la página casi no se actualiza en 2026 (1 entrada).
   ¿`alerta_margen_dias = 180` (propuesto) o más? ¿Vale la pena integrar una
   fuente con ~25 documentos al año y riesgo de bloqueo, o se aplaza hasta
   que la Cancillería publique un listado completo?
