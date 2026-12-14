# Fuente Ministerio de Ciencia, Tecnología e Innovación (Minciencias): diseño

**Fecha:** 2026-12-14
**Entidad:** Ministerio de Ciencia, Tecnología e Innovación (`minciencias`, sigla propuesta `MINCIENCIAS`)
**Estado:** pendiente de aprobación del administrador. No hay código: este
documento es sólo el diseño (paso 3 de `docs/guia-integracion-fuentes.md`).

> El enlace que dio el usuario
> (`https://minciencias.gov.co/quienes_somos/normatividad/resoluciones_ministerio`)
> es **uno de cuatro listados** de la misma vista de Drupal (`normatividad`)
> sobre un único tipo de contenido (`reglamentacion`). La portada
> `https://minciencias.gov.co/normatividad` (menú de Transparencia 2.1-2.3)
> enlaza a:
>
> | Listado | Display | Qué trae | Filas | Desde 2015 |
> |---|---|---|---|---|
> | `/quienes_somos/normatividad/resoluciones_ministerio` ("Resoluciones del Ministerio") | `page_4` | sólo `Tipo de Norma = Resolución` | 552 (56 págs.) | 353 |
> | `/quienes_somos/normatividad/normatividad_list_internas` ("Normas internas") | `page_2` | Resolución, Circular, Acuerdo, Acta | 479 (48 págs.) | 217 |
> | `/quienes_somos/normatividad/normatividad_list_generales` ("Normas generales Colciencias") | `page_1` | Resolución, Decreto, Ley, Sentencia, Conpes, Acta, Acuerdo, Constitución | 180 (18 págs.) | 104 |
> | `/quienes_somos/normatividad/normatividad_generales_minciencias` ("Normas generales Minciencias", sólo en el menú lateral) | `page_3` | Resolución, 1 Decreto | 46 (5 págs.) | 46 |
>
> Los cuatro se solapan mucho (un nodo puede estar en varias "Categorías"):
> **725 nodos distintos** en total, **387 desde 2015**. Todas las
> resoluciones desde 2015 de los demás listados están también en
> "Resoluciones del Ministerio", **salvo 7 que el sitio cargó con tipo
> "Acta"** (son resoluciones, ver Casos raros). Circulares y acuerdos **sólo**
> están en "Normas internas".
>
> Las demás entradas del menú no son listados de actos propios: "Leyes" →
> SUIN-Juriscol; "Decreto Único Reglamentario" → texto y un inventario
> `.xlsx`; "Normativa aplicable" (`/quienes_somos/normatividad/marcolegal`) →
> 16 decretos del Gobierno nacional (la mitad enlazan a SUIN);
> "Conceptualización jurídica y técnica" → **vista vacía** (0 filas);
> "Sistema de búsquedas de normas, propio de la entidad"
> (`buscador.minciencias.gov.co`) → buscador React sobre Elasticsearch
> **congelado en 2022** (782 registros, 0 de 2023 en adelante); proyectos
> normativos y agenda regulatoria son borradores.

## Objetivo

Familia de scraper nueva `minciencias`, desde **2015**. Propuesta de alcance
(pregunta 1): los actos que expide la propia entidad (Minciencias y, antes de
2020, Colciencias, a la que sucedió).

| Sección | De dónde sale | tipo | título | Nodos desde 2015 |
|---|---|---|---|---|
| Resoluciones | `resoluciones_ministerio` (todo) + filas con tipo "Acta" de `normatividad_list_internas` y `normatividad_list_generales` | `Resolución` | `R_MINCIENCIAS_{número}_{año}` | 352 + 7 = 359 (≈ 352 tras quitar duplicados) |
| Circulares | `normatividad_list_internas`, tipo "Circular" (+ 1 circular de 2023 cargada como Resolución) | `Circular` | `C_MINCIENCIAS_{número}_{año}` | 17 + 1 = 18 (la última "Circular" es de 2018) |
| Acuerdos del Consejo Nacional de Beneficios Tributarios | `normatividad_list_internas`, tipo "Acuerdo" | `Acuerdo` | `A_MINCIENCIAS_{número}_{año}` | 3 (2016-2017), pregunta 3 |

Propuestos **fuera** (pregunta 2):

