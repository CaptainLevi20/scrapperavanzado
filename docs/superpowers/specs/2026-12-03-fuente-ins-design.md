# Fuente Instituto Nacional de Salud (INS) — diseño

**Fecha:** 2026-12-03
**Entidad:** Instituto Nacional de Salud (`ins`, sigla propuesta `INS`)
**Estado:** pendiente de aprobación del administrador.

> La página que dio el usuario (`https://www.ins.gov.co/Normatividad/inicio`)
> es un **menú**, no un listado: es la portada del subsitio SharePoint
> `/Normatividad`, con enlaces a páginas `Paginas/<sección>.aspx`. Cada una de
> esas páginas es una **vista de lista de SharePoint** (`ListViewWebPart`,
> agrupada por la columna *Año*) sobre una **biblioteca de documentos** del
> mismo subsitio (`/Normatividad/Resoluciones`, `/Normatividad/Circulares`…).
> Las bibliotecas se leen enteras y sin sesión por la **API REST de
> SharePoint**, igual que en `minsalud`.
>
> **Hallazgo principal:** el subsitio es el **normograma** del INS (lo que le
> aplica), no sólo lo que el INS expide. Las bibliotecas mezclan actos
> propios con resoluciones del Ministerio de Salud, del Ministerio del Trabajo,
> de MinEnergía (RETIE), circulares de la CNSC, del DAFP, de la CGR, acuerdos
> del AGN, etc. Sólo una parte trae en el nombre del archivo una marca de la
> entidad que la expidió. Y **ninguna biblioteca tiene columna de fecha**: sólo
> el *Año* y la fecha de subida (`Created`). Las dos cosas condicionan el
> alcance (preguntas 1 y 2).

## Objetivo

Familia de scraper nueva `ins`, desde **2015** (año del documento).
Propuesta de alcance (pregunta 1):

| Sección | Página → biblioteca | tipo | título | Archivos desde 2015 | Con marca de otra entidad en el nombre |
|---|---|---|---|---|---|
| Resoluciones | `/Normatividad/Paginas/resoluciones.aspx` → `/Normatividad/Resoluciones` | `Resolución` | `R_INS_{número}_{año}` | 256 | 15 (y ~1/3 de las no marcadas también son externas, ver Casos raros) |
| Circulares | `/Normatividad/Paginas/circulares.aspx` → `/Normatividad/Circulares` | `Circular` | `C_INS_{número}_{año}` | 138 | 42 (más las `100-…` del DAFP sin marca); ~63 parecen del INS por su temática, la última de 2022 |
| Acuerdos (propuesto **fuera**) | `/Normatividad/Paginas/acuerdos.aspx` → `/Normatividad/Acuerdos` | `Acuerdo` | `A_INS_{número}_{año}` | 10 | casi todos son del AGN o la CNSC; propio, a lo sumo el `0003 de 2016` (Fondo Especial de Investigaciones) |

Familia sin anexos propios (salvo el caso raro del anexo técnico de la 1646
de 2018), sin actuaciones, sin `family_params`.

## Construcción del sitio

- **SharePoint Server on-premise** (`MicrosoftSharePointTeamServices:
  16.0.0.5095`, IIS 10, ASP.NET). Sin WAF, sin captcha, sin desafío de
  JavaScript, sin cookies obligatorias. **TLS válido**: cadena completa
  `*.ins.gov.co` → GoDaddy Secure CA G2 → GoDaddy Root G2 (`Verify return
  code: 0`). Sin `verify=False`.
- `robots.txt` prohíbe `/_layouts/`, `/_vti_bin/`, `/_catalogs/` y `/List/`;
  **no** prohíbe `/_api/`. No se usa `owssvr.dll` (está bajo `/_vti_bin/`).
