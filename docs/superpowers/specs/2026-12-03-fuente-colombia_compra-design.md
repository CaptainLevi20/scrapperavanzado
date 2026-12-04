# Fuente Colombia Compra Eficiente (ANCP-CCE) — diseño

**Fecha:** 2026-12-03
**Entidad:** Agencia Nacional de Contratación Pública – Colombia Compra
Eficiente (`colombia_compra`, sigla propuesta `ANCP`)
**Estado:** pendiente de aprobación del administrador.

> El enlace que dio el usuario
> (`https://www.colombiacompra.gov.co/normativa-y-relatoria/circulares`)
> **sí es un listado real** (72 circulares, 2013-2026), pero su página madre
> (`/normativa-y-relatoria`) es un **menú**: Circular Externa Única, Manuales
> y guías, Documentos tipo, Relatoría, Acuerdos comerciales.
>
> Los **conceptos** de la Agencia no están en el sitio principal: viven en la
> **Relatoría** (`relatoria.colombiacompra.gov.co`), otro WordPress con 7.921
> conceptos (2019-2026). Las **resoluciones** tampoco están en "Normativa":
> están en Transparencia (`/transparencia/resoluciones`), y hoy **127 de 158
> no se pueden descargar** (el servidor responde `403` en cuatro carpetas de
> `wp-content/uploads`; ver Casos raros).

## Objetivo

Familia de scraper nueva `colombia_compra`, desde **2015** (año de
expedición). Propuesta de alcance:

| Sección | Origen (REST de WordPress) | tipo | título | Desde 2015 |
|---|---|---|---|---|
| Circulares | `www.colombiacompra.gov.co/wp-json/wp/v2/circular` (taxonomía `ano_circular`) | `Circular` / `Circular conjunta` | `C_ANCP_{número}_{año}` / `CJ_ANCP_{número}_{año}` | 56 entradas (≈ 53 circulares, ver Casos raros) |
| Conceptos | `relatoria.colombiacompra.gov.co/wp-json/wp/v2/conceptos` | `Concepto` | `CTO_ANCP_{número}_{año}` | 7.921 (todos son de 2019 en adelante) |
| Resoluciones | `www.colombiacompra.gov.co/wp-json/wp/v2/transparencia?tema-transparencia=227` (taxonomía `ano-transparencia`) | `Resolución` | `R_ANCP_{número}_{año}` | 158 entradas, **sólo 31 descargables hoy** (pregunta 2) |

Familia **con anexos** (`_A01`, `_A02`…) en circulares y resoluciones; sin
actuaciones, sin `family_params`.

Las resoluciones de Transparencia son una **selección** (funcionamiento
interno, grupos de trabajo, comités, manuales, documentos tipo), no todo lo
que expide la Agencia.

## Construcción del sitio

- Dos instalaciones **WordPress** independientes, ambas con la API REST
  abierta (familias modelo: `dps`, `adr`):
  - `www.colombiacompra.gov.co`: tema BeTheme + WPBakery (`js_composer`),
    Apache 2.4. Tipos propios: `circular`, `transparencia`, `manual`,
    `consultas-y-derechos`, `boletin`, etc.
  - `relatoria.colombiacompra.gov.co`: tipos `conceptos`, `providencias`
    (Consejo de Estado), `laudo`, `normativa`; taxonomías `descriptor` y
    `restrictor`. Tiene instalado un plugin de WAF propio (`waf-ae/v1`, con
    "bans" y "lockouts" por IP): **no** mostró desafío ni bloqueo durante la
    investigación (≈ 300 peticiones a 0,3-0,6 s), pero obliga a ir despacio.
- **Sin JavaScript obligatorio, sin captcha, sin bot manager.** TLS válido en
  los dos hosts (no hace falta `verify=False`).
- La REST pagina con `per_page` (máx. 100) y `page`; el total viene en
  `X-WP-Total` / `X-WP-TotalPages`. Acepta `_fields` (listados livianos:
  34 KB por página de 100 conceptos) y `after=<ISO>` (fecha de entrada en
  WordPress).
- **El archivo no viene en la REST** (`acf: []`; el contenido trae sólo el
  resumen). Sale de la **página de detalle** de cada entrada:

  | Sección | Página de detalle | Archivo principal | Anexos |
  |---|---|---|---|
  | Circular | `/archivos/circular/<slug>` | `a.btn.btn-full` ("Descargar circular completa") dentro de `div.circular-container` | `div.anexo-item a` ("Anexos de la circular") |
  | Resolución | `/archivos/transparencia/<slug>` | `a.btn-full` ("Descargar documento completo") dentro de `div.transparencia-container` | `div.anexo-item a` |
  | Concepto | `/conceptos/<slug>/` (≈ 70 KB) | primer `a[href*="/wp-content/uploads/"]` del `h1.rel-page-title` ("Descargar archivo") | — |

  La relatoría trae además la tabla `table.rel-doc-details-table` con
  `Fecha` (`dd/mm/aaaa`), `No. radicado interno`, `Año`, `Mes`,
  `Radicado de Entrada`, `Radicado de Salida` y `Actor` (nombre del
  peticionario: **no se guarda**).
