# Fuente Ministerio de Transporte (MinTransporte) — diseño

**Fecha:** 2026-12-03
**Entidad:** Ministerio de Transporte (`mintransporte`, sigla propuesta `MT`)
**Estado:** pendiente de aprobación del administrador. No hay código: este
documento es sólo el diseño (paso 3 de `docs/guia-integracion-fuentes.md`).

> El usuario dio sólo la portada (`https://www.mintransporte.gov.co/`, que
> redirige a `https://mintransporte.gov.co/`). El menú *Transparencia →
> Normatividad* lleva a **dos sistemas distintos** que conviven desde 2024:
>
> 1. El **repositorio de documentos de Nexura** (`/documentos/<id>/<slug>/`),
>    un árbol de ~30 categorías bajo "Normatividad" (`/documentos/5/`). Es el
>    "volcado de documentos ruidoso" por el que MinTransporte quedó pausado, y
>    hoy además **cada descarga exige resolver un reCAPTCHA** (ver
>    "Construcción del sitio"). No se usa.
> 2. Dos **buscadores nuevos** con tabla limpia, PDF directo y sin captcha:
>    `/normatividad/actos/` (decretos, resoluciones y circulares "desde el 19
>    de junio de 2024") y `/normatividad/conceptos/` (conceptos jurídicos
>    "desde abril de 2024"). **Son la base de esta fuente.**
>
> Las páginas `/publicaciones/11767/resoluciones/`,
> `/publicaciones/11768/decretos/` y `/11727` (conceptos) son menús con un
> enlace a cada sistema ("antes de…" / "desde…").

## Antecedente: por qué estaba pausada ("volcado de documentos ruidoso")

En el historial de git **no hay código** de MinTransporte
(`git log --all -S mintransporte` sólo encuentra el plan y el diseño del
reporte mensual, que la citan como fuente pausada; también la nombran los
diseños de Supervigilancia y SIC). La pausa se decidió fuera del repositorio,
así que no hay un diff que mirar; lo que sigue es lo que se ve hoy en el
sitio y explica el calificativo:

- **Categorías mezcladas.** `/documentos/5/normatividad/` (lo que enlaza el
  menú "Notificaciones por Aviso") lista, sin filtro, sentencias de tutela,
  autos de acciones populares, resoluciones de desvinculación de vehículos
  (actos particulares de las Direcciones Territoriales), normogramas en
  `.xlsx`, circulares repetidas y "Único Aviso". Sus ~30 subcategorías
  incluyen notificaciones por aviso (una por año), notificaciones de cobro
  coactivo, avisos fluviales, proyectos, agenda regulatoria, base gravable,
  "Grupo ITS", leyes y directivas presidenciales ajenas, etc.
- **Clasificación equivocada.** La subcategoría "Decretos 2024" (`/documentos/910/`)
  trae 222 **resoluciones** de enero a junio de 2024 (`R. 2024304…pdf`) y
  desvinculaciones de 2024; "Directivas" trae decretos de 2013. El campo
  "Tipo de documento" dice "Tipo no definido" en casi todo.
- **Sin número ni fecha confiables.** El título es el nombre del archivo
  (`0005950 - 2015.pdf`, `R.20233040051625-29-11-2023.pdf`,
  `Scanned-image_10-06-2017-004335.pdf`, `CIRDULAR 2025…pdf`); la "fecha de
  expedición" es muchas veces la **fecha de carga** (`03/03/2017` para una
  resolución de 2015; `09/01/2025` para una de 2024).
- **Huecos y repetidos.** ~10 % de las filas no tiene archivo (2015: 48 de
  460; 2016: 49 de 550); circulares con 45 enlaces y 42 nombres repetidos;
  conceptos anteriores a 2024 anidados en 4 niveles
  (año → mes → tránsito/transporte → mes otra vez).