- **API REST anónima** (familia modelo: `minsalud`):

  ```
  GET https://www.ins.gov.co/Normatividad/_api/web/GetList('/Normatividad/Resoluciones')/items
      ?$top=5000&$select=ID,FileLeafRef,FileRef,FSObjType,A_x00f1_o,Descripci_x00f3_n,Tem_x00e1_tica,Title,Created,Modified
  Accept: application/json;odata=nometadata
  ```

  Responde en 0,1-0,4 s (Resoluciones: 369 elementos, 198 KB; Circulares:
  194, 97 KB). Todo cabe en una página (`$top=5000`); se sigue
  `odata.nextLink` por si acaso, como `minsalud`. **Una petición por
  sección.** No hay carpetas (`FSObjType` siempre 0).
- **Columnas** (no son iguales en todas las bibliotecas: un `$select` con un
  campo que no existe devuelve `400`, así que cada sección lleva su lista de
  campos):

  | Biblioteca | Año | Epígrafe | Temática |
  |---|---|---|---|
  | Resoluciones | `A_x00f1_o` (Choice) | `Descripci_x00f3_n` | `Tem_x00e1_tica` |
  | Circulares | `A_x00f1_o` | `Descripci_x00f3_n` | `Tematica` (sin tilde) |
  | Acuerdos | `A_x00f1_o` | `Descripci_x00f3_n` | `Tem_x00e1_tica` |

  `Title` no sirve (casi siempre `"Resoluciones"` o vacío). **No hay número
  ni fecha** en columnas: el número sale del nombre del archivo
  (`FileLeafRef`).

| Dato | De dónde |
|---|---|
| tipo | la sección (biblioteca) |
| número | nombre del archivo (`RESOLUCIÓN 0243 DE 2026.pdf`) |
| año | `DE AAAA` del nombre del archivo; si no trae, columna *Año* |
| fecha de subida | `Created` (UTC → fecha de Bogotá) |
| fecha de expedición | casi nunca disponible (ver Fechas) |
| epígrafe (`detalle`) | `Descripci_x00f3_n` (y `Temática` si falta) |
| enlace | `https://www.ins.gov.co` + `quote(FileRef)` |

### Descarga

- `link = {"url": "https://www.ins.gov.co" + quote(FileRef), "method": "GET"}`.
  Responde `200`, `Content-Type: application/pdf`, `Content-Length`, `ETag`,
  `Last-Modified`. Los nombres con tildes y espacios funcionan con `quote`
  (probado con `RESOLUCIÓN 2465 DE 2016.pdf`).
- **`HEAD` funciona** con `Content-Length`: la revisión de republicación por
  tamaño sirve (`checks_for_republication = True`, por defecto).
- Muestra de 17 PDF: de 0,4 a 19 MB (mediana ≈ 1,1 MB). **8 de los 17 son
  escaneos sin capa de texto**: ni la fecha ni el número se pueden recuperar
  del contenido del PDF de forma fiable.

## Fechas y filtro

Ninguna biblioteca tiene fecha de expedición ni de publicación. Lo que hay:

| Fuente de la fecha | Resoluciones (256) | Circulares (138) |
|---|---|---|
| Fecha en prosa en la descripción o el nombre (`CIRCULAR 1000-0023 DEL 12 DE DICIEMBRE DE 2018`), del mismo año | 4 | 9 |
| `Created` del mismo año que el documento | 102 | 46 |
| `Created` del año siguiente | 49 | 39 |
| `Created` de años después (cargas masivas del normograma: 2018-02-19, 2023-06-21/26, 2023-07-03/04, 2024-06-09, 2025-04-01) | 101 | 44 |

Propuesta (pregunta 2):

- **`f_public` = `Created`** (fecha de subida al sitio, hora de Bogotá). Es lo
  único que siempre existe y es estable: SharePoint no la cambia si se
  reemplaza el archivo.
- **`f_providencia`** = fecha de expedición sólo cuando se lee en prosa
  (`core/fecha_es.parse_fecha_providencia_es` sobre descripción y nombre) y
  es del año del documento; si no, `None`. No se inventa una fecha.
