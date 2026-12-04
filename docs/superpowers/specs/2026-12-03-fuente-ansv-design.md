# Fuente Agencia Nacional de Seguridad Vial (ANSV) — diseño

**Fecha:** 2026-12-03
**Entidad:** Agencia Nacional de Seguridad Vial (`ansv`, sigla propuesta `ANSV`)
**Estado:** pendiente de aprobación del administrador. No hay código: este
documento es sólo el diseño (paso 3 de `docs/guia-integracion-fuentes.md`).

> El enlace que dio el usuario (`https://ansv.gov.co/es/normativa`) es un
> **menú** (portada de la sección "Normativa": nueve enlaces y un bloque
> "Normativa reciente" con los últimos 10 nodos), no un listado. Los
> listados reales son `https://ansv.gov.co/normativa/<sección>`
> (`resoluciones`, `decretos`, `leyes`, `acuerdos`, `circulares`,
> `conceptos`, `proyectos`, `normograma`, `manuales`): **todas son la misma
> vista de Drupal** (`normativas`, display `block_2`) con el filtro "Tipo de
> normatividad" preseleccionado. Detrás de esa vista hay un único tipo de
> contenido, `node--normativa`, que el sitio expone **abierto por JSON:API**
> (`/es/jsonapi/node/normativa`). Esa es la base de esta fuente.

## Objetivo

Familia de scraper nueva `ansv`, desde **2015** (fecha de expedición).
Propuesta de alcance (pregunta 1): lo que expide la propia ANSV.

| Sección | Listado HTML | Término "Tipo de normatividad" (tid) | tipo | título | Nodos desde 2015 |
|---|---|---|---|---|---|
| Resoluciones | `/normativa/resoluciones` | `Resolución` (407) | `Resolución` | `R_ANSV_{número}_{año}` | 1.156 |
| Circulares | `/normativa/circulares` | `Circular` (403) | `Circular` | `C_ANSV_…` / `CE_ANSV_…` / `CJ_ANSV_…` (ver Número) | 95 |
| Acuerdos (Consejo Directivo) | `/normativa/acuerdos` | `Acuerdo` (402) | `Acuerdo` | `A_ANSV_{número}_{año}` | 13 (el último es de 2023) |

Propuestos **fuera** salvo que el usuario diga otra cosa (preguntas 2 y 3):

| Término (tid) | Nodos desde 2015 | Por qué |
|---|---|---|
| `Concepto` (494) | 15 | 14 son avisos "Comunicación a Terceros – Cancelación en el Registro Público de Carrera Administrativa" (notificaciones a terceros, no conceptos); sólo 1 es un concepto jurídico (subsidios de transporte a estudiantes, 2026-06-30). Todos con número `0`. |
| `Directriz` (2321) | 3 | Directrices del Comité de Conciliación 001/2020, 002/2021, 003/2022 (número `0` en dos). No tienen listado propio en el menú. |
| `Decreto` (404) | 43 | Decretos del Gobierno nacional (DUR 1079 de 2015, escalas salariales, presupuesto), no actos de la ANSV. Mismo criterio que DPS. |
| `Ley` (405) | 5 | Leyes de presupuesto y Plan Nacional de Desarrollo. |
| `Manual` (406), `Normograma` (478), `Proyecto de normativa` (495), `Lineamientos` (2550), `Guías/documentos técnicos` (2320) | 34 / 21 / 51 / 2 / 1 | Documentos de gestión, borradores (muchos `.docx`) y normogramas `.xlsx`; no son actos expedidos. |

Familia **con anexos** (`_A01`, `_A02`) cuando un nodo trae varios archivos;
sin actuaciones, sin `family_params`.

## Construcción del sitio

- **Drupal 8+** (tema `bootstrap_sass`/`bootstrap_barrio`, Apache). Sin WAF,
  sin captcha, sin desafío de JavaScript, **sin cookies** (ni siquiera de
  sesión). `robots.txt` es el de Drupal por defecto (no prohíbe `/jsonapi`
  ni `/sites/default/files`). Responde igual a `ansv.gov.co` y
  `www.ansv.gov.co`.
