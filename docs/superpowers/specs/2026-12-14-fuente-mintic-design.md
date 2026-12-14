# Fuente Ministerio de Tecnologías de la Información y las Comunicaciones (MinTIC) — diseño

**Fecha:** 2026-12-14
**Entidad:** Ministerio de Tecnologías de la Información y las Comunicaciones (`mintic`, sigla propuesta `MINTIC`)
**Estado:** pendiente de aprobación del administrador. No hay código: este
documento es sólo el diseño (paso 3 de `docs/guia-integracion-fuentes.md`).

> **Dos decisiones del administrador condicionan la viabilidad (preguntas 1 y 2).**
>
> El usuario sólo dio la portada (`https://www.mintic.gov.co/`). El menú
> "Normativa" (`/portal/inicio/Normatividad/`) **no tiene listado propio**:
> es una página del CMS que redirige (`<meta http-equiv="refresh">`) a
> `https://normograma.mintic.gov.co/mintic/`, la **Compilación Jurídica del
> MinTIC hecha por Avance Jurídico Casa Editorial** (así lo dicen las
> etiquetas `Author` y `Copyright` de la página). Las antiguas páginas del
> portal por tipo (`/Normatividad/Resoluciones/`, `/Circulares/`,
> `/Conceptos-juridicos/`, `/Decretos/`, `/Leyes/`) siguen vivas, pero sólo
> enmarcan árboles viejos del normograma (`/mintic/docs/arbol/12687.htm`,
> etc.) que hoy dan **404**. La matriz de Transparencia ("2.1 Normativa")
> enlaza también al normograma. **No hay en el sitio del ministerio otro
> listado de resoluciones, circulares ni conceptos**, y tampoco PDF de esos
> actos.
>
> 1. **Es un producto de Avance Jurídico.** Con MinDefensa
>    (`normograma.info/mindef`) el usuario pidió saltarse la fuente por esa
>    razón (ver `2026-08-13-fuente-mineducacion-design.md`, "Fuentes
>    descartadas"), y la Compilación de Colpensiones quedó fuera de su v1.
>    No hay una regla aprobada para este caso.
> 2. **Los documentos son páginas HTML (`.htm`)**: el texto transcrito y
>    anotado por Avance Jurídico, no el PDF firmado. La verificación de
>    archivos (`core/verificacion_archivos.py`) **rechaza el HTML**, así que
>    sin un cambio fuera de la familia todos los documentos quedarían
>    fallidos.
>
> Además, la compilación es una **selección**: trae ~1 % de las resoluciones
> que expide el ministerio (ver Volumen).

## Objetivo

Familia de scraper nueva `mintic`, desde **2015** (fecha de expedición), si
se aprueban las preguntas 1 y 2. El usuario pidió explícitamente
**resoluciones y circulares**; se revisaron todas las secciones del
normograma.

Base: `https://normograma.mintic.gov.co/mintic/compilacion/`

| Sección | Índice | tipo | título | Documentos desde 2015 |
|---|---|---|---|---|
| Resoluciones | `cndstr_ministerio_tecnologias_informacion_comunicaciones.html` (año en curso) + `…_{año}.html` por año | `Resolución` | `R_MINTIC_{número}_{año}` | 635 (+ 5 anexos) |
| Circulares | `cndstc_ministerio_tecnologias_informacion_comunicaciones.html` (todos los años en una página) | `Circular` | `C_MINTIC_{número}_{año}` | 191 |
| Conceptos jurídicos | `dd_occ_ministerio_tecnologias_informacion_comunicaciones.html` (todos los años) | `Concepto` | `CTO_MINTIC_{radicado}_{año}` | 47 |

Propuestos **fuera** salvo que el administrador diga otra cosa (preguntas 5
a 7):

| Índice del normograma | Desde 2015 | Por qué |
|---|---|---|
| Decretos — Presidencia de la República (`cndstd_presidencia_republica.html`) | 231 | Selección de decretos del Gobierno que tocan al sector TIC (presupuesto, salarios, DUR 1078 de 2015 y sus modificaciones, decretos de otros sectores). No es una lista de "decretos propios" del MinTIC: no se puede saber cuáles firma el ministerio sin leer cada texto. |
| Leyes — Congreso (`cndstl_congreso_republica.html`) | ≈ 142 | Leyes de interés para el sector, no actos del MinTIC. |
| Directivas — Presidencia (`cndstd_presidencia_republica_01.html`) | 36 | Directivas presidenciales. **No hay directivas del MinTIC** en la compilación. |
| Documentos MTIC (`cndstd_ministerio_tecnologias_informacion_comunicaciones.html`) | 12 | Guías, manuales, protocolos COVID, plan anticorrupción, acta de negociación sindical. No son actos normativos. |
| Memorandos MTIC (`cndstm_ministerio_tecnologias_informacion_comunicaciones.html`) | 4 | Memorandos internos (jornada laboral, numeración de actos, datos personales). |
| Normas de otras entidades (CRC, ANE, SIC, DAFP, CGR…), jurisprudencia, doctrina de otras entidades, DUR del sector, índices temáticos, boletines | — | No son del MinTIC. ANE ya es una fuente propia (`ane`). |

Familia **con anexos** (`_A01`, `_A02`) sólo en resoluciones (dos casos,
ver Casos raros); sin actuaciones, sin `family_params`.

## Construcción del sitio

- **Portal `www.mintic.gov.co`**: Newtenberg Engine CMS (PHP 8.2) detrás
  de **Cloudflare**. Las páginas del portal responden `200` sin desafío. La
  raíz (`https://www.mintic.gov.co/`) redirige a `http://mintic.gov.co/` y
  da `520` de Cloudflare tras ~40 s, y `robots.txt` responde **403**
  (`/portal/inicio/` funciona). La familia no usaría este host.
- **Normograma `normograma.mintic.gov.co`**: **IIS 10, HTML estático**
  (Avance Jurídico), sin Cloudflare, sin WAF, sin captcha, **sin cookies**.
  No tiene `robots.txt` (404); la portada trae `<meta name="Robots"
  content="all">`. **TLS válido**: `requests` verifica sin errores, sin
  `verify=False`. Respuestas de 0,5-1,5 s.
- **Índices por tipo y entidad** (HTML servido entero, sin API):
  - Resoluciones: la página base trae **sólo el año en curso**; cada año
    anterior es un fragmento aparte, `…_{año}.html`, que el navegador baja
    con `XMLHttpRequest` (`js/loadDocumentosYear_customSelect.js`:
    `fileName + "_" + año + ext`). Probado de 2015 a 2025: todos `200`.
    Una petición por año.
  - Circulares y conceptos: páginas "integradas" (`class="integrado"`),
    todos los años en una sola petición (311 KB y 186 KB).
  - Cada fila: `<a href="docs/<archivo>.htm">` con el título
    `"Resolución 4034 de 2026 MTIC"` y el epígrafe en `<p>`. **No trae
    fecha.**
- **Documentos**: `…/compilacion/docs/resolucion_mintic_{NNNN}_{AAAA}.htm`,
  `circular_mintic_{NNNN}_{AAAA}.htm`, `concepto_mtic_{N}_{AAAA}.htm`
  (30-370 KB, UTF-8). Cabecera normalizada por Avance Jurídico al
  comienzo del texto:
  `RESOLUCIÓN 04034 DE 2026 (octubre 5) <Fuente: Archivo interno entidad emisora>`
  o `… Diario Oficial No. 53.667 de 23 de octubre de 2026`. El botón
  "descargar" del visor no lleva a ningún PDF: **no hay original
  firmado** en ninguna parte del normograma (0 enlaces `.pdf` en los
  índices y documentos revisados, salvo el "ABC del Sector TIC").
- `HEAD` de los `.htm` responde `200` con `Content-Length`, `ETag` y
  `Last-Modified`, pero **`Last-Modified` es la fecha de la última
  regeneración en bloque** de la compilación (todas las resoluciones
  2015-2022 muestreadas: `03 Sep 2024`; todas las de 2026: `10 Dec 2026`;
  todas las circulares: `02 Mar 2026`). El texto cambia cuando Avance
  Jurídico agrega notas de vigencia ("Ocultar anotaciones").
- **Buscador** (`herramientas_busqueda.html`): aplicación Angular que llama
  a `https://normograma.info/prueba-mintic/buscador/Buscar.ashx?&texto=…`
  (otro host, de Avance Jurídico, con "prueba" en la ruta). No se propone:
  busca por texto, no lista por fecha.
- **Novedades** (`novedades.html`): un boletín por mes desde mediados de
  2018 (`boletin_juridico_1_a_31_octubre_2026.html`), con una subpágina por
  tipo y entidad (`boletin_juridico_de_1_a_31_de_octubre_de_2026_resoluciones_mtic.html`).
  Sirve para medir el retraso de carga (ver Fechas); no se usa como listado.
- **Otros lugares revisados sin resultado**: "Documentos para comentar"
  (proyectos en consulta, borradores); "Notificaciones" → AppsWeb
  (`webapp.mintic.gov.co`) → `integratic.mintic.gov.co/AZDigital/…/Frm_ActosPublicados.php`
  (notificación de actos particulares; hoy responde un error de XSLT);
  buscador del portal (`w3-search.php` → `520`).
- **Familia modelo**: no hay ninguna que lea un normograma de Avance
  Jurídico. Lo más parecido en estructura (índice HTML + documento por
  enlace) es `mindeporte`.

## Fechas y filtro

- `f_public = f_providencia` = fecha de la cabecera del documento
  (`(octubre 5)` + año de la cabecera). Hay que **bajar cada `.htm`** para
  leerla: la fila del índice no trae fecha. Muestra de 36 documentos
  (resoluciones 2015-2025, circulares, conceptos, un memorando): 36/36 con
  cabecera reconocible; 35 con día y mes, 1 sólo con mes (`CIRCULAR 1 DE
  2022 (Enero)` → día 1, aviso). Mayúsculas variables (`Agosto 3`,
  `Diciembre 28`).
- El **año** viene del nombre del archivo y del título de la fila
  (`… de 2026 MTIC`); con eso se escoge qué índices de año pedir. Filtro
  por fecha **en el scraper**, tras leer la cabecera. **Piso:** 2015.
- **Costo:** corrida completa ≈ 12 índices de resoluciones + 2 páginas
  integradas + ~880 documentos (~10-15 min a 0,7 s por documento, sin
  paralelismo). Corrida diaria: índice del año en curso (y del anterior
  en enero) + 40-70 documentos.
- **Retraso de carga:** la Resolución 3873 (22 de septiembre de 2026) entró
  en el boletín de octubre; el de septiembre no trae resoluciones del
  MinTIC; el de noviembre trae la 4700. Retraso típico de 1-2 meses.
  **`scheduled_min_lookback_days = 90`** tentativo (pregunta 9). Como la
  corrida diaria ya baja todos los documentos del año, mirar atrás no
  cuesta peticiones extra.
- **Identidad del documento:** `doc_id_uses_publication_date = False`
  (`doc_id` = sólo el enlace, como `ansv`, `dps`, `icbf`). La ruta
  `docs/<tipo>_mintic_<n>_<año>.htm` es estable.
- **Republicación:** propuesta **`checks_for_republication = False`**. El
  `.htm` cambia de tamaño cada vez que Avance Jurídico agrega una nota de
  vigencia o regenera la compilación; con la revisión por tamaño, cada
  resolución modificada saldría como versión nueva (pregunta 10).
- **Salud de fuentes:** 25 resoluciones en 2026 y meses sin ninguna
  (septiembre); **`alerta_margen_dias = 120`** tentativo.

## Número y nombre canónico

- **Sigla `MINTIC`** (pregunta 8): la abreviatura pública del ministerio.
  El normograma usa `MTIC` en los títulos (`Resolución 4034 de 2026 MTIC`).
  Ninguna de las dos choca con siglas existentes (`grep` en
  `core/scrapers/families/`: 0 coincidencias).
- Número = el del **título de la fila**, tal cual (regla del administrador
  del 2026-11-26: sin quitar ni poner ceros): `Resolución 4034 de 2026
  MTIC` → `R_MINTIC_4034_2026`. La cabecera del documento a veces lo trae
  con ceros (`RESOLUCIÓN 04034`, `00470`, `02277`: el MinTIC empezó a
  rellenar a 5 cifras en 2025, pero no siempre: `2957`, `5402`) y el nombre
  del archivo con 4 cifras (`resolucion_mintic_0003_2022`). Para comparar
  (dedup) se usa el valor numérico.
- Circulares: `Circular 39 de 2024 MTIC` → `C_MINTIC_39_2024`. La
  compilación no distingue externas/internas en el título (las de 2024 y
  2025 llevan "Para: Todas las dependencias" o "Para: Proveedores…" en el
  texto); propuesta: todo `C`.
- Conceptos: el "número" es el **radicado** (7-9 cifras desde 2017:
  `192046850`, `252055179`; 6 cifras en 2015-2016): `CTO_MINTIC_192046850_2019`.
- `detalle` = epígrafe de la fila.
- `link = {"url": base + "docs/<archivo>.htm", "method": "GET"}`.
- `save_path = storage_path(_SOURCE, fecha, tipo, f"{title}(extension)")`
  (extensión `.htm` si se acepta HTML; ver pregunta 2).

## Casos raros del sitio

| Caso | Qué se hace |
|---|---|
| Anexos de resoluciones con nombre propio: `resolucion_mintic_1_original.htm`, `_1_v1.htm`, `_5_original.htm`, `_5_v1.htm` (guías de la Resolución 2893 de 2020) y `resolucion_mintic_anexo_2.htm` (Resolución 2160 de 2020) | La fila dice "Resolución 2893 de 2020 MTIC" con otro epígrafe. Se tratan como anexos de la resolución del mismo número y año (`_A01`, `_A02`…, en orden de aparición). |
| `circular_mintic_0001a_2022.htm`: fila "Circular 1 de 2022", cabecera "CIRCULAR No. 1A DE 2021 (enero 6)", mismo epígrafe que `circular_mintic_0001_2022.htm` | Dedup por (prefijo, número, año) se quedaría con una sola. Propuesta: número `1A` del nombre del archivo → `C_MINTIC_1A_2022`, aviso por el año de la cabecera (pregunta 11). |
| `circular_mintic_20251215_2025.htm`: fila "Circular 20251215 de 2025", cabecera "CIRCULAR 21 DE 2025 (diciembre 15)", epígrafe "Modificación circular 00021 de 2025"; la 21 original (25 de junio) también está | El número de la fila es una fecha inventada. Propuesta: número de la fila tal cual (`C_MINTIC_20251215_2025`) con `title_unverified=True` y aviso: no hay número propio de la modificación. |
| Memorando 252138554: fila "de 2021", archivo y cabecera 2025 | Fuera de alcance (memorandos); se anota como error del sitio. |
| Resolución 4700 de 2026: cabecera "(noviembre 15)" pero "Diario Oficial No. 53.689 de 13 de noviembre de 2026" | Fecha imposible (publicada antes de expedida). Se usa la de la cabecera y se avisa si la fecha del Diario Oficial es anterior. |
| Concepto 2559 de 2026: cabecera con "Número único: 11001030600020250051800" (radicado de la Sala de Consulta del Consejo de Estado) | Concepto del Consejo de Estado pedido por el MinTIC, cargado como concepto MTIC. Se trae como `CTO_MINTIC_2559_2026` y se anota (pregunta 6). |
| Fila con título que no sigue `"<Tipo> <número> de <año> MTIC"` | Hoy 0 casos en las tres secciones. Si aparece: texto saneado, `title_unverified=True`, aviso. |
| Cabecera sin día (`(Enero)`) | Día 1 del mes, aviso. Sin mes reconocible: año del título, 1 de enero, `title_unverified=True`, aviso. |

## Volumen esperado (por año del título)

| Sección | 2015 | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | Total |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Resoluciones | 33 | 42 | 47 | 54 | 73 | 84 | 71 | 69 | 52 | 46 | 39 | 25 | 635 |
| Circulares | 2 | 2 | 0 | 3 | 12 | 24 | 30 | 23 | 25 | 27 | 28 | 15 | 191 |
| Conceptos | 4 | 2 | 12 | 13 | 5 | 3 | 0 | 0 | 5 | 1 | 1 | 1 | 47 |
| *Decretos Presidencia (fuera)* | 10 | 6 | 13 | 9 | 9 | 40 | 25 | 23 | 19 | 28 | 19 | 30 | 231 |
| *Leyes (fuera)* | 3 | 4 | 3 | 9 | 5 | 11 | 11 | 12 | 13 | 17 | 32 | 22 | ≈ 142 |
| *Directivas Presidencia (fuera)* | | | | | 2 | 4 | 3 | 3 | 6 | 8 | 4 | 6 | 36 |
| *Documentos MTIC (fuera)* | | | | 2 | 1 | 5 | 1 | | | | 3 | | 12 |
| *Memorandos MTIC (fuera)* | | | | | | 2 | 1 | | | | 1 | | 4 |

**Cobertura real:** el MinTIC numera **más de 5.000 resoluciones al año**
(la 5402 es del 3 de diciembre de 2025; la 4700, de noviembre de 2026). La
compilación trae 39 de 2025 y 25 de 2026: **menos del 1 %**, las de
carácter general que Avance Jurídico decide compilar (delegaciones,
reglamentos del sector, emisiones filatélicas, manuales). Las circulares
están mejor cubiertas pero tampoco completas: en 2024 hay 27 con números
del 1 al 39 (≈ 70 %); en 2025, 28 con números hasta el 39.

En el alcance propuesto: ~880 documentos `.htm`, ≈ 50 MB.

## Fuera de alcance (v1)

- Las secciones marcadas "fuera" en Objetivo.
- Antes de 2015 (los índices llegan a 2008-2009).
- Resoluciones que el MinTIC no publica en la compilación (≈ 99 %): **no
  están en ninguna parte del sitio**. La fuente pública alternativa sería
  el Diario Oficial (sólo las que se publican ahí), que es otra fuente.
- Actos particulares notificados (AppsWeb / AZDigital), proyectos de
  normas ("Documentos para comentar"), boletines de novedades, buscador
  de `normograma.info`.
- Fondo Único de TIC: la compilación no tiene una entrada aparte para sus
  actos.

## Integración (si se aprueba)

**Archivos nuevos:** `core/scrapers/families/mintic.py`
(`@register_family("mintic")`), `tests/families/test_mintic.py`.

**Archivos que se tocan:** `core/scrapers/families/__init__.py`,
`core/seed.py` (`_SOURCE = "Ministerio de Tecnologías de la Información y las Comunicaciones"`,
`family_params={}`), `tests/test_seed.py` (conteos), ficha en
`docs/guia-despliegue-sistemas.md`.

**Cambio fuera de la familia (sólo si se aprueba la opción A de la
pregunta 2):** aceptar HTML en `core/verificacion_archivos.py` (formato
nuevo `html`, reconocido por `<!DOCTYPE html`/`<html` al inicio, con su
prueba). Afecta a todas las fuentes: hoy un HTML recibido por error (página
de error, portada) se rechaza, y esa protección se perdería salvo que el
formato se permita sólo para esta familia.

**Decretos** (sólo si se aprueban, pregunta 5): código común
`codigo_ley_decreto("D", número, año)` de `core/naming.py` y agregar
`"mintic"` a `_MINISTERIO_FAMILIES` en `core/db/repository.py` para
deduplicarlos contra los demás ministerios.

Sin migración. En producción: `python -m core.seed` una vez.

## Pruebas

`tests/families/test_mintic.py`, con `responses` y HTML real del
normograma:

1. Índices: página base de resoluciones (año en curso) y fragmento
   `…_{año}.html`; páginas integradas de circulares y conceptos; sólo se
   piden los años que tocan `[fini, ffin]`.
2. Fila → número tal cual (`4034`), año y epígrafe; fila rara →
   `title_unverified`.
3. Cabecera del documento → fecha (`(octubre 5)`, `(Agosto 3)`, `(Enero)`
   → día 1 con aviso); documento sin cabecera → aviso.
4. Anexos de la 2893 y la 2160 de 2020 → `_A01`, `_A02`.
5. Casos `0001a_2022` y `20251215_2025`.
6. Filtro por fecha y piso; `scheduled_min_lookback_days`,
   `doc_id_uses_publication_date is False`,
   `checks_for_republication is False`, `alerta_margen_dias`.
7. `stop_event`, `limit`, una sección que falla (aviso y sigue), documento
   que falla (aviso y sigue).

## Preguntas para el usuario / administrador

1. **Avance Jurídico.** Toda la normatividad publicada del MinTIC es una
   Compilación Jurídica de Avance Jurídico (como `normograma.info/mindef`,
   que se saltó en agosto por ser "producto propio"). ¿Se integra esta
   fuente o se **pausa** con el mismo criterio que MinDefensa?
2. **Formato HTML.** No hay PDF: cada documento es un `.htm` con el texto
   anotado. Opciones: **A)** aceptar HTML en la verificación de archivos
   (cambio global, ver Integración); **B)** convertir el HTML a PDF antes
   de guardarlo (cambio mayor en el worker); **C)** pausar la fuente.
   Recomendación: no seguir sin decidir 1 y 2.