- **Filtro de la ventana por `f_public` (`Created`)**, piso por **año del
  documento ≥ 2015**. Así la corrida diaria ve lo que se sube tarde: el INS
  sube con meses de retraso (`2068`, `2100` y `3461` de 2025 se subieron el
  2026-11-04; de lo subido desde 2024, 23 de 76 archivos son de un año
  anterior). Con un filtro por año del documento, la corrida diaria nunca los
  encontraría. Costo: una corrida manual "de 2018" devuelve lo **subido** en
  2018, no lo expedido en 2018 (se documenta en la ficha).
- `save_path`: carpeta por **año del documento**, no por fecha de subida
  (`storage_path(_SOURCE, f_providencia or f"{año}-01-01", tipo, …)`), para que
  una resolución de 2016 cargada en 2023 no quede en la carpeta de 2023.
- **Identidad:** `doc_id_uses_publication_date = False` (`doc_id` = sólo el
  enlace, como `minsalud`, `dps`, `icbf`).
- `scheduled_min_lookback_days = 7`: `Created` no se mueve, pero una lectura
  completa cuesta tres peticiones; un margen corto cubre corridas caídas.
- **Salud de fuentes:** el sitio sube a tandas (en Resoluciones, 2,5 meses sin
  nada entre el 21-08 y el 04-11-2026, y 3 meses entre enero y abril; Circulares no recibe nada desde
  junio de 2025). `alerta_margen_dias` alto, p. ej. **180**, o se fija tras la
  corrida real.

## Número y nombre canónico

- Número **tal cual lo escribe el INS** en el nombre del archivo, sin quitar
  ni poner ceros (regla del administrador del 2026-11-26 para ADRES, DPS y
  Función Pública): `RESOLUCIÓN 0243 DE 2026.pdf` → `R_INS_0243_2026`;
  `Res. 1029 de 2026.pdf` → `R_INS_1029_2026`; circular `027` →
  `C_INS_027_2017`; `CIRCULAR 1000-0023 DEL 12 DE DICIEMBRE DE 2018` →
  `C_INS_1000-0023_2018`.
- Lectura del nombre: `^(tipo)\s*[.]?\s*(INTERNA|EXTERNA|CONJUNTA( EXTERNA)?)?\s*(No\.?|N[º°]|№)?\s*(?P<num>\d[\d-]*)\s*(DE|DEL|de)?\s*…(?P<anio>(19|20)\d\d)`,
  con `tipo` = `RESOLUCI[OÓ]N|RESOLUC[IÍ][OÓ]N|Res\.?|CIRCULAR|ACUERDO`, sin
  importar mayúsculas. Variantes reales que debe aceptar:
  `RESOLUCIÓN1326 DE 2017`, `RESOLUCIÓN. 1572 DE 2019`, `RESOLUCION 1344 DE2020`,
  `RESOLUCÍÓN 3461 DE 2025` (tilde de más), `RESOLUCIÓN EXTERNA147 DE 2024`,
  `Res 0002 de 2026`, `Res. 1457 de 2025_20251205` (sufijo de fecha: el año es
  el de `de AAAA`, no el último número), `RESOLUCIÓN No. 0381 de 2023`,
  `CIRCULAR EXTERNA No. 0000006 DE 2016`, `CIRCULAR_EXTERNA_100-004 DE 2024`,
  `CIRCULAR EXTERNA 0045 2020` (sin `DE`).
- **Números que parecen años:** `RESOLUCIÓN 2068 DE 2025`, `1915 DE 2019`,
  `1963 DE 2017`, `2075 DE 2019`. El número es el primer grupo tras el tipo;
  el año es el que va después de `DE`. Hay prueba para esto.
- Año: el del nombre (`DE AAAA`). Si la columna *Año* dice otra cosa, manda
  el nombre y se avisa (casos: `RESOLUCION 7132 DE 2011` con Año 2016,
  `CIRCULAR EXTERNA 000011 DE 2020` con Año 2016).
- Para **comparar** números (dedup) se usa el valor entero: `0214` y `214`
  son el mismo. El título conserva el texto del primero (menor `ID`).
