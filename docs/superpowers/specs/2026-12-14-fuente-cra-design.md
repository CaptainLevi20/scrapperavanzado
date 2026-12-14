# Fuente Comisión de Regulación de Agua Potable y Saneamiento Básico (CRA) — diseño

**Fecha:** 2026-12-14
**Entidad:** Comisión de Regulación de Agua Potable y Saneamiento Básico
(`cra`, sigla propuesta `CRA`; ver pregunta 1 por el choque con la
Corporación Autónoma Regional del Atlántico)
**Estado:** pendiente de aprobación del administrador. No hay código: este
documento es sólo el diseño (paso 3 de `docs/guia-integracion-fuentes.md`).

> El usuario sólo dio la portada (`https://www.cra.gov.co/`). El sitio
> principal (Drupal 9) **no tiene listados vivos de normatividad**: el menú
> "Normatividad" (Resoluciones, Circulares, "Gestor normativo") enlaza a un
> sitio aparte, el **Gestor Normativo de la CRA** en
> `https://normas.cra.gov.co/gestor/`, que mantiene Avance Jurídico (el
> mismo proveedor de los normogramas de CREG, DIAN, Cancillería). Es HTML
> estático en IIS: un listado por año por sección, una página `.htm` por
> documento y un PDF generado por documento. Esa es la base de esta fuente.
> El listado viejo de Drupal ("Normatividad de la Entidad o Autoridad",
> `/seccion/transparencia/normatividad/normatividad-entidad-autoridad`,
> más de 40 páginas de 10) está **congelado desde noviembre de 2022** (ver Fuera
> de alcance).

## Objetivo

Familia de scraper nueva `cra`, desde **2015** (fecha de expedición).
Propuesta de alcance: lo que expide la propia CRA y publica en su gestor.

| Sección | Listado (en `https://normas.cra.gov.co/gestor/`) | tipo | título | Documentos desde 2015 |
|---|---|---|---|---|
| Resoluciones (regulación general y de la UAE) | `m0_todas_resoluciones_por_orden_cronologico_{AAAA}.html` | `Resolución` | `R_CRA_{número}_{año}` (serie UAE: pregunta 2) | 186 |
| Resoluciones administrativas de carácter general (UAE) | 6 páginas `m1…r_cra_comision_regulacion_agua_potable_saneamiento_basico.html` (Delegaciones, Gestión contable y financiera, Bienes y servicios, Gestión documental, Talento humano, Relacionamiento con el ciudadano) | `Resolución` | igual que arriba | 39 más (1 ya está en el cronológico) |
| Circulares | `m0_circulares_seleccionadas_emitidas_por_cra.html` (+ las dos listas de conjuntas, que repiten) | `Circular` / `Circular conjunta` | `C_CRA_{número}_{año}` / `CJ_CRA_{número}_{año}` | 13 entradas, 12 archivos (la última es de 2024) |
| Conceptos jurídicos de la CRA | `m0_conceptos_juridicos_seleccionados_emitidos_por_cra_{AAAA}.html` | `Concepto` | `CTO_CRA_{número}_{año}` | **3.961** |

En total **≈ 4.190 documentos** desde 2015, el 95 % conceptos.

**Resoluciones particulares** (las que la CRA expide a un prestador
concreto: modificación de fórmulas tarifarias, verificación de motivos de
áreas de servicio exclusivo, liquidación de la contribución especial,
etc.): **no hay un listado público**. El gestor trae sólo algunas de la
serie UAE (suspensiones de actuaciones, delegaciones, reglamentos
internos); el resto sólo aparece en "Notificaciones" del sitio Drupal como
avisos (un PDF de notificación con el acto adjunto, por prestador). Ver
Fuera de alcance y pregunta 3.

Familia **sin anexos** (el gestor publica un PDF por documento), sin
actuaciones, sin `family_params`.

## Construcción del sitio

