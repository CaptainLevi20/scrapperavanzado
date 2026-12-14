# Fuente Colpensiones — diseño

**Fecha:** 2026-12-03
**Entidad:** Administradora Colombiana de Pensiones — Colpensiones (`colpensiones`, sigla propuesta `COLPENSIONES`)
**Estado:** pendiente de aprobación del administrador.

> La página que dio el usuario
> (`https://www.colpensiones.gov.co/publicaciones/526/normativa-interna-colpensiones-resoluciones-y-otros/`)
> **sí es un listado real** (no un menú): resoluciones de 2012 a 2026 en
> tablas por año, más algunos documentos sueltos (una circular, un memorando,
> un concepto, un informe). Es hija de la portadilla
> `/publicaciones/523/normativa-interna-colpensiones/`, que sólo enlaza a
> **Acuerdos** (`/publicaciones/525/…`) y a esta página. Existe además una
> página de **Circulares** (`/publicaciones/524/normativa-interna-colpensiones-circulares/`)
> que **no está enlazada** desde la portadilla (sólo se encuentra con el
> buscador del sitio) y está parada desde 2017.
>
> El menú de Transparencia ("2. Normativa", `/publicaciones/5105/2-normativa/`)
> enlaza también a una **Compilación Jurídica de Avance Jurídico**
> (`normativa.colpensiones.gov.co`), con textos en HTML. Se deja fuera de la
> v1 (ver Fuera de alcance y pregunta 4).

## Objetivo

Familia de scraper nueva `colpensiones`, desde **2015** (año de expedición).

| Sección | URL | tipo | título | Filas desde 2015 |
|---|---|---|---|---|
| Resoluciones | `/publicaciones/526/normativa-interna-colpensiones-resoluciones-y-otros/` | `Resolución` | `R_COLPENSIONES_{número}_{año}` | 136 (+ ~17 anexos) |
| Acuerdos de Junta Directiva | `/publicaciones/525/normativa-interna-colpensiones-acuerdos/` | `Acuerdo` | `A_COLPENSIONES_{número}_{año}` | 83 (+ ~23 anexos) |
| Otros de la página 526 | (misma página) | `Circular` / `Memorando` / `Concepto` | `C_…`, `MEM_…`, `CTO_…` | 3 (+ 1 anexo); ver tabla abajo |
| Circulares (opcional, pregunta 2) | `/publicaciones/524/normativa-interna-colpensiones-circulares/` | `Circular` | `C_COLPENSIONES_{número}_{año}` | 5 (4 de 2015 y 1 de 2017; nada después) |

Los "otros" de la página 526 (hoy):

| Fila | tipo | título propuesto |
|---|---|---|
| `CIRCULAR PRE - 030 2026` | `Circular` | `C_COLPENSIONES_PRE-030_2026` |
| `Memorando OAL_007 de 2026` + fila `Anexo al Memorando OAL_007 de 2026` | `Memorando` | `MEM_COLPENSIONES_OAL-007_2026` + `_A01` |
| `Concepto 2024_13133949` (dentro de la tabla de 2024) | `Concepto` | `CTO_COLPENSIONES_13133949_2024` |
| `Informe de Gestión del Comité de Conciliación` | — | **fuera** (no es normativa; ver Fuera de alcance) |

Familia **con anexos** (`_A01`, `_A02`…); sin actuaciones, sin
`family_params`.

No hay una sección de **conceptos jurídicos** en el portal: el único concepto
publicado es la fila de 2024 de arriba. La Compilación de Avance Jurídico
tiene 2 conceptos propios de Colpensiones (2015 y 2017), en HTML.

## Construcción del sitio

- **Mismo CMS de portal que Superfinanciera** (páginas
  `/publicaciones/<id>/<slug>/`, archivos por
  `/loader.php?lServicio=Tools2&lTipo=descargas&lFuncion=descargar&idFile=<n>`,
  recursos en `/info/rpm/…`). Familia modelo: `superfinanciera`
  (`core/scrapers/families/superfinanciera/normativa.py`), que ya lee tablas de
  este CMS y baja por `loader.php`.