- Archivo sin número reconocible → se omite **con aviso** (no es un acto:
  `MANUALES INS COMPILADOS.pdf`, `MEMORIA JUSTIFICATIVA MANUAL INS.pdf`,
  `PROYECTO DE ACTO ADMINISTRATIVO - MANUAL INS.pdf`, todos de 2023).
- `detalle` = `Descripci_x00f3_n` en una línea; si está vacía, la temática.

## Casos raros del sitio

| Caso | Qué se hace |
|---|---|
| **Actos de otras entidades** con marca en el nombre: `RESOLUCIÓN EXTERNA MSPS 0380 DE 2020`, `RESOLUCIÓN 0182 DE 2017 - CGN`, `RESOLUCION 2075 DE 2019 - COMUNIDAD ANDINA`, `RESOLUCIÓN REGLAMENTARIA ORGÁNICA 0042 DE 2020 - CGR`, `Resolución 1857 de 2024 Ministerio del Trabajo-`, `CIRCULAR … - CNSC`, `CIRCULAR EXTERNA DAFP No. 100-…`, `CIRCULAR No. 01 DE 2019. PRESIDENCIA DE LA REPÚBLICA` | Propuesta: se omiten (contados en un solo aviso por sección). Marcas: `EXTERNA <sigla>`, `- <sigla>` al final, `CGR`, `CGN`, `CNSC`, `DAFP`, `MSPS`, `MINTIC`, `CCE`, `PGN`, `AGN`, `ANDJE`, `CGDI`, `SIIF`, `COMUNIDAD ANDINA`, `CONSEJO ASESOR`, `PRESIDENCIA`, `Ministerio`, `Comisión Nacional`, `REGLAMENTARIA ORGÁNICA`. Ojo: `RESOLUCIÓN EXTERNA 197 DE 2026` **sin** sigla puede ser del INS (el INS expide resoluciones "externas"); `EXTERNA` sola no excluye. |
| **Actos de otras entidades sin marca**: muestra de 14 resoluciones no marcadas: de las 6 con texto, 2 son del Ministerio de Salud (`0256 de 2016`, `0654 de 2023`) y 4 del INS; además, sin abrir el PDF, `2465/2016`, `1035/2022` (Plan Decenal), `3280/2018` (RIAS), `2492/2022` (etiquetado), `40117/2024` (RETIE), `3461/2025` (deroga resoluciones de MinTrabajo) son externas. Circulares: las `100-…` (DAFP), las `2018…/2019…` (radicados CNSC), `0025/0063/082 de 2022` (SG-SST, MinTrabajo) | **Sin regla automática fiable** (pregunta 1). Sin decisión, entrarían como `R_INS_…`, con el número de otra entidad. |
| Mismo número y año dos veces, mismo acto (`RESOLUCIÓN INTERNA 0214 DE 2023` y `RESOLUCIÓN 214 DE 2023`; `RESOLUCIÓN 1572 DE 2019` con Año 2016 y `RESOLUCIÓN. 1572 DE 2019`; `CIRCULAR EXTERNA 0045 2020` y `CIRCULAR 0045 DE 2020`) | Dedup por (sección, número entero, año): se queda el de menor `ID` y se avisa. |
| Mismo número y año, actos distintos de entidades distintas (`CIRCULAR EXTERNA 0051 DE 2015 - INS` y `… - MSPS`; `0006 DE 2020 - CGR` y `- CNSC`) | Se resuelve sólo si se excluyen los marcados; el `- INS` se trata como propio. |
| Anexo suelto: `RESOLUCIÓN 1646 DE 2018 - ANEXO TÉCNICO.pdf` (columna Año 2024; la resolución está aparte con Año 2018) | Se nombra `R_INS_1646_2018_A01` (anexo de la resolución, año del nombre). |
| Año del nombre < 2015 con columna ≥ 2015 (`7132 DE 2011`, `100-010 DE 2014`) | Manda el nombre: quedan fuera por el piso, con aviso. |
| PDF escaneado sin texto (≈ la mitad) | No afecta: número y año salen del nombre. `title_unverified` no ayudaría. |

## Volumen esperado (desde 2015, por año del documento)