- **Descarga con reCAPTCHA (nuevo, observado el 2026-12-03).** Todo enlace
  del repositorio (`loader.php?lServicio=Tools2&lTipo=descargas&lFuncion=descargar&idHash=…`
  y `descargar.php?idFile=…`) responde `302` a
  `…lFuncion=validar&reqId=…`: una página "Para consultar el documento valida
  que no eres un robot" con **reCAPTCHA v2**. Por la regla del paso 2 de la
  guía, **no se intenta saltar**: el repositorio queda fuera.

**Cómo lo resuelve este diseño:** no se toca el repositorio Nexura. Se leen
sólo los dos buscadores nuevos, que son tablas con número, tipo, fecha
`AAAA-MM-DD` y PDF directo en `/info/mintransporte/media/anexos/`, sin
captcha. El ruido que queda en ellos (tipo mal puesto, filas de tutelas,
filas repetidas por re-carga, números mal digitados) se trata con reglas
explícitas (ver "Casos raros").

## Objetivo

Familia de scraper nueva `mintransporte`, desde lo que publican los
buscadores nuevos (junio de 2024 para actos, abril de 2024 para conceptos;
el piso general de 2015 se mantiene pero no hay nada anterior en ellos,
salvo 2 resoluciones de 2023).

| Sección | Listado | tipo | título | Filas desde 2015 |
|---|---|---|---|---|
| Resoluciones | `POST /loader.php?lServicio=Normatividad&lFuncion=Actos` | `Resolución` | `R_MT_{número}_{año}` | 1.036 (2 de 2023, 355 de 2024, 371 de 2025, 308 de 2026) |
| Circulares | mismo buscador | `Circular` | `C_MT_{número}_{año}` | 3 (una por año) |
| Decretos | mismo buscador | `Decreto` | `D{número:04d}{año%1000:03d}` (código común) | 5 (3 de 2024, 2 de 2025) |
| Conceptos jurídicos | `POST /loader.php?lServicio=Normatividad&lFuncion=Conceptos` | `Concepto` | `CTO_MT_{radicado de salida}_{año}` | 5.073 únicos por año de consulta (1.278 de 2024, 1.556 de 2025, 2.239 de 2026) |

(Conteos del 2026-12-03, ya sin las filas descartadas; 2026 llega al
30-nov para actos y al 1-dic para conceptos.)

Familia **con anexos** (`_A01`, `_A02`…) en Resoluciones: la columna
"Anexos" trae PDF adicionales en ~2 % de las filas (85 archivos en total).
Sin actuaciones, sin `family_params`.

Lo que se gana frente a lo que se pierde: lo nuevo es una fuente limpia y
completa **desde mediados de 2024**. Las resoluciones 2015–junio 2024
(~2.600 filas), todas las circulares (~680 desde 2015, sólo ~1 por año pasa
al buscador nuevo), los decretos anteriores y los conceptos 2019–marzo 2024
(~2.000 por año) sólo están en el repositorio con reCAPTCHA (pregunta 2).

## Construcción del sitio

- **Nexura** (CMS colombiano, el mismo de `minenergia`), detrás de nginx.
  Cookies `nexuraSID` (sesión PHP) y `cookiesession1`. TLS válido (Sectigo,
  cadena completa, `Verify return code: 0`) → **sin** `verify=False`. Sin
  WAF ni desafío de JavaScript en los listados ni en los PDF de
  `/info/…/anexos/`. El reCAPTCHA está **sólo** en las descargas del
  repositorio viejo, que no se usa.
- `robots.txt` prohíbe `/info` pero permite `*/media`, lo que cubre
  `/info/mintransporte/media/anexos/*.pdf`.