- **HTML servido entero, sin API ni JavaScript**: el listado está en el HTML
  de la página (sin XHR; los únicos JSON de la página son los textos de
  DataTables). **Una petición por sección, sin paginación**: 526 pesa 304 KB
  (0,8 s) con las 15 tablas de 2012-2026; 525 pesa 280 KB.
- **TLS válido** (cadena completa) en `www.colpensiones.gov.co` y en
  `normativa.colpensiones.gov.co`. Pone una cookie `cookiesession1` que no
  hace falta.
- **WAF FortiWeb, sin desafío de JavaScript.** `GET` funciona normal (listados
  y archivos, con `User-Agent` de navegador). Lo que el WAF **bloquea es el
  método**: `HEAD` y `OPTIONS` reciben `403 Web Page Blocked … Attack ID:
  20000001` en cualquier URL (páginas, `loader.php`, PDF estáticos e incluso
  `robots.txt`). No hay nada que "saltar": el scraper sólo usa `GET`. Pero
  tiene una consecuencia (ver Descarga).
- `robots.txt` permite todo (`Allow: /`) con `Crawl-delay: 10` para `*`; las
  rutas bloqueadas (`/admin/`, `/api/`, `/private/`, `/login/`) no se usan.
- Estructura de cada página (525 y 526 iguales):

  ```html
  <div class="publication-container pub526">
    <div class="date"> Ago 05, 2026 </div>      <!-- última edición de la página -->
    <table class="tablePub">                     <!-- año en curso: SIN título de año -->
      <thead><tr><th>Nombre</th><th>Descripción</th><th>Descarga</th></tr></thead>
      <tbody>
        <tr><td>Resolución No. 011 de 2026 </td>
            <td>Por el cual se actualiza el Plan Intitucional de Archivos - PINAR</td>
            <td><a href="/loader.php?lServicio=Tools2&amp;lTipo=descargas&amp;lFuncion=descargar&amp;idFile=16839" …></a></td></tr>
        <tr><td rowspan="2">Resolución No. 006 de 2026</td><td>…</td><td><a …idFile=16769></a></td></tr>
        <tr><td>Manual específico de funciones…</td><td><a …idFile=16768></a></td></tr>   <!-- anexo: 2 celdas -->
      …
    <div class="panel-heading" href="#collaps2025"><h2>Resoluciones del 2025</h2></div>
    <div id="collaps2025" class="panel-collapse collapse"><table class="tablePub">…</table></div>
    …
  ```

| Dato | De dónde |
|---|---|
| tipo y número | celda 1 (`Nombre`): `Resolución No. 011 de 2026`, `Resolución 013 de 2025`, `Resolución 13 de 19 de junio de 2020`, `Acuerdo 012 del 29 de julio 2019` |
| año | el del `Nombre` (`de 2026`); si no trae, el del `<h2>` (`Resoluciones del 2025`); la primera tabla no tiene `<h2>` (es el año en curso) |
| fecha de expedición | sólo en el `Nombre` de las filas **hasta 2020** (ver Fechas) |
| enlace | `href` del `<a>` de la última celda: `loader.php?…idFile=<n>` o, en filas viejas, un PDF estático `/publicaciones/526/<nombre>.pdf` |
| epígrafe | celda 2 (`Descripción`) → `detalle` |
| anexos | filas siguientes a una celda con `rowspan="N"` (traen 2 celdas: descripción y enlace), o fila cuyo `Nombre` empieza por `Anexo al …` |

### Descarga

- `loader.php` con `GET` → `200`, `Content-Type: application/octet-stream`,
  `Content-Disposition: attachment; filename="Resolución 11 de 2026 PINAR.pdf"`,
  `Content-Length`, cuerpo `%PDF`. Sin `Last-Modified` ni `ETag`. Ignora
  `Range` (devuelve el archivo entero). El descargador ya saca la extensión
  del `Content-Disposition` (igual que Superfinanciera).