| Sección | 2015 | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | Total |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Resoluciones (todas) | 12 | 15 | 21 | 24 | 17 | 41 | 16 | 25 | 33 | 35 | 10 | 7 | 256 |
| — con marca externa | | | 2 | | 1 | 11 | | | | 1 | | | 15 |
| Circulares (todas) | 20 | 23 | 13 | 11 | 13 | 25 | 11 | 8 | 4 | 9 | 1 | | 138 |
| — con marca externa | 5 | 4 | 2 | 3 | 8 | 13 | 7 | | | | | | 42 |
| — que parecen del INS (temática de vigilancia/redes/laboratorios) | 15 | 16 | 11 | 8 | 2 | 8 | 1 | 2 | | | | | 63 |
| Acuerdos (todos) | 2 | 2 | | 1 | 2 | 2 | | | | 1 | | | 10 |

Con la propuesta (excluir sólo lo marcado): **~240 resoluciones + ~90
circulares ≈ 330 PDF, ≈ 0,4-0,7 GB**, corrida completa de pocos minutos (los
PDF se bajan en 0,3-4,5 s). Corrida diaria: 2 peticiones de listado
(~300 KB) y casi siempre 0 PDF nuevos (el sitio sube ~1-5 archivos al mes, a
tandas).

## Fuera de alcance (v1)

- **Acuerdos** (10 desde 2015, casi todos del AGN y la CNSC) y
  **Decisiones** (1: Decisión 804 de 2015 de la Comunidad Andina): no son del
  INS. Se pueden sumar si el usuario los quiere (pregunta 3).
- **Leyes** (75 desde 2015) y **Decretos** (127): normas del Congreso y del
  Gobierno nacional. Si se quisieran, irían con el código común `D…`/`L…`
  de `core/naming.py` y el chequeo de dedup entre familias (como se aprobó
  para `dps` y `funcion_publica`).
- **Asuntos Jurídicos** (`/Normatividad/AsuntosJuridicos`, página
  "Respuestas a PQRSD", 530 archivos): 508 son **respuestas a peticiones
  anónimas** publicadas para notificar por aviso (`RESPUESTA RADICADO ANÓNIMO
  PQRSD INS-1-2026-05414`), no conceptos jurídicos. El resto: un fallo, una
  sentencia, un acta, una captura de pantalla.
- Lineamientos, guías y procedimientos (48 desde 2015: planes, directivas
  presidenciales, convenios), Políticas institucionales (17, repiten
  resoluciones ya listadas), Jurisprudencia (8), Procesos judiciales,
  Indicadores del comité de conciliación, Convocatoria 428, Decreto Único.
- `Normatividad/Documents/Normograma.xlsx` (el enlace del menú; la biblioteca
  `Documents` sólo tiene 2 PDF viejos).
- Subsitio `/Transparencia`: biblioteca `NOMBRAMIENTOS INS` (759 actos de
  personal) y listas "Normatividad Relacionada" (6 y 17 filas). Los
  "conceptos toxicológicos" de `/TyS` son un servicio a usuarios, no
  conceptos jurídicos.
- Circulares del INS posteriores a 2022: **no están en el sitio** (la
  biblioteca no recibe circulares propias desde 2022; los subsitios
  `/Direcciones/*` revisados no tienen bibliotecas de circulares; la búsqueda
  de SharePoint `/_api/search` responde `500`).
- Antes de 2015 (113 resoluciones, 56 circulares, 13 acuerdos).

## Integración

**Archivos nuevos:** `core/scrapers/families/ins.py`
(`@register_family("ins")`), `tests/families/test_ins.py`.

**Archivos que se tocan:** `core/scrapers/families/__init__.py`,
`core/seed.py` (`_SOURCE = "Instituto Nacional de Salud"`, `family_params={}`),
`tests/test_seed.py` (conteos), ficha en `docs/guia-despliegue-sistemas.md`.

Sin cambios fuera de la familia. Sin migración Alembic. En producción:
`python -m core.seed` una vez.