### `www.cra.gov.co` (sólo como puerta de entrada; no se usa)

- **Drupal 9** (Apache 2.4.56, PHP 8.2). Pone una cookie `cookiesession1`
  (de balanceador; no es un desafío): las peticiones con `requests` pasan
  sin cookies previas, sin captcha ni JavaScript.
- `robots.txt` = el de Drupal por defecto.
- **TLS roto**: el servidor no envía el intermedio (`GlobalSign GCC R3 EV
  TLS CA 2025`); `Verify return code: 21`. Se completa con el intermedio del
  AIA (`http://secure.globalsign.com/cacert/gsgccr3evtlsca2025.crt`) y
  verifica bien. Además el certificado **vence el 2026-12-28**. Como esta
  fuente no usa `www`, no hace falta `verify=False`; si algún día se usa
  (pregunta 8), se haría sólo para ese host.
- Sin JSON:API (`/jsonapi` → 404).

### `normas.cra.gov.co` (el que se usa)

- **IIS 10 / ASP.NET**, contenido estático. Sin cookies, sin WAF, sin
  captcha. `robots.txt` no existe (404), así que no prohíbe nada.
- **TLS válido** (Let's Encrypt `YR2`, cadena completa, `Verify return
  code: 0`).
- **Listados por año.** Cada sección es una página con un selector de año
  que, por JavaScript (`js/loadDocumentosYear_customSelect.js`), carga el
  fragmento `<página>_<AAAA>.html` (p. ej.
  `m0_todas_resoluciones_por_orden_cronologico_2025.html`). Se piden los
  fragmentos directo: **una petición por año y sección, sin paginación**.
  Excepciones: la lista de circulares y las seis páginas administrativas
  traen todos los años en una sola página (clase `integrado` o sin
  selector).
- Cada elemento del listado:

  ```html
  <div class="opcion-nueva">
    <a href="docs/resolucion_cra_1232_2026.htm" target="_blank">
      … <div class="id-documento">Resolución 1232 de 2026 CRA</div>
        <div class="descripcion-documento"><p>[Derogado] [(UAE)|(Conjunta CRA - SSPD)…] Por la cual …</p></div>
  ```

  Trae enlace, número, año y epígrafe (a veces con marca de estado
  `Derogado`/`Proyecto` y de serie `(UAE)`, `(Conjunta …)`), pero **no la
  fecha**.
- **Orden:** número descendente. En conceptos el número es el consecutivo
  del radicado, así que el orden es casi el cronológico (hay saltos porque
  conviven series de radicado `…0300…` y `…0120…`; p. ej. el 128491 es
  del 1 de septiembre y el 140191 del 7 de julio de 2026).
- **Página del documento** (`docs/<nombre>.htm`, 45-220 KB): el texto
  compilado por Avance Jurídico. Arranca con la cabecera del acto dentro de
  `<div class="panel-documento">`:
  `RESOLUCIÓN UAE - CRA 1232 DE 2026 (noviembre 20) Diario Oficial No. 53.699 …`
  o `CONCEPTO 20260300164721 DE 2026 (octubre 29) <Fuente: Archivo interno …>`.
  **De ahí sale la fecha.** El servidor acepta `Range`: con
  `Range: bytes=0-32767` (206, ~0,4 s) la cabecera ya viene (empieza hacia
  el byte 19.000).
- **PDF**: `docs/pdf/<nombre>.pdf` (lo que descarga el botón "Descargar"
  de la página, `js/docFunction.js`). `HEAD` → 200 `application/pdf` con
  `Content-Length`, `Last-Modified` y `ETag`. Lo genera Avance Jurídico
  (`wPDF`), termina en `%%EOF`, pasa `core/verificacion_archivos.py`. Es
  el **texto compilado con notas de vigencia**, no el PDF firmado original
  (pregunta 4). 16 de 16 PDF probados existen.
- Buscador del gestor (`normas.cra.gov.co/buscador/Buscar.ashx?texto=`):
  búsqueda de texto completo que devuelve JSON sin fecha. No sirve para
  listar por fechas; no se usa.
- **Novedades mensuales** (`actualizaciones_mensuales.html` →
  `boletin_novedades_1_a_30_noviembre_2026.html` →
  `boletín_de_1_a_30_de_noviembre_de_2026_conceptos_cra.html`): lo que se
  cargó cada mes, por emisor. Sirve para medir el retraso de carga (abajo) y
  es la alternativa barata de la pregunta 6.
- **No hay familia del proyecto sobre el gestor de Avance Jurídico.** El
  modelo más parecido es HTML simple por año (`supervigilancia`, `ica`);
  la lectura de una página por documento para sacar la fecha es como en
  `icbf`.

| Dato | De dónde |
|---|---|
| número | `id-documento` del listado (`Resolución 400 de 2026 CRA` → `400`); ver Número |
| año | `id-documento` (y el nombre del archivo `_AAAA.htm`) |
| fecha de expedición | cabecera de la página `.htm`: `(noviembre 20)`, `(23 octubre)`, `(Diciembre 29)` + el año de `DE AAAA` |
| serie (CRA / UAE-CRA) | cabecera: `RESOLUCIÓN CRA 1043`, `RESOLUCIÓN 972`, `RESOLUCIÓN UAE - CRA 400`, `UAE – CRA` (raya), `UAE-CRA`, `UAE CRA`, `UAE 133` |
| clase de circular | descripción: empieza por `(Conjunta …)` → conjunta |
| epígrafe | `descripcion-documento` sin las marcas de estado |
| archivo | `https://normas.cra.gov.co/gestor/docs/pdf/<nombre>.pdf` |

## Fechas y filtro

- `f_public = f_providencia =` fecha de la cabecera. El año se toma de
  `DE AAAA` en la misma cabecera y se compara con el del listado; si no
  coinciden o no hay fecha, se omite el documento con aviso.
- El filtro es **en el cliente**: se leen los listados de los años que toca
  el rango (`year(fini)`…`year(ffin)`, con piso 2015), y por cada candidato
  se pide la cabecera (`Range` de 32 KB). Como los listados vienen en orden
  descendente de número (≈ fecha), se recorre de arriba abajo y **se para
  tras 30 candidatos seguidos anteriores a `fini`** (margen por los saltos
  entre series de radicado).
- **Retraso de carga (conceptos)**, muestra de 10 conceptos de los
  boletines de octubre-diciembre de 2026: entre 13 y **275 días** desde la
  expedición (el concepto 24931 del 12 de marzo de 2026 entró en el
  boletín de diciembre; el 140191 del 7 de julio, en el de noviembre). El
  gestor carga por tandas (los PDF recientes tienen todos `Last-Modified`
  del 2026-12-09). Para resoluciones no hay fecha de carga que medir; la
  1232 del 20 de noviembre ya está.
- Propuesta: **`scheduled_min_lookback_days = 300`** (pregunta 6). Costo de
  la corrida diaria en diciembre: 1-2 listados de conceptos (0,6 MB cada
  uno) más ~400 cabeceras de 32 KB (~3-4 min con pausa de 0,3 s, ~13 MB).
  Es casi constante a lo largo del año: en enero se leen los pocos del año
  nuevo más el año anterior desde marzo (el corte de los 30 candidatos
  viejos).
- **Identidad del documento:** `doc_id_uses_publication_date = False`
  (`doc_id` = el enlace al PDF, que es estable: `docs/pdf/<tipo>_cra_<n>_<año>.pdf`).
  La fecha sale de leer texto y el gestor la puede corregir.
- **Republicación:** propuesta `checks_for_republication = False`
  (pregunta 5). El PDF no es el acto firmado sino la compilación de Avance
  Jurídico; se regenera en bloque (`Last-Modified` 2026-01-27 en casi todo,
  2026-12-09 en lo reciente) y cambia de tamaño cada vez que se agrega una
  nota de vigencia ("Derogado", "Modificado por…"). Con la revisión
  encendida, cada nota nueva bajaría una copia `-republicado`.
- **Salud de fuentes:** los conceptos llegan por tandas mensuales; con el
  retraso de carga, **`alerta_margen_dias = 120`** tentativo, se ajusta tras
  la corrida real. Circulares no tiene nada desde 2024 y resoluciones
  publica pocas al año (3 en 2023).

## Número y nombre canónico

- **Sigla `CRA`** (pregunta 1): es la que usa la Comisión en sus actos
  ("Resolución CRA 943 de 2021") y en su dominio. No choca con ninguna
  sigla del repositorio (`grep`: 0). Choca con la **Corporación Autónoma
  Regional del Atlántico** (`crautonoma.gov.co`), que también firma como
  "C.R.A."; si se integra después, habría que darle otra (p. ej.
  `CRAUTONOMA`) y otra clave de familia.
- Número = el del `id-documento` del listado, **tal cual** (regla del
  administrador del 2026-11-26: sin quitar ni poner ceros): `Resolución 400
  de 2026 CRA` → `R_CRA_400_2026`; `Circular 1 de 2024 CRA` →
  `C_CRA_1_2024`; `Concepto 164721 de 2026 CRA` → `CTO_CRA_164721_2026`.
  El nombre del archivo lleva el número rellenado con ceros
  (`resolucion_cra_0400_2026`); no se usa para el título.
- **Conceptos: número corto, no el radicado.** La cabecera trae el radicado
  completo desde 2021 (`20260300164721`), el corto antes (`76811` en 2017,
  `0158271` en 2020) y a veces con errores (`2026030015381` por
  `20260300154381`; en 2015 el listado dice `65967` y la cabecera `5967`,
  radicado `2015-321-005967-2`). El del listado es el único consistente
  (pregunta 7).
- **Dos series de resoluciones.** La CRA numera aparte las resoluciones de
  la Comisión (`RESOLUCIÓN CRA 1043 DE 2026`, regulación general, ~10 al
  año en la serie 1027-1043 de 2026) y las de la Unidad Administrativa
  Especial firmadas por la Dirección Ejecutiva (`RESOLUCIÓN UAE - CRA 1232
  DE 2026`, numeración de 1 a ~1.300 al año). El gestor las mezcla en el
  mismo listado y con el mismo patrón de archivo
  (`resolucion_cra_NNNN_AAAA`), y el listado sólo marca `(UAE)` en las
  páginas administrativas. Entre 2022 y 2026, 8 de 36 resoluciones del
  cronológico son UAE (39, 257, 1080 de 2024; 823, 1294, 1295 de 2025;
  400, 1232 de 2026). Hoy ningún número se repite entre series en el
  gestor, pero en la realidad sí puede pasar (la UAE llega a 1.232 en 2026
  y la Comisión va por 1.043). Propuesta (pregunta 2): la serie sale de la
  cabecera (`UAE` en ella) y se nombra **`R_UAECRA_{número}_{año}`**; la
  de la Comisión `R_CRA_{número}_{año}`.
- **Circulares:** `(Conjunta …)` al inicio de la descripción → `CJ`, si
  no `C` (prefijos de `auditoria`, `colombia_compra`). Caso: dos
  "Circular conjunta 1 de 2017" distintas
  (`circular_cra_0001_2017.htm`, CRA-SSPD, aprovechamiento; y
  `circular_superservicios_0001_2017.htm`, CRA-SSPD-MVCT, marco tarifario):
  las dos saldrían `CJ_CRA_1_2017`. Propuesta: la segunda con el número
  `1-SSPD` (el archivo dice que la numeración es de la Superservicios) →
  `CJ_CRA_1-SSPD_2017`, con aviso (pregunta 9).
- `detalle` = epígrafe (sin `Derogado`/`Proyecto`/`(UAE)`), con el estado
  delante entre corchetes si lo trae (`[Derogado] Por la cual …`).
- `link = {"url": "https://normas.cra.gov.co/gestor/docs/pdf/<nombre>.pdf", "method": "GET"}`.
- `save_path = storage_path(_SOURCE, fecha, tipo, f"{title}(extension)")`.

## Casos raros del sitio

| Caso | Qué se hace |
|---|---|
| Fragmento de una resolución con página propia: `resolucion_cra_2021-mercados_regionales.htm` ("Subtítulo 2. Mercados regionales" de la 943/2021, sin cabecera de acto) | Sólo se aceptan enlaces `docs/<tipo>_cra_<dígitos>[a-z]?_<AAAA>.htm` (y `docs/circular_superservicios_…`); el resto se ignora en silencio. |
| Enlaces con ancla (`resolucion_cra_0911_2020.htm#1`, `concepto_cra_0044731_2022.htm#1`) | Se quita el ancla; el duplicado cae por enlace. |
| Mismo enlace dos veces en un listado (conceptos 107561 y 107051 de 2020, 43821 de 2022, 42081 de 2024) | Dedup por enlace, en silencio. |
| Circular 1 de 2016: la de la CRA ("Compilación de dudas…") y la conjunta CRA-SSPD apuntan al mismo archivo, que es la conjunta | Un solo documento (`CJ_CRA_1_2016`, por la cabecera "SUPERINTENDENCIA… COMISIÓN…") y aviso: la circular propia 1/2016 no tiene archivo. |
| `circular_cra_0001a_2017.htm` (número `1` en el listado) | Número `1` (del listado), `C_CRA_1_2017`; no choca con la conjunta. |
| Concepto `concepto_cra_2016_1.htm`: listado `17601`, cabecera `17601-1`, y existe también `concepto_cra_0017601_2016.htm` (`17601`) | Si dos enlaces distintos dan el mismo (prefijo, número, año), el segundo toma el número de su cabecera (`17601-1`) y se avisa. |
| Concepto `concepto_cra_0000621a_2018.htm` (`621A`) | Número `621A` tal cual. |
| Resoluciones "Proyecto" (59, todas de 2015-2020: "Por la cual se hace público el proyecto de resolución…") | Son resoluciones numeradas y expedidas: se traen (pregunta 10). |
| Cabecera sin fecha reconocible o año distinto del listado | Se omite con aviso. |
| La página `.htm` o el PDF dan 404 | Se omite con aviso (no pasó en la muestra). |

## Volumen esperado (por año del listado)

| Sección | 2015 | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | Total |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Resoluciones (cronológico) | 16 | 26 | 26 | 19 | 27 | 23 | 13 | 7 | 3 | 9 | 7 | 10 | 186 |
| — de ellas "Proyecto" | 8 | 10 | 13 | 10 | 11 | 7 | | | | | | | 59 |
| Resoluciones UAE administrativas (sólo en `m1`) | 1 | 4 | 3 | 1 | 2 | 2 | 5 | 5 | 4 | 7 | 4 | 1 | 39 |
| Circulares (archivos) | | 1 | 3 | 1 | 1 | 2 | 1 | 1 | 1 | 1 | | | 12 |
| Conceptos | 276 | 402 | 264 | 304 | 409 | 397 | 277 | 208 | 288 | 320 | 404 | 412 | 3.961 |

Tamaño: PDF de conceptos ~30-90 KB (alguno de 236 KB), resoluciones
~30-340 KB (el compilado de mercados regionales, que no se trae, 5,9 MB).
**≈ 0,3 GB** en total. Corrida completa: ~33 listados (los de conceptos
pesan 0,3-1,7 MB cada uno) + ~4.190 cabeceras con `Range` (~0,4 s cada
una más pausa: **~50 min**) + las descargas.

Ojo: el gestor es una **selección**. Faltan resoluciones que sí existen
(p. ej. la CRA 904 de 2019, de proyecto, está en el Drupal viejo con su
PDF y no en el gestor; las circulares 009, 010 y 017 de 2020 y la
"Circular Vertimientos 02 de 2021" tampoco). Los conceptos se llaman
"seleccionados", aunque con ~400 al año parecen casi todos.

## Relación con otras fuentes

- **Superservicios (SSPD)**: las circulares conjuntas CRA-SSPD saldrían
  también en una fuente de la SSPD, que hoy está pausada (bot manager).
  Cada entidad su copia; no se deduplican.
- **Ministerio de Vivienda** (`minvivienda`): la circular conjunta
  CRA-SSPD-MVCT 1/2017 podría estar allá. Igual criterio.
- El gestor publica también conceptos de la SSPD, la SIC y el Consejo de
  Estado, decretos del DUR 1077 de 2015, leyes y jurisprudencia: son de
  otras entidades y quedan fuera.

## Fuera de alcance (v1)

- **Resoluciones particulares** que no están en el gestor (no hay listado;
  sólo avisos de notificación por prestador) y las secciones de
  "Notificaciones" del sitio Drupal: avisos por publicación, cobro
  coactivo, contribuciones (notificaciones por aviso de liquidaciones),
  autos de inicio de actuaciones particulares, respuestas, control de
  legalidad, sentencias (pregunta 3).
- El **listado viejo de Drupal** "Normatividad de la Entidad o Autoridad"
  (más de 40 páginas de 10, de 2001 a 2022, con el PDF original firmado), congelado
  desde noviembre de 2022; tendría `www` con la cadena TLS incompleta
  (pregunta 8).
- Proyectos de resolución (`proyectos_resolucion_cra.html`, documentos de
  trabajo y borradores), Agenda regulatoria, Acuerdos conciliatorios,
  Políticas y manuales.
- Compilaciones que no son actos: Resolución Única AAA (es la CRA 943 de
  2021, que sí llega por el cronológico), DUR, "Compilación de normativa y
  jurisprudencia", navegación temática, normativa COVID-19 (todas repiten
  documentos o son de otras entidades).