- Alternativa probada: `wp/v2/media?parent=<id>[,<id>…]` devuelve los
  adjuntos de cada entrada en lote, pero **no dice cuál es el principal** y
  en la relatoría trae versiones viejas (315 conceptos tienen 2-10 adjuntos;
  la página de detalle enlaza sólo uno). Se usa la página de detalle.
- Formatos: circulares y resoluciones en PDF; conceptos en **DOCX** (8.275
  de 8.307 adjuntos; 32 PDF), que ya admite la verificación de archivos. El
  servidor de la relatoría declara los DOCX como `application/msword`; el
  descargador decide por el contenido real.
- `HEAD` funciona en los dos hosts (`Content-Length`, `ETag`,
  `Last-Modified`): `checks_for_republication = True` (por defecto).

## Fechas y filtro

La fecha de entrada de WordPress (`date`) **no es la de expedición** en el
material viejo: hubo cargas masivas (circulares el 2014-08-01, 2015-08-27,
2017-06-01, 2020-06-19, 2021/2022/2023-08-14 y 2025-03-25; resoluciones el
2024-10-01; conceptos el 2024-05-10). La circular 005 del 27-10-2020 tiene
fecha de entrada 2020-06-19, **anterior** a su expedición.

### Conceptos

- `f_providencia` = campo `Fecha` de la página de detalle (`dd/mm/aaaa`;
  coincide con el radicado de salida en las 16 muestras revisadas,
  2019-2026).
- `f_public` = `date` de WordPress (fecha en que apareció en la relatoría).
  **`filters_by_publication_date = True`**: el retraso de carga va de 0 días
  a más de 2 meses (C-739 de 2024: expedido 26-11-2024, subido 22-01-2025);
  filtrando por expedición, la corrida diaria se los saltaría.
- La búsqueda usa `after=fini` en la REST: sólo pide detalle de lo que
  entró a WordPress en la ventana. Corrida diaria: ~1-2 páginas REST + 5-15
  páginas de detalle.
- Carpeta de guardado (`storage_path`) por la **fecha de expedición**, no por
  la de entrada: si no, 4.200 conceptos de 2019-2023 caerían en la carpeta de
  2024 (pregunta 5).
- Piso 2015 sobre la expedición (no recorta nada hoy).
- `Fecha` vacía o ilegible → año del título, 1 de enero, y aviso.

### Circulares y resoluciones

Pocas entradas (≤ 2 páginas REST por sección): se lee **todo** el listado en
cada corrida y se pide detalle sólo de lo que cae en el rango. Fecha de
expedición, en este orden:

1. Fecha escrita en el título (`Circular Externa No. 17 de 11 de febrero de
   2015`, `Resolución 729 de fecha 20 de diciembre 2024`,
   `… N. 201 del 7-04-2026`). Sólo la cabeza del título, antes de `«`, `“`,
   `–` o `:`, porque el epígrafe cita otras fechas.
2. `date` de WordPress, si es del mismo año que la taxonomía de año y **no**
   es una fecha de carga masiva (una fecha que comparten 3 o más entradas de
   la sección).
3. Si no, **1 de enero del año** de la taxonomía (regla sólo-año, como los
   conceptos de `supertransporte`).

Con esa regla, desde 2015: circulares 18 por título, 15 por fecha de
entrada y 23 sólo-año; resoluciones 11, 17 y **129** sólo-año (pregunta 4).

- `f_public = f_providencia`. `filters_by_publication_date = False` en
  estas dos secciones (el atributo es de la familia; ver Integración).
- **Identidad:** `doc_id_uses_publication_date = False` (sólo el enlace del
  archivo). Si una fecha sólo-año se corrige después (título editado), el
  mismo PDF no debe entrar como nuevo.
- `scheduled_min_lookback_days = 60` para estas dos secciones: el
  listado completo cuesta lo mismo, y circulares como la 008 de 2025 se
  subieron en marzo de 2026.

## Número y nombre canónico

Número **tal cual lo escribe la entidad**, sin quitar ni poner ceros (regla
del administrador del 2026-11-26 para ADRES, DPS y Función Pública).