| Qué | Desde 2015 | Por qué |
|---|---|---|
| Decretos (`normatividad_list_generales` y `marcolegal`) | 6 + 11 | Son del Gobierno nacional (estructura, consejos, beneficios tributarios), no actos del Ministerio. Mismo criterio que ANSV/DPS. Si se traen, usarían el código común `D…` de `core/naming.py`. |
| Ley 1838 de 2017 | 1 | Ley del Congreso. |
| "Proyecto de decreto" (2019) | 1 | Borrador. |
| Sentencias, Conpes, Constitución | 0 | Todos anteriores a 2015. |
| Conceptos | 0 | "Conceptualización jurídica y técnica" está vacía; no hay otra página de conceptos. |
| Buscador `buscador.minciencias.gov.co` | — | Sin datos desde 2022; además su API (puerto 4000) tiene la cadena TLS incompleta. |

Familia **con anexos** (`_A01`, `_A02`…) cuando la fila trae varios archivos;
sin actuaciones, sin `family_params`.

## Construcción del sitio

- **Drupal 7** (`X-Generator: Drupal 7`, perfil `openoutreach`) detrás de
  nginx, con caché de página (`X-Drupal-Cache: HIT`). Drupal 7 está fuera de
  soporte desde enero de 2025: es probable una migración del sitio que
  rompa el scraper (riesgo, no bloqueo).
- **Sin WAF visible, sin captcha, sin desafío de JavaScript.** El servidor
  pone una cookie `cookiesession1` (cookie de persistencia de un balanceador
  Fortinet); no hace falta reenviarla y en ~170 peticiones de esta
  investigación (con 10 s entre una y otra) nunca hubo un bloqueo ni una
  respuesta distinta de `200`.
- **`robots.txt`**: el de Drupal 7 por defecto, **con `Crawl-delay: 10`**.
  Las rutas que se usan (`/quienes_somos/…`, `/normatividad/…`,
  `/sites/default/files/…`) no están prohibidas (pregunta 8).
- **TLS válido** en `minciencias.gov.co` y `www.minciencias.gov.co`:
  `*.minciencias.gov.co` de Sectigo (OV R36) con la cadena completa
  (`Verify return code: 0`). **No hace falta `verify=False`.** (Sólo
  `buscador.minciencias.gov.co:4000` entrega el certificado sin el
  intermedio; no se usa.)
- **No hay API.** Drupal 7 no trae JSON:API; `rss.xml` es el de portada
  (noticias). Se lee la vista HTML.
- **Listado**: tabla con columnas *Año* (`views-field-field-reglamentacion-ano`),
  *Tema* (epígrafe, con enlace al nodo `/normatividad/<alias>` o `/node/N`),
  *Tipo de Norma* y *Documentación* (uno o varios
  `<span class="file"><a href=… type="application/pdf; length=N">texto</a>`).
  **10 filas por página**, `?page=N` (desde 0); `items_per_page` no se
  respeta. **Orden por año descendente** en los cuatro listados (0
  inversiones en las 1.257 filas leídas); dentro del año, más o menos por
  número descendente. Por eso una corrida puede **parar** al llegar a una
  fila de un año anterior al que necesita.
- **Página del nodo** (`/normatividad/<alias>`): repite número
  (`field-numero`, entero sin ceros), año, epígrafe, categorías, tipo y la
  tabla de adjuntos con "Última fecha de actualización" (fecha y hora del
  archivo en Drupal). **No tiene fecha de expedición.** No se propone leerla
  (ver Fechas).
- **Archivos**: todos en `https://minciencias.gov.co/sites/default/files/…`
  (casi todos en `upload/reglamentacion/`), servidos estáticos por nginx.
  `HEAD` responde `200` sin redirecciones, con `Content-Length`, `ETag` y
  `Last-Modified`: la revisión de republicación por tamaño sirve
  (`checks_for_republication = True`, por defecto). Desde 2015: **401
  archivos, todos PDF**, ≈ 612 MB (el mayor 18,3 MB). Hay anexos `.xlsx` en
  el alcance (Resolución 0097 de 2022); todos permitidos por
  `core/verificacion_archivos.py`.