- **Buscadores nuevos:** la página (`GET /normatividad/actos/` o
  `/normatividad/conceptos/`) trae un formulario con un `sxToken` oculto
  y, sin enviar nada, la tabla del **año en curso**. Para otro año se hace
  `POST` a `loader.php?lServicio=Normatividad&lFuncion=Actos` (o
  `…&lFuncion=Conceptos`) con el `sxToken` de esa página y la misma
  `requests.Session()` (cookie `nexuraSID`). **Sin el token responde 200 con
  la tabla vacía**, en silencio: por eso una respuesta sin filas para un año
  que debería tener se avisa (ver Pruebas). Un token por `POST`: se pide la
  página antes de cada uno.
  - Actos: `desdeVigencia=<año>&hastaVigencia=<año>` (los demás campos
    vacíos; sin marcar tipos = todos los tipos).
  - Conceptos: `vigencia=<año>&descriptor=`.
- **Sin paginación:** la tabla (`table#tableActos`, la pagina DataTables en
  el navegador) llega **completa** en el HTML: actos 2025 = 375 filas en
  540 KB; conceptos 2026 = 2.287 filas en 2,1 MB (≈ 1-3 s). Una petición
  por (sección, año).
- **Año del filtro ≠ año de la fecha.** El "año de vigencia" del buscador es
  el de la carga: la búsqueda de 2025 trae la resolución
  `20243040064985` expedida el 2024-12-30; la de 2026 trae la
  `20253040053005` del 2025-12-23. Se consulta cada año desde
  `fini.year` hasta `min(ffin.year + 1, año actual)` y se filtra por la
  fecha de la fila.

Columnas de **Actos** (`Epígrafe | Tema | N.º de Acto | Tipo de acto |
Fecha de expedición | Fecha de publicación en diario oficial | N.º Diario
Oficial | Anexos`):

```html
<tr><td><div class="view_file"><i class="fa fa-download"></i>
  <a href="/info/mintransporte/media/anexos/owFSxzGX.pdf" target="_blank">Por la cual se prórroga de la modalidad de teletrabajo …</a></div></td>
<td>Prórroga Teletrabajo</td>
<td>20263040001465                     </td>
<td>Resolucion</td><td>2026-01-16</td><td></td><td></td><td></td></tr>
```

Columnas de **Conceptos** (`id | Descriptor | Radicado de entrada |
Radicado de salida | Fecha Emisión | Tema | Entidad Autora | Anexo`); el PDF
es el enlace del radicado de salida:

```html
<tr><td>3014</td>
<td>TRANSITO – ABANDONO DE VEHÍCULOS - Ley 1480 del 2011. Radicado No. 20253031553952 …</td>
<td>20253031553952</td>
<td><div class="view_file"><a href="/info/mintransporte/media/anexos/pr7Q7kCa.pdf">20261340002761</a></div></td>
<td>2026-01-05</td><td>Transito</td><td>Ministerio de Transporte</td><td></td></tr>
```

### Descarga

- `GET https://mintransporte.gov.co/info/mintransporte/media/anexos/<8 caracteres>.pdf`:
  `200`, `application/pdf`, `Content-Length`, `ETag`, `Last-Modified`;
  sin sesión, sin `Referer`. El nombre aleatorio es **estable** (el mismo en
  todas las consultas). `link = {"url": <absoluta>, "method": "GET"}`.
- `HEAD` funciona → `checks_for_republication = True` (por defecto).
- Tamaño: conceptos ~100-200 KB; resoluciones 0,1-1,5 MB (muestras).

## Fechas y filtro

- Fecha de expedición (actos) / emisión (conceptos), siempre `AAAA-MM-DD`.
  `f_public = f_providencia` = esa fecha (el buscador no da fecha de
  publicación; la del Diario Oficial sólo aparece en 201 de 1.049 actos).
  `filters_by_publication_date = False`.
- **Años mal digitados en conceptos** (11 de 5.177): `0024-02-01`,
  `0204-…`, `5024-12-19`, `0025-12-01`, `2206-11-09`. Regla: si el año de la
  fecha no está entre 2015 y el año actual, se reemplaza por el **año de la
  consulta** (conservando mes y día) y se avisa. Si mes/día tampoco son
  válidos → fila omitida con aviso.