- Conceptos de otras entidades (Consejo de Estado, SIC, SSPD) y las vistas
  "por servicio / por actividad" (repiten los mismos conceptos de la CRA).
- Antes de 2015.

## Integración

**Archivos nuevos:** `core/scrapers/families/cra.py`
(`@register_family("cra")`), `tests/families/test_cra.py`.

**Archivos que se tocan:** `core/scrapers/families/__init__.py`,
`core/seed.py` (`_SOURCE = "Comisión de Regulación de Agua Potable y
Saneamiento Básico"`, `family_params={}`), `tests/test_seed.py` (conteos),
ficha en `docs/guia-despliegue-sistemas.md`.

Sin cambios fuera de la familia, sin migración, sin `verify=False`. En
producción: `python -m core.seed` una vez.

## Pruebas

`tests/families/test_cra.py`, con `responses` y fragmentos reales del
gestor:

1. URLs de los fragmentos por año (`…_2025.html`) y de las páginas sin
   año; lectura de `opcion-nueva` → enlace, número, año, epígrafe, marcas.
2. Cabecera → fecha: `(noviembre 20)`, `(23 octubre)`, `(Diciembre 29)`;
   año de la cabecera ≠ listado → omitido con aviso; petición con `Range`.
3. Serie: `RESOLUCIÓN CRA 1043`, `RESOLUCIÓN 972` → `R_CRA`;
   `UAE - CRA`, `UAE – CRA`, `UAE-CRA`, `UAE CRA`, `UAE 133` →
   `R_UAECRA` (si se aprueba).