- Los PDF son **mayoritariamente escaneados** (3 de 4 muestras sin capa de
  texto: productor "Eastman Kodak"/"Foxit PhantomPDF Printer"), así que no
  se puede sacar la fecha de expedición del PDF sin OCR.
- **Familia modelo:** `mincit` / `minvivienda` (HTML de listado por tipo con
  código de título por letra) y, para la fecha, `ins` (fecha de carga como
  `f_public`). Cada listado se recorre con una sola `requests.Session()` y
  `User-Agent` de navegador.

## Fechas y filtro

El sitio **sólo da el año** del acto. La única fecha completa disponible sin
abrir el PDF es la del archivo en Drupal, que el servidor entrega como
`Last-Modified` (es la misma "Última fecha de actualización" de la página del
nodo: Resolución 1027 de 2026 → nodo "02/11/2026 - 11:05pm" = `Last-Modified:
Tue, 03 Nov 2026 04:05:39 GMT`).

Muestra de `Last-Modified` (dos archivos por año, 2015-2026): **siempre del
mismo año del acto o de enero del siguiente** (Resolución 3329 de 2021 →
2022-01-03; Resolución 2125 de 2024 → 2025-01-29). En las dos muestras con
fecha legible, la carga fue el mismo día o al día siguiente de la expedición
(0731 de 2026: expedida y cargada el 05-08-2026; 1528 de 2025: PDF generado
el 04-12, cargado el 05-12). No hay cargas masivas de migración.

Propuesta (pregunta 4), siguiendo el precedente de `ins`:

- **`f_public` = `Last-Modified` del PDF, pasado a hora de Bogotá**
  (`America/Bogota`). Se obtiene con un `HEAD` por documento candidato.
- **`f_providencia = None`**: no se inventa una fecha de expedición.
- **`filters_by_publication_date = True`**: la ventana `fini`/`ffin` se
  compara con `f_public`. **Piso por año del acto ≥ 2015** (columna *Año* /
  año del texto, ver Número).
- **Candidatos**: filas cuyo año del acto esté entre `fini.year − 1` y
  `ffin.year` (el `− 1` cubre lo expedido en diciembre y cargado en enero).
  Como el listado va por año descendente, se para al ver un año menor. Sólo
  a los candidatos se les hace el `HEAD`.
- `save_path`: carpeta por **año del acto**
  (`storage_path(_SOURCE, f"{año}-01-01", tipo, …)`), como `ins`, para que
  una resolución de diciembre cargada en enero no cambie de carpeta.
- **Identidad:** `doc_id_uses_publication_date = False` (`doc_id` = sólo el
  enlace). Si el Ministerio reemplaza un PDF con el mismo nombre,
  `Last-Modified` cambia; con la fecha dentro del `doc_id` el mismo archivo
  se volvería a bajar como documento nuevo. La revisión de republicación por
  tamaño se encarga del reemplazo.
- **Límite conocido:** un acto de un año viejo que se cargue hoy (p. ej. una
  resolución de 2022 subida en 2026) **no** lo ve la corrida diaria, porque
  su año queda fuera de los candidatos. En la muestra no ocurre; una corrida
  manual completa de vez en cuando lo recoge.
- `scheduled_min_lookback_days`: no hace falta (la ventana por fecha de
  carga no se mueve); se deja `None`. `alerta_margen_dias = 120`
  tentativo: en 2026 hay 16 resoluciones publicadas en 11 meses y el sitio
  carga a rachas. Se ajusta tras la corrida real.

**Alternativa sin `HEAD`** (pregunta 4): `f_public = "{año}-01-01"` y
filtro por año, como hace `minagricultura` cuando sólo hay año. Es más
barata pero todas las fechas quedan en 1 de enero y la corrida diaria
devolvería todo el año en curso cada día (el worker no lo vuelve a bajar,
pero sí lo vuelve a revisar).

## Número y nombre canónico

- **Sigla `MINCIENCIAS`** (pregunta 5): es el nombre corto que usa la
  entidad en todo su sitio y en sus actos. Alternativa `MCTI` (estilo
  `MCIT`, `MVCT`), pero se confunde con la `MCIT` de MinCIT. Ninguna de las
  dos existe hoy en el repositorio.