**Sigla `INS`:** no la usa ninguna otra fuente como entidad. `procuraduria`
usa `INS` como **prefijo de tipo** (instructivo: `INS_PGN_…`), en la primera
posición del título; aquí va en la segunda (`R_INS_…`), así que no chocan,
pero se menciona por si se prefiere evitar la ambigüedad (pregunta 4).

## Pruebas

`tests/families/test_ins.py`, con `responses` y JSON real de `_api`:

1. Nombre → (número, año) para cada variante de la lista de Número, incluidos
   los números que parecen años (`2068 DE 2025`), `Res. 1457 de 2025_20251205`
   y `CIRCULAR EXTERNA 0045 2020`.
2. Número tal cual: `0243` → `R_INS_0243_2026`; `117` → `R_INS_117_2026`;
   `1000-0023` → `C_INS_1000-0023_2018`.
3. Año del nombre contra columna *Año*: manda el nombre, con aviso; año del
   nombre < 2015 → fuera.
4. Exclusión de externos marcados (`EXTERNA MSPS`, `- CNSC`, `DAFP No.`,
   `Ministerio del Trabajo`) y **no** exclusión de `RESOLUCIÓN EXTERNA 197 DE
   2026` ni de `… - INS`.
5. Archivo sin número → omitido con aviso; dedup por número entero (`0214`/`214`)
   con aviso; anexo `1646 DE 2018 - ANEXO TÉCNICO` → `_A01`.
6. Fechas: `f_public` = `Created` en hora de Bogotá (un `Created` de las
   02:00Z cae el día anterior); `f_providencia` desde prosa sólo si es del año;
   si no, `None`; `save_path` en la carpeta del año del documento.
7. Filtro por `Created` y piso por año; `doc_id_uses_publication_date is False`;
   `scheduled_min_lookback_days == 7`; `alerta_margen_dias`.
8. `$select` propio por biblioteca (Circulares con `Tematica`); `odata.nextLink`;
   respuesta sin `value` → error de la sección, aviso y sigue con la otra;
   `stop_event`, `limit`.

## Preguntas para el usuario / administrador

1. **Actos de otras entidades.** El "Normatividad" del INS es un normograma.
   ¿Qué se trae?
   - **(a) Propuesta:** Resoluciones y Circulares, excluyendo sólo lo que trae
     marca de otra entidad en el nombre (15 resoluciones, ~42 circulares).
     Quedan dentro, como `R_INS_…`, unas cuantas decenas de resoluciones del
     Ministerio de Salud y otras sin marca (≈ 1/3 de una muestra), y
     circulares del DAFP/CNSC/MinTrabajo sin marca.
   - (b) Lo mismo más una **lista fija de exclusiones** armada a mano durante
     la implementación, abriendo el PDF de cada archivo histórico (~330; la
     mitad son escaneos). Más limpio, pero hay que mantenerla para lo nuevo.
   - (c) Todo el normograma tal cual, sin excluir nada.
   - (d) No integrar la fuente: lo propio del INS es poco (≈ 15-30
     resoluciones al año, sin circulares propias desde 2022) y sin fecha.
2. **Fecha.** No hay fecha de expedición. ¿Se acepta `f_public` = fecha de
   subida al sitio (`Created`) para el filtro, `f_providencia` sólo cuando se
   lee en el texto (si no, vacía) y carpeta por año del documento? La
   alternativa (fecha de respaldo 1-ene/31-dic del año, como `minsalud`)
   haría que la corrida diaria no viera las subidas tardías.
3. **Acuerdos y Decisiones:** ¿quedan fuera (propuesto) o se traen?
4. **Sigla `INS`:** ¿se aprueba, sabiendo que `procuraduria` usa `INS` como
   prefijo de tipo (instructivo)?
5. **Piso:** ¿2015 (propuesto), por año del documento?
6. **Circulares recientes:** el sitio no publica circulares propias del INS
   después de 2022. ¿El usuario sabe dónde las publica ahora (si es que lo
   hace), o se acepta que la sección quede casi sin novedades?