4. Número tal cual del listado (`400`, `1`, `164721`, `621A`); choque de
   número en conceptos → número de la cabecera (`17601-1`) + aviso.
5. Circulares: `C`/`CJ`; circular 1/2016 con archivo compartido → un
   documento + aviso; dos `CJ 1/2017` → `1-SSPD` (si se aprueba).
6. Filtro por fecha y piso; parada tras 30 candidatos anteriores a `fini`;
   enlaces con ancla y fragmentos (`2021-mercados_regionales`) ignorados.
7. Atributos: `scheduled_min_lookback_days`,
   `doc_id_uses_publication_date is False`,
   `checks_for_republication is False`, `alerta_margen_dias`.
8. `stop_event`, `limit`, una sección que falla (aviso y sigue), año sin
   documentos → sigue sin aviso, página `.htm` 404 → aviso.

## Preguntas para el usuario / administrador

1. **Sigla y clave:** ¿`cra` / `CRA` para la Comisión (propuesto)? En la
   lista del usuario también está la Corporación Autónoma Regional del
   Atlántico (`crautonoma.gov.co`), que se identifica como "C.R.A."; a esa
   le tocaría otra (p. ej. `crautonoma` / `CRAUTONOMA`). ¿Se reserva así?
2. **Dos series de resoluciones (Comisión y UAE-CRA)** con numeración
   propia: ¿`R_CRA_…` y `R_UAECRA_…` (propuesto, evita que choquen
   números), o todas como `R_CRA_…` y se avisa si algún día chocan?