- **Colciencias (2015-2019)** (pregunta 6): hasta diciembre de 2019 los
  actos los expidió el Departamento Administrativo Colciencias (Ley 1951 de
  2019 lo convirtió en Ministerio). Propuesta: la misma sigla para todo,
  porque es la misma entidad sucesora y el sitio los mezcla en los mismos
  listados.
- **Número = el del texto del enlace del archivo, tal cual** (regla del
  administrador del 2026-11-26: sin quitar ni poner ceros). Formatos vistos
  (desde 2015): "Resolución 0828 de 2026" (186 de 4 cifras, 81 de 3),
  "Resolución 1027 2026", "Resolución 0429 - 2025", "Resolucion N° 0429-2025",
  "Resolución No. 1528 de 2025", "RESOLUCION No. 0000", "Resolución 705-1 de
  2015", "Circular 13 de 2015", "Circular interna 0014 de 2017", "Acuerdo 18
  de 2017". Ejemplos: `R_MINCIENCIAS_0828_2026`, `R_MINCIENCIAS_715_2016`,
  `R_MINCIENCIAS_705-1_2015`, `C_MINCIENCIAS_13_2015`,
  `A_MINCIENCIAS_18_2017`. Para **comparar** (dedup) se usa el valor
  numérico.
- **Respaldo y control cruzado**: el número también está en el alias del
  nodo (`/normatividad/resolucion-0828-2026`) y en el nombre del archivo
  (`resolucion_0828-2026.pdf`). Regla: si el texto no trae número (3 filas
  cuyo texto es el nombre del archivo, p. ej. `resolucion_0154-2023.pdf`),
  se toma del archivo y luego del alias. Si el texto discrepa de **alias y
  archivo a la vez**, manda lo que dicen alias y archivo y se avisa (caso
  real: texto "Resolución 2386 de 2021" en el nodo `resolucion-2836-2021`
  con archivo `resolucion_2836-2021.pdf`, que es otra resolución distinta de
  la 2386 real). Si sólo uno de los tres discrepa, manda la mayoría (archivo
  `resolucion7156-2016-normas.pdf` en la Resolución 715 de 2016 → `715`).
  Si no hay número en ninguno, texto saneado con `title_unverified=True` y
  aviso.
- **Año** = el del texto del enlace si es un año válido (`19xx`/`20xx`); si
  no, la columna *Año*. Casos: nodo `resolucion-0123-2022` con *Año* 2021 y
  texto/archivo 2022 → 2022 (es el Plan de Capacitación 2022, cargado el
  17-02-2022); "Resolución 1738 de 20018" → año de la columna (2018);
  archivo `resolucion_0006-2019.pdf` para la "Resolución N° 0006 de 2020" →
  2020 (texto y alias).