- **TLS válido**: certificado `*.ansv.gov.co` de Sectigo (OV R36) con la
  cadena completa (`Verify return code: 0`). No hace falta `verify=False`.
- **Listado HTML** (`/es/normativa/resoluciones?…&page=N`): vista con
  filtros expuestos `combine` (texto), `field_tipo_de_normatividad_target_id`,
  `field_tematicas_opcionales_target_id`, `field_ano_de_publicacion_normati_target_id`
  (el desplegable de años **termina en 2023**) y orden por
  `field_fecha_de_expedicion_normat_value`. **10 por página**,
  `items_per_page` no se respeta (116 páginas para resoluciones, ~1,5 s cada
  una). Cada fila trae tipo, número, `<time datetime>` de expedición,
  título, fecha de creación y un `<a>` "Ver documento". Cuando el nodo tiene
  varios archivos el `href` sale **con las dos rutas pegadas por coma**
  (`/…/261029_Resolución_862.pdf, /…/Anexos_Resolucion_862-2026.zip`): otra
  razón para no usar el HTML.
- **JSON:API (propuesto)**, módulo núcleo de Drupal, abierto al anónimo:

  ```
  GET /es/jsonapi/node/normativa
      ?filter[t][condition][path]=field_tipo_de_normatividad.drupal_internal__tid
      &filter[t][condition][value]=407
      &filter[d][condition][path]=field_fecha_de_expedicion_normat
      &filter[d][condition][operator]=>=
      &filter[d][condition][value]=2026-09-01
      &sort=-field_fecha_de_expedicion_normat
      &include=field_archivo
      &fields[node--normativa]=title,created,field_numero,field_fecha_de_expedicion_normat,field_archivo
      &fields[file--file]=uri,filemime,filesize
      &page[limit]=50
  ```

  - `page[limit]` tope **50** (lo impone JSON:API); se sigue
    `links.next.href` hasta que no venga. ~1,5 s por página con
    `include=field_archivo`; ~5 s si además se incluyen las taxonomías (no
    hace falta: el filtro ya fija el tipo).
  - Filtros probados: por `tid` del tipo (también funciona por
    `field_tipo_de_normatividad.name`) y por rango de
    `field_fecha_de_expedicion_normat` (`>=`, `<=`). Ejemplo real: 29
    resoluciones desde 2026-09-01 en una sola respuesta.
  - Nodos sin acceso anónimo no vienen y se cuentan en `meta.omitted`
    (5 en todo el tipo hoy). Se ignoran.

| Dato | Campo JSON:API |
|---|---|
| número | `attributes.field_numero` (texto) |
| fecha de expedición | `attributes.field_fecha_de_expedicion_normat` (`AAAA-MM-DD`) |
| fecha de carga | `attributes.created` (ISO con zona) |
| epígrafe | `attributes.title` (muchas veces empieza por "Resolución N de AAAA: …") |
| archivo(s) | `relationships.field_archivo.data[]` → `included[file--file].attributes.uri.url` (`/sites/default/files/AAAA-MM/<nombre>`) |
| tipo | filtro de la consulta (`field_tipo_de_normatividad`) |
| temática | `field_tematicas_opcionales` (nombramientos, comisiones, contratación directa…); no se usa |
| año de publicación | `field_ano_de_publicacion_normati` (taxonomía); no se usa: 13 nodos no coinciden con la fecha de expedición |

- **Archivos**: todos en `https://ansv.gov.co/sites/default/files/…`
  (Apache estático). `HEAD` responde `200` con `Content-Length`, `ETag` y
  `Last-Modified`, sin redirecciones: la revisión de republicación por
  tamaño sirve (`checks_for_republication = True`, por defecto). Tipos en el
  alcance: PDF (1.261), `.docx` (3 resoluciones), `.xlsx` (1 circular),
  `.zip` (1, los anexos de la Resolución 862 de 2026: 17 PDF más
  `__MACOSX/`, que la verificación ya ignora). Todos permitidos por
  `core/verificacion_archivos.py`.