- PDF estáticos (`/publicaciones/526/Res 163 de 2015.pdf`, con espacios y
  tildes en la ruta) → `200 application/pdf`. Hoy, desde 2015, sólo 3
  resoluciones de 2015 y 2 acuerdos de 2016. El `link` se guarda con la ruta
  ya codificada (`%20`, `%C3%B3`), para que el `doc_id` no dependa de cómo
  se escriba.
- `link = {"url": <url absoluta>, "method": "GET"}`. Sin `verify=False`.
- **`checks_for_republication = False`**: el chequeo de republicación hace un
  `HEAD` (`check_remote_content_length`), el WAF lo contesta con `403`, la
  función devuelve `None` y el worker **volvería a bajar entero** cada
  documento ya guardado que aparezca en la ventana (con el filtro por año de
  abajo, todos los del año en curso, cada día). Sin el chequeo, un PDF que la
  entidad reemplace bajo el mismo `idFile` no se detecta (pregunta 6).
- Muestras bajadas (12 archivos): 0,04–8,2 MB; la mayoría 0,2–4 MB. Estimado
  para todo desde 2015: ~260 PDF, ≈ 0,5 GB. Cabe en `MAX_DOWNLOAD_MB`.

## Fechas y filtro

- **El listado sólo trae la fecha en las filas viejas.** Filas con fecha
  completa en el `Nombre`:

  | Año | 2015-2019 | 2020 | 2021-2026 |
  |---|---|---|---|
  | Resoluciones | todas | 6 de 18 | **ninguna** |
  | Acuerdos | todos | 7 de 7 | **ninguno** |

  Formatos: `Resolución 555 del 30 de noviembre de 2015`,
  `Resolución 13 de 19 de junio de 2020`,
  `Resolución 032 de 2019 del 27 de diciembre de 2019`,
  `Acuerdo 012 del 29 de julio 2019` (sin "de" antes del año). Se leen con
  `core/fecha_es.py`.
- Desde 2021 el `Nombre` sólo dice `… de 2026`. Ninguna otra parte del sitio
  da la fecha: el `div.date` de la página es la fecha de su última edición,
  `loader.php` no manda `Last-Modified`, y el buscador de documentos
  (`/documentos/buscar/`) sólo tiene fecha de subida de unos pocos archivos.
  Algunos nombres de archivo traen `AAAAMMDD_` (fecha de escaneo, sólo en
  2026) pero leerlos cuesta un `GET` completo por fila.
- **Propuesta (misma regla que ICBF):**
  - Fila con fecha en el `Nombre` → `f_public = f_providencia` = esa fecha.
  - Fila sin fecha → `"<año>-01-01"`.
  - **Filtro:** fila con fecha → `fini <= fecha <= ffin`; fila sin fecha →
    por año (`fini.año <= año <= ffin.año`), para que una resolución de
    julio subida en agosto entre en la corrida diaria.
  - **Piso:** 2015.
  - **`scheduled_min_lookback_days = 45`**: los años salen de `fini`/`ffin`;
    sin esto, desde los primeros días de enero la corrida diaria deja de
    mirar el año anterior y una resolución de diciembre subida en enero no
    entraría nunca.
- **Alternativa (pregunta 3):** leer la fecha del PDF ya en `scrap()` (como
  ICBF con el `.docx`). Problema: muchos PDF recientes son **escaneados sin
  capa de texto** (en la muestra: Res. 010 de 2026 "Brother Scanner", Res.
  001/002 de 2026 "Microsoft: Print To PDF" como imagen); los que sí tienen
  texto la traen (`17 de diciembre de 2021`, `(06 de octubre de 2026)`). Se
  necesitaría OCR, que el proyecto no hace. Se propone dejar `<año>-01-01` y
  decidir tras la corrida real si vale la pena.