3. **Resoluciones particulares:** no hay listado público; sólo avisos de
   notificación por prestador en el sitio Drupal (autos de inicio,
   notificaciones por aviso, liquidaciones de contribución). ¿Se dejan
   fuera (propuesto) o se estudian esas secciones aparte?
4. **El PDF es el compilado de Avance Jurídico** (texto con notas de
   vigencia), no el original firmado, que la CRA no publica de forma
   ordenada después de 2022. ¿Se acepta (propuesto)?
5. **Republicación apagada** (`checks_for_republication = False`): el PDF
   del gestor cambia cada vez que se agrega una nota de vigencia. ¿De
   acuerdo (propuesto), o se prefiere guardar una versión nueva con cada
   nota?
6. **Mirar atrás 300 días** en la corrida diaria por el retraso de carga de
   conceptos (hasta 275 días en la muestra). Cuesta ~400 páginas de 32 KB
   al día al final del año (3-4 min). ¿Aceptable? Alternativa más barata:
   la corrida diaria lee sólo los conceptos de los boletines de novedades
   del mes en curso y el anterior (~40-100 cabeceras), a cambio de una
   lógica distinta para corridas diarias y manuales.
7. **Número de los conceptos:** ¿el corto del listado (`CTO_CRA_164721_2026`,
   propuesto: es el único consistente) o el radicado completo de la
   cabecera (`20260300164721`, que no existe antes de 2021 y a veces viene
   mal escrito)?
8. **Drupal viejo** (2015-2022, con el PDF original firmado y algunas
   resoluciones y circulares que no están en el gestor): ¿fuera
   (propuesto)? Si se quisiera, es otra sección con `www.cra.gov.co`, que
   tiene la cadena TLS incompleta y el certificado vence el 2026-12-28.
9. **Dos "Circular conjunta 1 de 2017"** distintas: ¿`CJ_CRA_1_2017` y
   `CJ_CRA_1-SSPD_2017` (propuesto), o se queda la primera y se avisa?
10. **Resoluciones "Proyecto"** (59, de 2015-2020, que hacen público un
    proyecto de regulación): ¿se traen (propuesto: son resoluciones
    numeradas) o se excluyen?
11. **Conceptos con datos personales:** los antiguos (p. ej. 2015) traen
    nombre, dirección y teléfono del peticionario; los recientes vienen
    anonimizados (`Señor XXXXXX`). Los publica la propia entidad. ¿Se traen
    igual (propuesto)?