- **No hay familia con JSON:API en el proyecto.** El Drupal más parecido es
  `icbf` (lee la vista HTML). Aquí se propone JSON:API por ser estable,
  filtrable por fecha en el servidor y traer los archivos separados.
  Alternativa si el administrador prefiere no depender de JSON:API: la
  vista HTML con `field_tipo_de_normatividad_target_id` y orden descendente
  por fecha, parando al pasar `fini` (pregunta 7).

## Fechas y filtro

- `f_public = f_providencia = field_fecha_de_expedicion_normat`. Limpia y
  siempre presente (0 nodos sin fecha). La fecha de carga (`created`) no se
  usa como fecha del documento.
- Filtro **en el servidor**: `field_fecha_de_expedicion_normat >= max(fini, 2015-01-01)`
  y `<= ffin`, por sección. **Piso:** 2015.
- **Retraso de carga** (`created − expedición`), resoluciones expedidas
  desde junio de 2024 (157): mediana 5 días, p90 98, p95 141, máximo 214
  (21 llegan con más de 60 días, 9 con más de 120). Circulares: mediana 1
  día, máximo 19. Hay cargas por tandas (p. ej. el 2026-10-27 subieron
  resoluciones de finales de septiembre). Como el filtro va en el servidor,
  mirar atrás cuesta poco (~3 páginas de 50 para resoluciones):
  **`scheduled_min_lookback_days = 240`** (pregunta 5).
- **Identidad del documento:** `doc_id_uses_publication_date = False`
  (`doc_id` = sólo el enlace, como `dps`, `minsalud`, `icbf`). La ANSV
  corrige fechas a mano (ver la `0021-08-17` abajo); con la fecha dentro del
  `doc_id`, una corrección volvería a bajar el mismo PDF. La ruta
  `/sites/default/files/AAAA-MM/<nombre>` es estable.
- **Fecha imposible** (año < 2000): hoy un solo caso, el nodo 5738
  (`0021-08-17`, Resolución 20213040035705 de 2021). Se intenta el año del
  título (`… de 2021` / `del 170821`); si no se puede, se omite con aviso.
  Ojo: el filtro del servidor no lo devuelve en un rango ≥ 2015, así que el
  caso sólo se ve en una corrida que pida desde antes (no se pide): en la
  práctica, **se pierde** salvo que la ANSV lo corrija. Es duplicado del
  nodo 5833 (misma resolución, ver Casos raros), así que no se pierde
  contenido.
- **Salud de fuentes:** resoluciones publica casi cada semana (la pausa más
  larga por fecha de expedición desde 2024 es de 33 días); con el retraso
  de carga, **`alerta_margen_dias = 150`** tentativo, se ajusta tras la
  corrida real. Acuerdos está parada desde 2023.

## Número y nombre canónico

- **Sigla `ANSV`** (pregunta 6): es la que usa la entidad en sus actos y en
  su dominio. No choca con ninguna sigla existente (`grep` en el repo: 0
  coincidencias).
- Número = `field_numero` sin espacios de los extremos, **tal cual** (regla
  del administrador del 2026-11-26: sin quitar ni poner ceros):
  `912` → `R_ANSV_912_2026`; `064` → `R_ANSV_064_2022`; circular `001` →
  `C_ANSV_001_2026`. Para **comparar** números (dedup) se usa el valor
  numérico.
  Largo del número en resoluciones: 1-4 cifras (1.153), 14 cifras (5, ver
  abajo).
- **Número `0` o vacío** (23 resoluciones, casi todas de 2021-2022; 2 circulares
  de 2021; todos los conceptos y directrices): se toma del inicio
  del epígrafe (`^\W*Resoluci[oó]n\s+(N[uú]mero\s+|No\.?\s*)?(\d+)`, p. ej.
  "Resolución 27 de 2021 …", "RESOLUCIÓN 968 DEL 30 DE DICIEMBRE DE 2022");
  si no, del nombre del archivo (`RESOL%20342%20DEL%2004102021…` → `342`);
  si tampoco, texto saneado del epígrafe con `title_unverified=True` y aviso.
  Hoy quedan sin número 2 resoluciones de presupuesto de 2021 (nodos 5180,
  6489: el archivo dice "RESOLUCIÓN 330 MODIFICACIÓN…" en el segundo).