- **Identidad del documento:** `doc_id_uses_publication_date = False` (el
  `doc_id` es sólo el enlace, como `icbf` y `dps`): si la fecha se corrige
  después (el 1 de enero pasa a la fecha real), el mismo PDF no debe entrar
  como nuevo. `idFile` es estable y único por archivo.
- **Salud de fuentes:** con fecha 1 de enero en todo lo reciente, la fuente
  no llega a las 6 fechas distintas que pide `core/salud_fuentes.py`, así
  que no tendrá alerta (como ICBF). Sin `alerta_margen_dias`.

## Número y nombre canónico

- Número **tal cual lo escribe la entidad**, sin quitar ni poner ceros
  (decisión del administrador del 2026-11-26 para ADRES, DPS y Función
  Pública): `Resolución No. 011 de 2026` → `R_COLPENSIONES_011_2026`;
  `Resolución 13 de 19 de junio de 2020` → `R_COLPENSIONES_13_2020`;
  `Acuerdo 07 de 2026` → `A_COLPENSIONES_07_2026`.
- Para comparar números repetidos se usa el valor numérico (`int`).
- Prefijos: `R` y `A` como en `cdmb`, `adres`, `dps`, `corantioquia`; `C`
  para circulares; `CTO` para conceptos (como `icbf`). **`MEM` es nuevo**
  (ninguna familia tiene memorandos): pregunta 5.
- Números con letras de dependencia: `CIRCULAR PRE - 030 2026` →
  `PRE-030`; `Memorando OAL_007` → `OAL-007` (guion en vez de `_`, para no
  romper el formato del título). `Concepto 2024_13133949` → número
  `13133949`, año `2024`.
- Fila de tipo conocido cuyo número no se puede leer → texto saneado,
  `title_unverified=True` y aviso (hoy: 0 casos).
- **Anexos:** filas de un `rowspan` y filas `Anexo al …` → `_A01`, `_A02`…
  del documento de arriba, con el mismo tipo, fecha y año. Filas vacías
  (sin texto ni enlace, hay 4) se ignoran en silencio.
- `detalle` = `Descripción`.
- `save_path = storage_path(_SOURCE, fecha, tipo, f"{title}(extension)")`.
- **Sigla `COLPENSIONES`**: la entidad no usa una sigla más corta en sus
  documentos, y Avance Jurídico nombra los archivos
  `resolucion_colpensiones_0010_2026`. No existe todavía en el repositorio
  (`core/`, `frontend/src/`). Alternativa corta: `COLP` (pregunta 1).

## Casos raros del sitio

| Caso | Qué se hace |
|---|---|
| Mismo `idFile` en dos filas: `Resolución 014 de 2022` y `Resolución 014 del 6 de mayo de 2019` usan `idFile=16058`; el archivo es la de **2022** (`filename="Resolución 014 de 2022.pdf"`, `(20 de octubre de 2022)`) | Dedup por enlace: se queda la primera fila en orden de página (la de 2022, la correcta) y se avisa con las dos. La de 2019 no existe en el sitio. |
| `Resolución No. 002 de 2026` dos veces con PDF distintos: `idFile=16660` es en realidad la **001 de 2026** (`filename="20260319_Resolución 001 de 2026 modifica estructura…"`; Avance Jurídico confirma que la 001 modifica la 037 de 2021) y `16594` es la 002 | Con la regla de DPS (dedup por número, se queda la primera) se guardaría el PDF de la 001 con título `…_002_2026` y se perdería la 002 real. **Pregunta 7.** Propuesta: conservar las dos; la segunda con sufijo `_B` y `title_unverified=True`, con aviso. |
| Fecha que no cuadra con el orden (`Resolución 148 del 19 de marzo de 2018` encima de la 145 de noviembre) | Se toma tal cual. No se "arregla". |
| Número raro (`Resolución 4211 del 4 de septiembre de 2017`, entre la 479 y la 443; el archivo también dice 4211) | Tal cual. |
| Numeración de acuerdos consecutiva hasta 2018 (`Acuerdo 145 de 2018`) y anual desde 2019 (`Acuerdo 001 de 2019`) | Sin efecto: el título lleva el año. |
| Filas de otro tipo dentro de las tablas de resoluciones (circular, memorando, concepto, informe) | Se clasifican por la primera palabra del `Nombre`; `Informe…` se omite (fuera de alcance), lo demás desconocido se omite **con aviso**. |
| Primera tabla sin `<h2>` de año | Año del `Nombre`; si no lo trae, el año de la fecha de la página (`div.date`) con aviso. |
| PDF estático con espacios y tildes en la ruta | Se codifica la ruta. |
| Fila sin enlace | Se omite con aviso (hoy: 0 desde 2015). |