3. **Cobertura parcial.** Las resoluciones de la compilación son < 1 % de
   las que expide el ministerio (25 de ~4.700 en 2026) y las circulares
   ≈ 70 %. ¿Le sirve así al usuario, que pidió "resoluciones y circulares"?
4. **Secciones:** ¿Resoluciones, Circulares y Conceptos (propuesto)?
5. **Decretos:** el MinTIC no publica "decretos propios"; la compilación
   trae 231 decretos de Presidencia desde 2015 relacionados con el sector.
   ¿Fuera (propuesto), o se traen como `D####AAA` con el código común
   y dedup de ministerios? (Leyes y directivas presidenciales: fuera.)
6. **Conceptos:** 47 desde 2015, el último del Consejo de Estado (pedido
   por el MinTIC). ¿Se traen (propuesto) con `CTO_MINTIC_{radicado}_{año}`?
7. **Documentos y memorandos** (12 + 4: guías, manuales, acta sindical,
   memorandos internos): ¿fuera (propuesto)?
8. **Sigla:** ¿`MINTIC` (propuesto) o `MTIC` (la de la compilación)?
9. **Mirar atrás 90 días** en la corrida diaria por el retraso de 1-2 meses
   en la compilación. ¿Aceptable?
10. **Republicación apagada** (`checks_for_republication = False`) porque
    Avance Jurídico regenera los `.htm` y les agrega notas de vigencia. ¿O
    se quiere guardar cada versión anotada como versión nueva?
11. **`circular_mintic_0001a_2022`** (cabecera "1A de 2021", mismo epígrafe
    que la circular 1 de 2022): ¿`C_MINTIC_1A_2022` con aviso (propuesto)
    o se descarta como duplicado?