- Filtro `fini <= fecha <= ffin`, piso 2015.
- **Retraso de carga:** días a semanas (vigencia de carga vs. expedición en
  la frontera de año). Cada corrida lee el año entero con una petición, así
  que mirar atrás es gratis: **`scheduled_min_lookback_days = 60`**.
- **Identidad:** `doc_id_uses_publication_date = False` (`doc_id` = enlace),
  como `dps`/`minsalud`: si el ministerio corrige la fecha mal digitada, el
  mismo PDF no entra como nuevo.
- **Salud:** resoluciones salen casi a diario y conceptos a diario; no hace
  falta `alerta_margen_dias` (se revisa tras la corrida real). Circulares y
  decretos son tan escasos que no cuentan para la alerta, que es por fuente.

## Número y nombre canónico

- **Sigla `MT`** (pregunta 5). Es la que usa el ministerio ("Directorio
  Funcionarios MT", "Listado de Resoluciones MT") y no choca con `MTRA`
  (MinTrabajo) ni con `SPT` (Supertransporte).
- **Clase del acto por el número, no por la columna "Tipo".** La columna se
  equivoca (5 resoluciones marcadas "Decreto", un anexo marcado "Otros").
  El número es el radicado de Orfeo de 14 cifras, cuyo **último dígito es el
  tipo de radicado**: `…5` = resolución (1.033 filas), `…7` = circular
  (`20254000000777`). Reglas, en orden:
  1. 14 cifras terminadas en `5` → `Resolución`.
  2. 14 cifras terminadas en `7` → `Circular`.
  3. Tipo "Decreto" con número de 1-4 cifras distinto de `0` → `Decreto`
     (1089, 1206 y 1469 de 2024; 402 de 2025).
  4. Lo demás se toma de la columna "Tipo" (Resolución/Circular/Decreto) y
     el título queda **sin verificar** (ver Casos raros).
- **Número tal cual** (regla del administrador del 2026-11-26 para ADRES,
  DPS y Función Pública): sin quitar ni poner ceros.
  `20263040001465` → `R_MT_20263040001465_2026`; circular `58` de 2024 →
  `C_MT_58_2024`.
- **Decretos:** `codigo_ley_decreto("D", número, año)` →
  `D1089024`, como todos los ministerios; entran a la dedup entre fuentes
  (ver Integración).
- **Conceptos:** `CTO_MT_{radicado de salida}_{año}` →
  `CTO_MT_20261340002761_2026` (el radicado de salida es el número del
  oficio-respuesta, 14 cifras terminadas en `1`; prefijos `1340`/`1341` =
  Oficina Asesora Jurídica). Formato parecido a `CTO_MSPS_{rad}_{año}` de
  `minsalud` (pregunta 6). `detalle` = descriptor.
- **Anexos:** los PDF de la columna "Anexos" → `_A01`, `_A02`… en el orden
  del sitio (el máximo visto: 10 en una fila de 2025).
- `detalle` = epígrafe (actos) o descriptor (conceptos); el tema va también
  al detalle entre corchetes.
- `save_path = storage_path(_SOURCE, fecha, tipo, f"{title}(extension)")`.

## Casos raros del sitio

| Caso (visto el 2026-12-03) | Qué se hace |
|---|---|
| Tipo "Otros" con tutelas (`500320241006400` "Acción de tutela", `3164818488` "TUTELA SEBASTIAN SERNA") | No son actos del ministerio: se **descartan** con aviso. Regla: tipo "Otros" y número que no es radicado de resolución/circular → descarte. |
| Fila "ANEXO Por la cual…" (tipo "Otros") con el **mismo número** que una resolución (`20243040032425` de 2024) | Se trata como **anexo** de esa resolución (`_A01`…), no como documento propio. |
| Mismo número dos veces, mismo archivo re-subido (`20243040036405`: mismo tamaño 140.711 B) | Dedup por (clase, número): queda la primera fila, aviso. |
| Mismo número dos veces con PDF distinto (`20253040032505`: 361 KB y 374 KB; uno con comillas en el epígrafe) | Igual: se queda la primera (orden del sitio) y se avisa con los dos enlaces. |
| Número mal digitado: 13 cifras (`2025304002955`, `2025304005265`), 15 cifras (`202043040042955`, `202530400010225`) | Título con el texto tal cual (`R_MT_2025304002955_2025`), `title_unverified=True` y aviso. No se "corrige" el número. |
| Número `0` o de 1 cifra (`2` de 2024; resolución `0` y circular `0` de 2026; decreto `0` de 2025, el de la conmoción interior del Catatumbo) | Sin número real: título descriptivo `R_MT_SN_{fecha AAAAMMDD}` (o `C_`/`D_`…), `title_unverified=True`, aviso. El decreto sin número **no** usa el código común (no habría con qué deduplicar). |
| Conceptos con el mismo radicado de salida dos veces (37 en 2024, 19 en 2025, 48 en 2026; PDF re-subido, a veces con 4 bytes de diferencia) | Dedup por radicado de salida: se queda el `id` menor, aviso agregado ("N conceptos repetidos"), no uno por fila. |
| Radicado de salida que no es un número (texto de la ley pegado, un nombre propio, `2025… *2025…*` con dos radicados) | Si hay un radicado de 14 cifras dentro, se toma el primero; si no, título `CTO_MT_SN_{id}_{año}` sin verificar y aviso. |
| "Entidad Autora" vacía (141 conceptos de 2024) | Se acepta: todos los conceptos del buscador son de la Oficina Jurídica del ministerio. Si algún día aparece otra entidad, la fila se descarta con aviso. |
| Respuesta de un año sin filas | Si el año es el actual o el anterior → aviso "posible token/sesión inválidos" (el `POST` sin token devuelve tabla vacía, no error). |

## Volumen esperado

| Sección | 2023 | 2024 | 2025 | 2026 (a nov) | Total |
|---|---|---|---|---|---|
| Resoluciones (+ anexos) | 2 | 355 | 371 | 308 | 1.036 (+~85 anexos) |
| Circulares | | 1 | 1 | 1 | 3 |
| Decretos | | 3 | 2 | | 5 |
| Conceptos (únicos) | | 1.278 (abr-dic) | 1.556 | 2.239 | 5.073 |

Corrida completa: ~6.200 PDF, del orden de **1,5-2 GB**; 6 peticiones de
listado (3 años × 2 secciones, cada una con su `GET` de token). La descarga
domina: ~6.200 GET; con el ritmo del worker, algo más de una hora. Corrida
diaria: 4 peticiones de listado, ~10 conceptos y 1-3 resoluciones nuevas.

**Contenido de las resoluciones:** ~60 % son actos de personal de la propia
planta (286 "Nombramiento", 70 "Teletrabajo", encargos, derogatorias de
nombramientos). Son actos del ministerio y no son ruido técnico, pero sí
pesan en volumen (pregunta 3). El resto: peajes y tarifas, cierres
fluviales, categorización de vías, zonas diferenciales, rutas, etc.

## Fuera de alcance (v1)

- **Repositorio Nexura `/documentos/…`** (todo lo anterior a 2024 y todas
  las circulares): descargas tras **reCAPTCHA v2**. No se salta (regla de la
  guía). Lo que se pierde, contado el 2026-12-03 (filas del listado, desde
  2015): resoluciones 2015-2023 = 2.452 (460, 550, 194, 146, 122, 115, 153,
  363, 349) + 222 de enero-junio 2024 (mal guardadas en "Decretos 2024");
  Resoluciones Direcciones Territoriales (desvinculaciones de vehículos,
  actos particulares) ≈ 1.350; circulares ≈ 680 (2015-2026, de ellas ~194
  de 2024-2026); decretos ≈ 44; conceptos 2019-mar 2024 ≈ 2.000 por año
  (muestra: diciembre 2023 = 202). Pregunta 2.
- Notificaciones por aviso, notificaciones de cobro coactivo y
  disciplinarias, avisos fluviales, sentencias y tutelas (aunque aparezcan
  bajo "Normatividad").
- Proyectos de actos administrativos (`/normatividad/proyectos/`), agenda
  regulatoria, boletines jurídicos (también tras captcha).
- Compilaciones: Decreto Único Reglamentario 1079 de 2015 (DUR) y
  Resolución Única Compilatoria de Tránsito (RUCT): son páginas de
  publicaciones con versiones de un mismo texto, no actos nuevos.
- Normogramas (`.xlsx`), leyes y directivas presidenciales.
- Reglamentos técnicos (página de publicaciones aparte).

### Relación con Supertransporte

`supertransporte` (Superintendencia de Transporte, sigla `SPT`) es **otra
entidad** con otro sitio (WordPress). Coincidencias posibles: circulares
**conjuntas** MinTransporte–Supertransporte (p. ej. planes de seguridad vial
de temporada) y, en el futuro, resoluciones conjuntas. Saldrían en las dos
fuentes con distinta sigla (`C_MT_…` y `C_SPT_…`); no se deduplican (cada
entidad publica su copia), igual que hoy con otras fuentes. En la
práctica, casi todas las circulares de MinTransporte están en el
repositorio con captcha, así que el solape en v1 es ~0. Los decretos
firmados por MinTransporte no están en `supertransporte` (allí se dejaron
fuera las leyes y decretos).

## Integración

**Archivos nuevos:** `core/scrapers/families/mintransporte.py`
(`@register_family("mintransporte")`), `tests/families/test_mintransporte.py`.

**Archivos que se tocan:** `core/scrapers/families/__init__.py`,
`core/seed.py` (`_SOURCE = "Ministerio de Transporte"`, `family_params={}`;
en `_FAMILIES`: "Ministerio de Transporte" con descripción "Resoluciones,
circulares, decretos y conceptos jurídicos del Ministerio de Transporte
desde 2024"), `tests/test_seed.py` (conteos), ficha en
`docs/guia-despliegue-sistemas.md`.

**Fuente ya existente en producción (pausada):** el reporte mensual la cita
como fuente con `active == false`. Hay que confirmar con el administrador
(pregunta 1) qué `family_key` y `name` tiene esa fila: si coinciden
(`mintransporte` / un nombre distinto), `create_source_if_missing` no
creará otra, pero la fila seguirá **inactiva** y apuntando a lo que tuviera
antes. Hay que decidir si se reactiva a mano y si sus documentos viejos (si
los hay) se borran o se conservan.

**Cambio fuera de la familia (propuesto):** agregar `"mintransporte"` a
`_MINISTERIO_FAMILIES` en `core/db/repository.py`, como los otros
ministerios, para que sus decretos (`D…`) se deduplican contra los ya
guardados en ministerios, DPS y Función Pública, en los dos sentidos. Los
backfills que usan ese conjunto (`core/backfill_leyes_decretos.py`,
`core/backfill_directiva_prefix.py`) no encontrarían nada que renombrar en
esta fuente (los títulos ya nacen en el formato nuevo y no hay directivas).
`minsalud` hoy **no** está en el conjunto; se deja como está.

Sin migración Alembic. En producción: `python -m core.seed` una vez.

## Pruebas

`tests/families/test_mintransporte.py`, con `responses` y fragmentos reales
del HTML de los dos buscadores:

1. Token: se lee `sxToken` del `GET` y se envía en el `POST` con la misma
   sesión; sin token en la página → aviso y la sección se salta.
2. Lectura de la tabla de actos (columnas, enlace absoluto, anexos) y de
   conceptos (enlace en la celda del radicado de salida).
3. Clase por número: `…5` → Resolución aunque la columna diga "Decreto";
   `…7` → Circular; decreto `1089` → `D1089024`; tutelas "Otros" →
   descartadas con aviso.
4. Títulos: `R_MT_20263040001465_2026`, `C_MT_58_2024`,
   `CTO_MT_20261340002761_2026`; 13 y 15 cifras → tal cual y sin verificar;
   número `0` → `R_MT_SN_20260205` sin verificar.
5. Fila "ANEXO …" con el número de otra resolución → `_A01` de esa
   resolución; columna Anexos con 3 PDF → `_A01`…`_A03`.
6. Dedup: actos con el mismo número (queda la primera, aviso); conceptos
   con el mismo radicado (queda el `id` menor, un aviso agregado).
7. Fechas: año mal digitado en conceptos (`5024-12-19` consultando 2024 →
   `2024-12-19` con aviso); fecha ilegible → omitida con aviso; resolución
   de 2024-12-30 que llega en la consulta de 2025 entra con su fecha.
8. Años consultados: de `fini.year` a `min(ffin.year+1, año actual)`;
   filtro por fecha; piso 2015; `scheduled_min_lookback_days == 60`;
   `doc_id_uses_publication_date is False`.
9. `stop_event`, `limit`, una sección que falla (aviso y sigue), año actual
   sin filas → aviso de sesión/token.
10. Dedup de decretos entre fuentes (`tests/test_tasks.py`): un `D…`
    guardado en otro ministerio no se vuelve a bajar desde `mintransporte` y
    al revés.

## Preguntas para el usuario / administrador

1. **Fuente pausada existente:** ¿qué `family_key`/`name` tiene hoy la fila
   "MinTransporte" inactiva en producción y tiene documentos? ¿Se reactiva
   esa fila con la familia nueva o se crea una limpia (y qué se hace con lo
   viejo)?
2. **Repositorio con reCAPTCHA:** se propone dejar fuera todo lo anterior a
   junio de 2024 (≈ 2.700 resoluciones, ≈ 680 circulares, conceptos
   2019-2024) porque su descarga exige resolver un reCAPTCHA. ¿Se acepta
   la fuente "desde 2024", o se prefiere pedir al ministerio otra vía (datos
   abiertos, SUIN-Juriscol) antes de activarla?
3. **Actos de personal:** ~60 % de las resoluciones son nombramientos,
   encargos y teletrabajo de la planta. ¿Se traen todas (propuesto: son
   actos del ministerio) o se filtran por la columna "Tema"
   (Nombramiento/Teletrabajo/Encargo…)? Filtrar dejaría ~410 resoluciones
   en vez de ~1.036.
4. **Conceptos:** son ~5.000 (≈ 2.200 al año y creciendo), casi todos
   respuestas a consultas de tránsito y transporte. ¿Entran en v1
   (propuesto) o se dejan para después?
5. **Sigla `MT`:** ¿se aprueba? (Alternativas: `MINTRANSPORTE`, `MTTE`.)
6. **Título de conceptos:** `CTO_MT_{radicado}_{año}` (propuesto, con año
   como manda la guía, aunque el radicado ya lo trae) o
   `CTO_MT_{radicado}` sin año (como `supertransporte`).
7. **Números mal digitados y sin número:** ¿se acepta el título tal cual
   con "sin verificar" (propuesto) en vez de intentar corregir con el PDF?
8. **Dedup de decretos:** ¿se agrega `mintransporte` a
   `_MINISTERIO_FAMILIES` (propuesto) para que sus decretos no se dupliquen
   con los de otros ministerios?
9. **Resoluciones de 2023 en el buscador nuevo** (2 filas, expedidas en
   julio de 2023): ¿entran (propuesto, están sobre el piso de 2015) o se
   corta en junio de 2024 para que la fuente tenga un inicio limpio?