## Volumen esperado (desde 2015)

| Sección | 2015 | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | Total |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Resoluciones (526) | 4 | 7 | 21 | 11 | 7 | 18 | 32 | 7 | 4 | 8 | 7 | 10 | 136 |
| Otros (526) | | | | | | | | | | 1 | | 2 (+1 informe fuera) | 3 |
| Acuerdos (525) | 1 | 3 | 13 | 9 | 6 | 7 | 7 | 9 | 6 | 11 | 4 | 7 | 83 |
| Circulares (524) | 4 | | 1 | | | | | | | | | | 5 |

Más ~41 anexos. Corrida completa: **~265 PDF, ≈ 0,5 GB**; 2-3 peticiones de
listado (< 3 s). Corrida diaria: 2-3 peticiones de listado y 0-2 PDF nuevos
(la entidad publica ~20-25 documentos al año).

## Fuera de alcance (v1)

- **Compilación Jurídica de Avance Jurídico** (`normativa.colpensiones.gov.co`):
  páginas HTML estáticas; los documentos son **textos `.htm`**, no PDF (el
  verificador de archivos no acepta HTML). Desde 2015 tiene 68 resoluciones
  y 33 acuerdos de Colpensiones (78 también están en el portal) y **23 que no
  están en el portal** (20 resoluciones, sobre todo 2017-2019, p. ej. la 003
  de 2026; 3 acuerdos), más 2 conceptos (2015, 2017), 1 memorando y 2
  certificaciones. Trae la fecha (`RESOLUCIÓN 10 DE 2026 (julio 23)`).
  Podría servir en una v2 como fuente de fechas o para esos 23 documentos
  (pregunta 4). El resto de la compilación (leyes, decretos, jurisprudencia,
  doctrina de otras entidades) no es de Colpensiones.
- `Informe de Gestión del Comité de Conciliación` (no es normativa).
- `/documentos/714/` (políticas, lineamientos y manuales), el Repositorio
  OISS (`/publicaciones/4694/`, documentos académicos), notificaciones,
  edictos.
- Antes de 2015 (resoluciones 2012-2014, acuerdos 2009-2014, circulares
  internas 2013-2014).

## Integración

**Archivos nuevos:** `core/scrapers/families/colpensiones.py`
(`@register_family("colpensiones")`), `tests/families/test_colpensiones.py`.

**Archivos que se tocan:** `core/scrapers/families/__init__.py`,
`core/seed.py` (`_SOURCE = "Administradora Colombiana de Pensiones - Colpensiones"`,
`family_params={}`), `tests/test_seed.py` (conteos), ficha en
`docs/guia-despliegue-sistemas.md`.

Atributos: `checks_for_republication = False`,
`doc_id_uses_publication_date = False`, `scheduled_min_lookback_days = 45`.

Sin cambios fuera de la familia, sin migración Alembic. En producción:
`python -m core.seed` una vez.

## Pruebas

`tests/families/test_colpensiones.py`, con `responses` y fragmentos reales
del HTML de 525 y 526:

1. `Nombre` → tipo, número, año y fecha: `Resolución No. 011 de 2026 `,
   `Resolución 013 de 2025`, `Resolución 13 de 19 de junio de 2020`,
   `Resolución 032 de 2019 del 27 de diciembre de 2019`,
   `Acuerdo 012 del 29 de julio 2019`, `Acuerdo 07 de 2026`,
   `CIRCULAR PRE - 030 2026`, `Memorando OAL_007 de 2026`,
   `Concepto 2024_13133949`.
2. Títulos: `R_COLPENSIONES_011_2026`, `R_COLPENSIONES_13_2020`,
   `A_COLPENSIONES_07_2026`, `C_COLPENSIONES_PRE-030_2026`,
   `MEM_COLPENSIONES_OAL-007_2026`, `CTO_COLPENSIONES_13133949_2024`.
3. Año: del `Nombre`; del `<h2>` si no lo trae; primera tabla sin `<h2>`.
4. Anexos: `rowspan="3"` → documento + `_A01` + `_A02`; fila `Anexo al
   Memorando…` → `_A01` del memorando; filas vacías ignoradas.
5. Enlaces: `loader.php` absoluto; PDF estático con espacios y tildes
   codificado.
6. Casos raros: mismo `idFile` en 2022 y 2019 → se queda el de 2022 y aviso;
   número repetido con PDF distinto → según la respuesta a la pregunta 7;
   `Informe…` omitido; tipo desconocido omitido con aviso.
7. Filtro: fila con fecha por fecha; fila sin fecha por año; piso 2015;
   `scheduled_min_lookback_days == 45`;
   `doc_id_uses_publication_date is False`;
   `checks_for_republication is False`.
8. `stop_event`, `limit`, una sección que falla (aviso y sigue), sección
   vacía → aviso.

## Preguntas para el usuario / administrador

1. **Sigla:** ¿`COLPENSIONES` (propuesta; títulos como
   `R_COLPENSIONES_011_2026`) o una corta como `COLP`?
2. **Secciones:** ¿resoluciones + acuerdos de Junta Directiva + los "otros"
   de la página 526 (circular, memorando, concepto)? ¿Se incluye también la
   página de **Circulares** (524), que no está enlazada y sólo tiene 5
   circulares desde 2015 (la última de 2017)?
3. **Fecha:** desde 2021 el sitio no da la fecha de expedición. ¿Se acepta
   `<año>-01-01` (como ICBF) con filtro por año? ¿O se pide leer la fecha del
   PDF, sabiendo que muchos recientes son escaneados sin texto y quedarían en
   el 1 de enero igual?
4. **Compilación de Avance Jurídico:** ¿se deja para una v2 (23 documentos
   que no están en el portal, sólo en HTML, y fechas de los recientes), o se
   descarta?
5. **Memorandos:** ¿prefijo `MEM` (nuevo) para el `Memorando OAL_007 de
   2026`, o se deja fuera por ser un documento interno de la Oficina Asesora
   Legal?
6. **Republicación:** el WAF bloquea `HEAD`, así que se apaga el chequeo de
   republicación. ¿Aceptable (un PDF reemplazado bajo el mismo `idFile` no se
   detecta), o se quiere un chequeo por `GET` (más caro)?
7. **Número repetido con PDF distinto** (`Resolución No. 002 de 2026` dos
   veces; una es la 001): ¿conservar las dos (la segunda con sufijo `_B` y
   `title_unverified`, propuesto) o aplicar la regla de DPS (se queda la
   primera, que aquí es la equivocada)?
8. **Piso:** ¿2015?
9. **Ritmo de descarga:** `robots.txt` pide `Crawl-delay: 10` a todos. La
   corrida completa son ~265 archivos (unos 45 min a ese ritmo; las diarias,
   0-2). ¿Se respeta en la primera corrida completa? (El descargador hoy no
   espera entre archivos; sólo espera cuando el sitio responde `429`.)