| Caso | Ejemplo en el sitio | Título |
|---|---|---|
| Circular externa | `Circular Externa No. 005 de 27 de Octubre de 2020` | `C_ANCP_005_2020` |
| Circular vieja (numeración corrida 2013-2017) | `Circular Externa No. 21 de 22 de febrero de 2017` | `C_ANCP_21_2017` |
| `N0.`, `NRO.`, `No`, `-` | `Circular N0. 007 de 2020`, `CIRCULAR-EXTERNA No. 003 – …` | `C_ANCP_007_2020`, `C_ANCP_003_2024` |
| Circular conjunta | `Circular conjunta No. 01 del 2023` | `CJ_ANCP_01_2023` |
| Circular Única Externa (sin número) | `Circular Única Externa de 2023` | `C_ANCP_UNICA_2023` (pregunta 6) |
| Concepto | `C-1659 de 2026` | `CTO_ANCP_1659_2026` |
| Concepto con letra | `C-273A de 2025`, `C1239A de 2025` | `CTO_ANCP_273A_2025` |
| Concepto de unificación | `CU-308 de 2026`, `CU -180 de 2022` (12 en total) | `CTO_ANCP_CU308_2026` (pregunta 7) |
| Concepto con radicado viejo | `4201912000008390` (327, de 2019-2020) | `CTO_ANCP_4201912000008390_2019` |
| Resolución | `Resolución 687 Distribucion de cargos` (año de la taxonomía) | `R_ANCP_687_2026` |
| Resolución sin la palabra | `119 del 06 de marzo del 2025 de Conformación…` | `R_ANCP_119_2025` |

- Año: taxonomía de año (circulares y resoluciones) o el del título
  (conceptos; en los radicados viejos, las cifras 2-5: `4`**`2019`**`12…`).
- Variantes del título de conceptos que hay que aceptar (535 de 7.921 no
  son `C-n de aaaa`): `C-999 DE`, `del`, `C–999` (raya), espacio duro,
  `C-999de2025 de 2025`, `C-999 de2025`, `CU- 007`, `506 de 2024` (sin
  `C-`), `C-087` sin año (año de `Fecha`).