- **Número del campo distinto del epígrafe**: 2 casos reales, nodo 9117
  (campo `939`, epígrafe y archivo `936`) y nodo 5963 (campo `429`,
  epígrafe y archivo `249`). Propuesta: si el epígrafe **empieza** por
  "Resolución N" y N no coincide con el campo, **manda el epígrafe** y se
  avisa (pregunta 8). No se usa un "Resolución N" que aparezca más adentro
  del epígrafe: casi siempre es la resolución que se modifica (53 falsos
  positivos con esa regla).
- **Resoluciones de 14 cifras** (`20203040011245`, `20203040023385`,
  `20213040035705`, `20233040025895`, `20233040025995`): son radicados de
  Orfeo del **Ministerio de Transporte** (fotodetección, casco, auditorías
  en seguridad vial, gestión de la velocidad) que la ANSV republica porque
  le competen. También el nodo 7270 (campo `9425`, 2022, "modifica la
  Resolución 3245 de 2009 del Ministerio de Transporte") parece un radicado
  de MinTransporte recortado. Ver "Relación con MinTransporte" y pregunta 4.
- **Circulares: clase por el epígrafe.** La ANSV lleva series separadas:
  en 2023 hay circulares internas 001-046 (epígrafe "Circular 0NN de 2023")
  **y** externas 001-003 más "Circular Externa 1/2 de diciembre". Sin la
  clase, `C_ANSV_001_2023` saldría tres veces. Regla: "Conjunta" en el
  epígrafe o el archivo → `CJ` (3: 028/2024, 058/2024, 023/2025); "Externa"
  → `CE` (11); si no, `C` (80). Prefijos ya usados en `auditoria`.
- **"Directiva 001 de 2023"** (nodo 9517, Semana Santa) está cargada como
  Circular; como circular saldría `C_ANSV_001_2023` y chocaría con la
  circular interna 001 de 2023. Propuesta: si el epígrafe dice "Directiva", prefijo
  `DIR` (como `mineducacion`, `mininterior`), tipo `Directiva`
  (pregunta 9).
- Acuerdos: `A_ANSV_{número}_{año}` (prefijo `A` como `cdmb`): `001` →
  `A_ANSV_001_2023`.
- **Anexos:** si `field_archivo` trae varios archivos, el primero es el
  documento y los demás `_A01`, `_A02`… Casos: Resolución 862 de 2026
  (PDF + ZIP), 20233040025895 (3 PDF), 20233040025995 (2 PDF).
- `detalle` = epígrafe (`title`).
- `link = {"url": "https://ansv.gov.co" + uri.url, "method": "GET"}`.
- `save_path = storage_path(_SOURCE, fecha, tipo, f"{title}(extension)")`.

## Casos raros del sitio

| Caso | Qué se hace |
|---|---|
| Nodo sin archivo (hoy: Resoluciones 1112/2025, 1327/2025, 023/2026; Circular Conjunta 058/2024) | Se omite **con aviso**. |
| Mismo número dos veces en el año, mismo archivo o mismo tamaño (`151`/2020, `351`/2021, `561`, `601`, `967`/2022, `156`, `186`/2023, `814`/2026: re-cargas, a veces con `_0` en el nombre o en otra carpeta `AAAA-MM`) | Dedup por (prefijo, valor numérico, año): se queda el nodo de `created` más antiguo; aviso. |
| Mismo número dos veces con archivos distintos (`369`/2019: la resolución y el acuerdo sindical que adopta; `243`/2017 con fechas distintas; `955`/2022 con la "Tabla de honorarios vigente") | Igual: se queda el primero y se avisa con los dos nodos. No se "arregla". |
| Resolución `29` de 2020 y nodo 9389 (`29`, `2020-12-31`, archivo "RESOLUCIÓN 29 de 2021") | Error de carga del sitio: el dedup se queda con el primero y avisa. |
| Mismo archivo en dos nodos con números distintos (`263`/`269` de 2019) | Dedup por enlace, en silencio (ya lo hace el worker); aviso con los dos números. |
| Fecha `0021-08-17` (nodo 5738) | Ver Fechas. |
| Circular externa 001 de 2023 dos veces (nodos 9484 y 9516, el segundo con `_0`) | Dedup por (CE, 1, 2023) + aviso. |
| Nodo de "Circular" que es un anexo (6434, "Anexo-Aplicativo-PPDA", número `0`) | Queda sin número verificable → `title_unverified=True` y aviso. No se intenta pegarlo a su circular. |
| `field_numero` con espacios (`' 1'`) | Se recorta. |

## Volumen esperado (por fecha de expedición)

| Sección | 2015 | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | Total |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Resoluciones | 2 | 8 | 104 | 89 | 369 | 30 | 40 | 179 | 128 | 86 | 53 | 68 | 1.156 |
| Circulares | 0 | 0 | 2 | 1 | 2 | 0 | 2 | 1 | 53 | 20 | 9 | 5 | 95 |
| Acuerdos | 0 | 1 | 3 | 0 | 3 | 3 | 1 | 1 | 1 | 0 | 0 | 0 | 13 |
| *Conceptos (fuera)* | | | | | | | | | | | 4 | 11 | 15 |
| *Directrices (fuera)* | | | | | | 1 | 1 | 1 | | | | | 3 |
| *Decretos (fuera)* | 6 | 5 | 7 | 7 | 4 | 6 | 3 | 0 | 2 | 3 | 0 | 0 | 43 |

Las resoluciones no son todo lo que expide la ANSV (2019: 369 cargadas casi
todas en bloque entre marzo y agosto de 2019; 2020-2021: 30-40). 345 son
de nombramientos, 213 de comisiones, 70 de contratación directa, 18 de
renuncias y 17 de encargos (temática del sitio; 486 sin temática):
**mucho acto de personal** (pregunta 10).

Tras dedup quedan ~1.250 documentos, **≈ 1,1 GB** (el mayor del alcance:
23,8 MB; el decreto de 199,7 MB queda fuera). Corrida completa: ~30
peticiones de listado (~1 min) más las descargas. Corrida diaria: 3
secciones × 1-3 páginas y 0-5 archivos nuevos.

## Relación con MinTransporte y Supertransporte

La ANSV está adscrita al Ministerio de Transporte
(`docs/superpowers/specs/2026-12-03-fuente-mintransporte-design.md`).
Coincidencias:

- **Resoluciones de MinTransporte republicadas por la ANSV** (6, de 2020 a
  2023, ver Número). MinTransporte v1 sólo cubre su buscador nuevo (desde
  junio de 2024), así que **hoy no hay solape**. Si MinTransporte suma su
  histórico, saldrían dos veces con distinta sigla (`R_ANSV_20233040025895_2023`
  y `R_MT_20233040025895_2023`); no se deduplican (pregunta 4).
- **Circulares conjuntas** (`CJ`, 3) firmadas con MinTransporte y/o
  Supertransporte (planes de vigilancia y control en temporadas, Plan 365):
  pueden aparecer también en `mintransporte` (`C_MT_…`, 3 circulares en
  total en su buscador) o `supertransporte` (`C_SPT_…`). Igual que en el
  diseño de MinTransporte: cada entidad publica su copia, no se deduplican.
- Decretos (fuera de alcance aquí) serían los mismos del sector; si algún día
  se traen, usarían el código común `D…` de `core/naming.py`.

## Fuera de alcance (v1)

- Conceptos, directrices, decretos, leyes, manuales, normogramas, proyectos,
  lineamientos y guías (tabla de Objetivo).
- Antes de 2015 (1 resolución, 1 ley, 1 manual).
- La página "Ver contenido" de cada nodo (`/es/normativa/<alias>`): repite
  los mismos campos.
- Otros apartados del sitio (Observatorio, boletines, Escuela, contratación,
  "Transparencia → Normativa", que enlaza a estas mismas vistas).

## Integración

**Archivos nuevos:** `core/scrapers/families/ansv.py`
(`@register_family("ansv")`), `tests/families/test_ansv.py`.

**Archivos que se tocan:** `core/scrapers/families/__init__.py`,
`core/seed.py` (`_SOURCE = "Agencia Nacional de Seguridad Vial"`,
`family_params={}`), `tests/test_seed.py` (conteos), ficha en
`docs/guia-despliegue-sistemas.md`.

Sin cambios fuera de la familia, sin migración. En producción:
`python -m core.seed` una vez.

## Pruebas

`tests/families/test_ansv.py`, con `responses` y JSON real de
`/es/jsonapi/node/normativa`:

1. Armado de la URL de consulta (tid, rango de fechas, `page[limit]=50`) y
   paginación por `links.next`.
2. Lectura de `included` → enlaces absolutos; nodo con 3 archivos →
   documento + `_A01` + `_A02`; nodo sin archivo → omitido con aviso.
3. Número: tal cual (`064`); `0`/vacío → del epígrafe ("Resolución 27 de
   2021 …", "RESOLUCIÓN 968 DEL 30 DE …"), luego del archivo
   (`RESOL%20342%20DEL…`), si no `title_unverified`; campo ≠ inicio del
   epígrafe (`939`/"RESOLUCION 936 …") → epígrafe + aviso; "modifica la
   Resolución 380" **no** cuenta.
4. Circulares: `C`/`CE`/`CJ` por epígrafe y archivo; "Directiva 001 de
   2023" → `DIR` (si se aprueba).
5. Dedup por (prefijo, número, año) con aviso; mismo enlace en silencio.
6. Fecha `0021-08-17` → año del epígrafe o aviso.
7. Filtro por fecha y piso; `scheduled_min_lookback_days`,
   `doc_id_uses_publication_date is False`, `alerta_margen_dias`.
8. `stop_event`, `limit`, una sección que falla (aviso y sigue), sección
   vacía → aviso, respuesta con `errors` de JSON:API → aviso.

## Preguntas para el usuario / administrador

1. **Secciones:** ¿Resoluciones, Circulares y Acuerdos (propuesto)?
2. **Conceptos:** 14 de 15 son avisos "Comunicación a Terceros" de
   cancelación de carrera administrativa, no conceptos. ¿Se dejan fuera
   (propuesto), se trae sólo el concepto real, o todo como `CTO_ANSV_…`
   (con número inventado a partir de la fecha, porque todos dicen `0`)?
3. **Directrices** del Comité de Conciliación (3, 2020-2022): ¿fuera
   (propuesto) o como `DIR_ANSV_…`?
4. **Resoluciones de MinTransporte** que publica la ANSV (6, 2020-2023):
   ¿se traen como `R_ANSV_<radicado>_<año>` (propuesto: es lo que publica la
   ANSV), o se excluyen por ser de otra entidad?
5. **Mirar atrás 240 días** en la corrida diaria por el retraso de carga
   de resoluciones (p95 141, máximo 214 días). ¿Aceptable? Alternativa:
   filtrar por fecha de carga (`created`) en la corrida diaria.
6. **Sigla `ANSV`:** ¿se aprueba?
7. **Transporte:** ¿JSON:API (propuesto) o la vista HTML? JSON:API es un
   módulo de Drupal abierto al público por la entidad; si un día lo
   cierran, el plan B es la vista HTML (10 por página).
8. **Número del campo vs. epígrafe** (2 casos): ¿manda el epígrafe cuando
   empieza por "Resolución N" (propuesto) o el campo `field_numero`?
9. **"Directiva 001 de 2023"** cargada como circular: ¿`DIR_ANSV_001_2023`
   tipo `Directiva` (propuesto) o se deja como circular?
10. **Actos de personal** (nombramientos, comisiones, encargos, renuncias,
    contratación directa: ~660 de 1.156): ¿se traen todos (propuesto, como
    en las demás fuentes) o se filtran por temática? El filtro por temática
    no es fiable: 486 resoluciones no tienen temática.