- **Circulares**: todas son internas (Colciencias, 2015-2018; "Comunicación
  interna 11", "Comunicación Interna No. 06" van cargadas como Circular).
  Se nombran `C_…` (pregunta 7). El nodo `circular-interna-ndeg-01-2023`
  ("No. 0001-2023 Autorización actualización de la Tabla de Honorarios")
  está cargado como **Resolución** pero su alias dice circular interna:
  propuesta, `C_MINCIENCIAS_0001_2023`, tipo `Circular` (por el alias).
- **Anexos:** si la fila trae varios archivos, el primero es el documento y
  los demás `_A01`, `_A02`… Casos: Resolución 0036 de 2017 (1 + 9 PDF de
  proyectos de oferta), 0097 de 2022 (PDF + `.xlsx`), 0661 de 2024, 1473 de
  2016, 0172 de 2017 (su segundo archivo es la Comunicación Interna 06 de
  2018, que también existe como nodo propio).
- `detalle` = epígrafe (columna *Tema*).
- `link = {"url": <href absoluto del archivo>, "method": "GET"}`.
- `save_path = storage_path(_SOURCE, f"{año}-01-01", tipo, f"{title}(extension)")`.

## Casos raros del sitio

| Caso | Qué se hace |
|---|---|
| 7 resoluciones cargadas con tipo **"Acta"** (741 y 678 de 2015, 1100 y 1118 de 2019, 0189 de 2020, 0552 de 2022, 0893 de 2024), sólo en "Normas internas"/"Normas generales" | Se leen esos dos listados además del de resoluciones y se toman como `Resolución` por el texto del enlace. |
| Mismo nodo en varios listados (388 de "internas" también en "resoluciones") | Se unen por alias del nodo; el worker también deduplica por enlace. |
| Mismo número y año dos veces con el **mismo archivo** (0828 de 2026, 0008 de 2019: nodos `…` y `…-0`) | Dedup por enlace, en silencio. |
| Mismo número y año con **archivos distintos** (1528 de 2025 en dos nodos con epígrafes casi iguales; 0811 de 2017; 1244 de 2016, uno para servidores en provisionalidad y otro para nombrados) | Dedup por (prefijo, valor numérico, año): se queda el de `Last-Modified` más antiguo y se avisa con los dos enlaces (pregunta 9). No se "arregla". |
| "Resolución 705 de 2015" y "Resolución 705-1 de 2015" | Son números distintos para el sitio: `705` y `705-1`, dos documentos. |
| Número del texto ≠ alias y archivo (2386/2836 de 2021) | Ver Número: mandan alias y archivo, con aviso. |
| Año de la columna ≠ texto (0123 de 2022 con *Año* 2021) | Manda el texto. |
| Texto del enlace = nombre del archivo (3 casos) | Número y año del nombre del archivo. |
| Fila sin archivo | Hoy ninguna desde 2015; si aparece, se omite con aviso. |

## Volumen esperado (año del acto)

| Sección | 2015 | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | Total |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Resoluciones ("Resoluciones del Ministerio") | 55 | 47 | 33 | 25 | 18 | 32 | 37 | 27 | 17 | 18 | 27 | 16 | 352 |
| Resoluciones cargadas como "Acta" | 2 | 0 | 0 | 0 | 2 | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 7 |
| Circulares | 12 | 0 | 3 | 2 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 18 |
| Acuerdos (CNBT) | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 |
| *Decretos (fuera)* | 0 | 1 | 3 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 |

**Lo publicado es una selección pequeña** de lo que expide el Ministerio: la
numeración llega a 1528 (2025), 2125 (2024) o 3329 (2021), pero el sitio
tiene 16-55 resoluciones por año. Son las de interés general o interno
(delegaciones, comités, reglamentos, manual de funciones, condonaciones,
política de daño antijurídico). No hay otro listado más completo en el
sitio; se documenta en la ficha.

Tras dedup quedan ≈ 375 documentos (+ anexos), **≈ 0,6 GB**.

**Costo de la corrida**, con 10 s entre peticiones (pregunta 8):

- Completa (2015 → hoy): ~36 páginas de "Resoluciones del Ministerio" +
  ~22 de "Normas internas" + ~11 de "Normas generales" + ~380 `HEAD` ≈ 450
  peticiones ≈ **75 min**, más las descargas.
- Diaria: año en curso y anterior, ~5 + 2 + 2 páginas y ~45 `HEAD` ≈
  **9 min**; 0-2 archivos nuevos.

## Fuera de alcance (v1)

- Decretos, leyes, proyectos de decreto, sentencias, Conpes, Constitución
  (tabla de Objetivo).
- Antes de 2015.
- La página de cada nodo (repite lo del listado; sin fecha de expedición).
- Fecha de expedición leída del PDF (casi todos escaneados; haría falta
  OCR).
- El buscador `buscador.minciencias.gov.co` (congelado en 2022), el
  inventario normativo `.xlsx`, la agenda regulatoria, los proyectos de
  normas para comentarios, "Políticas, lineamientos y manuales" y las
  convocatorias.
- Actos del Fondo Francisco José de Caldas y del OCAD/SGR de CTeI: no están
  en estos listados.

## Integración

**Archivos nuevos:** `core/scrapers/families/minciencias.py`
(`@register_family("minciencias")`), `tests/families/test_minciencias.py`.

**Archivos que se tocan:** `core/scrapers/families/__init__.py`,
`core/seed.py` (`_SOURCE = "Ministerio de Ciencia, Tecnología e Innovación"`,
`family_params={}`), `tests/test_seed.py` (conteos), ficha en
`docs/guia-despliegue-sistemas.md`.

Sin cambios fuera de la familia, sin migración, sin `verify=False`. En
producción: `python -m core.seed` una vez.

## Pruebas

`tests/families/test_minciencias.py`, con `responses` y HTML real de los
tres listados:

1. Lectura de filas: año, epígrafe, alias, tipo, archivos (`href`, texto,
   `length`); paginación `?page=N` y parada al ver un año menor que el
   necesario.
2. Unión de listados por alias; filas "Acta" → `Resolución`; filas
   "Decreto"/"Ley"/"Proyecto" descartadas.
3. Número y año: todas las variantes del texto ("0828 de 2026",
   "N° 0429-2025", "No. 1528 de 2025", "0968 2025", "705-1 de 2015"); texto =
   nombre de archivo; texto ≠ alias y archivo (2386/2836) → alias + aviso;
   año "20018" → columna; *Año* 2021 vs texto 2022 → 2022.
4. Circular interna 2023 cargada como Resolución → `C_MINCIENCIAS_0001_2023`.
5. `HEAD` → `Last-Modified` en hora de Bogotá (`Tue, 03 Nov 2026 04:05:39
   GMT` → `2026-11-02`); filtro por `f_public`; piso por año del acto;
   candidatos `fini.year − 1`.
6. Anexos `_A01`…; dedup por (prefijo, número, año) con aviso; mismo enlace
   en silencio.
7. `filters_by_publication_date is True`,
   `doc_id_uses_publication_date is False`, `alerta_margen_dias`.
8. `stop_event`, `limit`, un listado que falla (aviso y sigue), `HEAD` que
   falla (aviso, documento omitido), pausa entre peticiones (simulada).

## Preguntas para el usuario / administrador

1. **Secciones:** ¿Resoluciones y Circulares (propuesto), más Acuerdos según
   la pregunta 3? El enlace del usuario sólo cubre resoluciones; las
   circulares (18, casi todas de 2015) están en "Normas internas".
2. **Decretos y leyes** (6 decretos de 2016-2019 en "Normas generales", 11
   en "Normativa aplicable", Ley 1838 de 2017): ¿fuera (propuesto, son del
   Gobierno nacional y del Congreso) o se traen con el código común
   `D…`/`L…` como hacen `mincit`, `minvivienda` y `mindeporte`?
3. **Acuerdos del Consejo Nacional de Beneficios Tributarios** (3, de
   2016-2017; Colciencias ejercía la secretaría técnica): ¿se traen como
   `A_MINCIENCIAS_…` (propuesto) o se dejan fuera por ser de un consejo y no
   del Ministerio?
4. **Fecha:** el sitio sólo da el año. ¿`f_public` = fecha de carga del PDF
   (`Last-Modified`, un `HEAD` por documento; propuesto, como `ins`) o
   `"{año}-01-01"` sin `HEAD` (como `minagricultura` cuando sólo hay año)?
5. **Sigla:** ¿`MINCIENCIAS` (propuesto) o `MCTI`?
6. **Actos de Colciencias (2015-2019):** ¿misma sigla `MINCIENCIAS`
   (propuesto) o `COLCIENCIAS` para los anteriores a 2020?
7. **Circulares internas y "Comunicaciones internas"** (todas de
   Colciencias, de trámite interno: horarios, turnos, contratación): ¿se
   traen (propuesto) como `C_MINCIENCIAS_…`?
8. **Ritmo:** `robots.txt` pide `Crawl-delay: 10`. ¿Se respeta en listados y
   `HEAD` (propuesto; la corrida completa tarda ~75 min y la diaria ~9) y
   también en la primera descarga completa (~375 archivos, ~1 h más; hoy el
   descargador no espera entre archivos)?
9. **Mismo número con archivos distintos** (1528/2025, 0811/2017,
   1244/2016): ¿se queda el primero y se avisa (propuesto), o se guardan los
   dos con el segundo como anexo `_A01`?
10. **Cobertura parcial:** el sitio publica sólo 16-55 resoluciones por año
    de las más de mil que expide el Ministerio. ¿Se acepta la fuente con esa
    cobertura (se dice en la ficha) o se busca otra vía (p. ej. Diario
    Oficial) antes de aprobarla?