- Número que no se puede leer → texto saneado, `title_unverified=True` y
  aviso (hoy: "Memoria justificativa", "Resolución que modifica la 270
  2021", las tres "Asignación de los Instrumentos de Agregación de
  Demanda… de 2017").
- Anexos: el principal es el botón "Descargar … completa"; los de
  "Anexos" van como `_A01`, `_A02`…
- `detalle` = título de WordPress completo (circulares y resoluciones) o el
  primer descriptor en negrilla del contenido (conceptos).
- `save_path = storage_path(_SOURCE, f_providencia, tipo, f"{title}(extension)")`.

## Casos raros del sitio

| Caso | Qué se hace |
|---|---|
| **`403 Forbidden` en cuatro carpetas** de `wp-content/uploads` del sitio principal (`2022/08`, `2023/08`, `2024/10`, `2025/03`): "Server unable to read htaccess file, denying access to be safe". Es un error de configuración del servidor, no un bloqueo anti-robots, y da lo mismo con `GET` que con `HEAD`. Afecta 127 de 158 resoluciones y 7 circulares (más 2 anexos). La relatoría no tiene el problema (33 carpetas probadas, todas `200`). | Se listan igual: la descarga queda fallida con su motivo y se reintenta en la próxima corrida completa. Se avisa una vez por sección con el conteo. Se propone avisar a la entidad (pregunta 2). |
| Circular `008 de 12 de enero de 2022` dos veces (ids 914 y 908) con PDF distintos | Dedup por (sección, número, año): se queda la primera y se avisa. |
| `Circular Externa No. 002 de 2023` enlaza `anexo1_circular_externa_002_2023_….pdf` como documento principal | Error de carga: se guarda tal cual y se documenta. |
| `COMUNICADO SOBRE LA CIRCULAR 002 – 2021` (id 935) en la lista de circulares | No es circular: se omite con aviso. |
| `Circular Interna No. 024 de 2021` | Pregunta 3 (propuesta: fuera; es interna). |
| `Circular conjunta No. 01 del 2023` cuyo resumen dice `CIRCULAR CONJUNTA 001 de 2013` | Manda el título. |
| `Circular 008 de 2025` en la taxonomía 2025 pero subida el 2026-03-02 | Año = taxonomía (2025); fecha sólo-año 2025-01-01. |
| Concepto repetido (12 títulos, p. ej. `CU-180 de 2022` ids 51838 y 53390; `C-037 de 2024`) | Dedup por (prefijo, número, año) sobre el listado completo; se queda el de `id` menor y se avisa. |
| Concepto sin archivo (3 entradas) | Se omite con aviso. |
| Concepto con varias versiones subidas (315) | Se toma sólo el enlace de la página de detalle. Si la Agencia sube una versión nueva con otro nombre de archivo, entra como documento nuevo sólo en una corrida completa (la `date` de WordPress no cambia). Se documenta. |
| Resolución 469 de 2025 dos veces (ids 22703 y 22082) y "Anexo de la Resolución 040 de 2021" como entrada aparte | Dedup por número y año + aviso; la entrada "Anexo de la Resolución N" se pega como `_A01` de esa resolución si existe en el listado; si no, título sin verificar. |

## Volumen esperado (desde 2015)

| Sección | 2015 | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | Total |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Circulares (entradas) | 4 | 0 | 5 | 0 | 2 | 5 | 6 | 9 | 8 | 6 | 8 | 3 | 56 |
| Conceptos (año del título) | — | — | — | — | 327 | 806 | 742 | 971 | 459 | 1.053 | 1.875 | 1.687 | 7.921 |
| Resoluciones (entradas) | 5 | 4 | 11 | 2 | 6 | 12 | 20 | 20 | 27 | 22 | 21 | 7 | 157 (+1 sin año) |
| Resoluciones descargables hoy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 5 | 18 | 7 | 30-31 |

- Conceptos 2023 (459) parece incompleto frente a 2022 y 2024; es lo que
  hay en la relatoría.
- Ritmo actual de conceptos: 130-230 por mes (≈ 7 por día hábil).
- Tamaño: conceptos DOCX con mediana ≈ 0,4 MB (12 muestras: 0,1-1,3 MB),
  ≈ 3 GB en total; circulares y resoluciones 0,2-0,6 MB.
- **Carga completa:** 80 páginas REST + **7.921 páginas de detalle** de la
  relatoría + ~215 del sitio principal + ~8.100 descargas. A 1 petición por
  segundo (por el WAF), **unas 4-5 horas**. Corrida diaria: < 25 peticiones.

## Fuera de alcance (v1)

- **Relatoría — Providencias del Consejo de Estado** (3.206): las trae
  SAMAI.
- **Relatoría — Laudos** (59): laudos arbitrales de cámaras de comercio;
  se cruzan con las familias `cc_*`.
- **Relatoría — Normativa** (250): leyes y decretos de terceros concordados.
- **Manuales y guías** (tipo `manual`, 219 entradas; 154 "Manuales y
  Guías"): son instrumentos, no actos; algunos son obligatorios por el
  Decreto 1082 de 2015 (pregunta 8).
- **Documentos tipo** (`/documentos-tipo/vigentes/` y repositorio): otro
  sistema; los actos que los adoptan son resoluciones que ya están en
  Transparencia.
- **Consultas y derechos de petición** (tipo `consultas-y-derechos`, 754):
  avisos de respuesta a radicados de ciudadanos, no doctrina.
- Resto de Transparencia (decretos, acuerdos, circulares internas,
  informes, planes), Boletines, comunicados, SECOP/TVEC.
- Antes de 2015: 16 circulares (2013-2014) y 15 resoluciones (2011-2013).

## Integración

**Archivos nuevos:** `core/scrapers/families/colombia_compra.py`
(`@register_family("colombia_compra")`),
`tests/families/test_colombia_compra.py`.

**Archivos que se tocan:** `core/scrapers/families/__init__.py`,
`core/seed.py` (`_SOURCE = "Agencia Nacional de Contratación Pública – Colombia Compra Eficiente"`,
`family_params={}`), `tests/test_seed.py` (conteos), ficha en
`docs/guia-despliegue-sistemas.md`.

- Sigla `ANCP`: ya aparece en archivos reales del almacenamiento
  (`CIRCULAR/ANCP/2023/C_ANCP-DAFP_0001_2023.pdf`, caso del reorganizador en
  `core/reorganize.py` y `tests/test_core_reorganize.py`). No hay otra sigla
  para la entidad en `core/naming.py`.
- `filters_by_publication_date` es un atributo de la familia, pero aquí
  sólo los conceptos filtran por publicación. Se propone `True` para la
  familia: en circulares y resoluciones `f_public = f_providencia`, así que
  da igual.
- `scheduled_min_lookback_days = 60` (lo necesitan circulares y
  resoluciones; en conceptos sólo agrega ~400 páginas de detalle a la
  corrida diaria). **Alternativa:** dejarlo en `None` y que el scraper amplíe
  la ventana por dentro sólo en circulares y resoluciones (pregunta 9).
- Una sola `requests.Session()` con `User-Agent` de navegador; pausa
  0,5-1 s entre peticiones a la relatoría.
- `alerta_margen_dias`: no hace falta para la fuente (los conceptos salen
  casi a diario).

Sin migración Alembic. En producción: `python -m core.seed` una vez.

## Pruebas

`tests/families/test_colombia_compra.py`, con `responses` y JSON/HTML reales
de los dos hosts:

1. Número → título: cada fila de la tabla de nombres, las variantes raras de
   conceptos (`C–`, `DE`, `del`, espacio duro, `de2025 de 2025`, `506 de
   2024`, `C-087` sin año), radicado viejo de 16 cifras, `CU`, letra `A`.
2. Fecha: título con fecha (`de 11 de febrero de 2015`, `de fecha 20 de
   diciembre 2024`, `del 7-04-2026`), fecha de entrada válida, fecha de
   carga masiva → sólo-año, año distinto → sólo-año; `Fecha` de la
   relatoría `dd/mm/aaaa`.
3. Detalle: circular con anexo (16247), sin anexos (28061), resolución,
   concepto (68009) → enlaces y `_A01`.
4. Conceptos: `after=fini` en la petición, paginación con `X-WP-TotalPages`,
   `f_public` = `date`, carpeta por `Fecha`; concepto sin archivo → aviso.
5. Casos raros: comunicado omitido, `008 de 2022` repetida, conceptos
   repetidos, "Anexo de la Resolución 040".
6. `stop_event`, `limit`, una sección que falla (aviso y sigue), piso 2015,
   `doc_id_uses_publication_date is False`.

## Preguntas para el usuario / administrador

1. **Secciones:** ¿circulares + conceptos + resoluciones (propuesto), o
   sólo circulares + conceptos? Los conceptos son el grueso (7.921) y lo
   más útil; las resoluciones de Transparencia son de funcionamiento
   interno.
2. **Resoluciones con `403`:** 127 de 158 no se pueden bajar hoy por un
   error del servidor de la Agencia. ¿Se incluyen igual (quedan como
   fallidas y se reintentan) o se dejan fuera hasta que la entidad lo
   corrija? ¿Alguien avisa a la Agencia (mesa de servicio)?
3. **Circular interna 024 de 2021** y el comunicado sobre la circular 002:
   ¿fuera (propuesto)?
4. **Fechas sólo-año:** 23 circulares y 129 resoluciones no traen fecha
   fiable en el sitio. ¿1 de enero del año (propuesto, como Supertransporte)
   o leer la fecha del PDF al descargarlo (`resolve_unverified_document`,
   más trabajo y PDF escaneados)?
5. **Conceptos — fechas:** ¿`f_public` = fecha de entrada en la relatoría
   y carpeta por fecha de expedición (propuesto)? Con esto los 4.200
   conceptos viejos muestran "publicado 10-05-2024", que es cierto para la
   relatoría pero no para el concepto.
6. **Circular Única Externa** (sin número): ¿`C_ANCP_UNICA_2023`? Hay que
   ver si la entidad sube versiones nuevas con el mismo título.
7. **Conceptos de unificación (`CU-`):** ¿`CTO_ANCP_CU308_2026`
   (propuesto, conserva la distinción) o un prefijo propio? ¿Y la circular
   conjunta como `CJ_ANCP` (propuesto, como Contraloría y Supersolidaria) o
   `C_ANCP`?
8. **Manuales y guías** (154): ¿se suman en una v2?
9. **Ventana de la corrida diaria:** ¿`scheduled_min_lookback_days = 60`
   para toda la familia (propuesto, ~400 páginas de detalle extra por día en
   la relatoría) o ventana ampliada por dentro sólo en circulares y
   resoluciones?
10. **Sigla `ANCP`:** ¿se aprueba? (Ya se usa en archivos guardados; la
    entidad firma como "ANCP-CCE".)
11. **Carga inicial** de ~4-5 horas por el ritmo de la relatoría: ¿se
    lanza de noche en producción, o por tramos de años?

## Plan de implementación (tras aprobación)

1. Prueba + número → título y lector de fechas (casos 1-2).
2. Prueba + lectura de páginas de detalle y anexos (caso 3).
3. Prueba + conceptos por REST con `after` y detalle (caso 4).
4. Prueba + circulares y resoluciones con listado completo y casos raros
   (caso 5).
5. Prueba + `scrap()` completo (caso 6); import, seed y `tests/test_seed.py`.
6. Corrida real local desde 2015 y segunda corrida sin descargas nuevas.
7. Ficha en `docs/guia-despliegue-sistemas.md`.
