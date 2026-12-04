# Fuente Agencia Nacional de Defensa Jurídica del Estado (ANDJE) — diseño

**Fecha:** 2026-12-03
**Entidad:** Agencia Nacional de Defensa Jurídica del Estado (`defensa_juridica`, sigla propuesta `ANDJE`)
**Estado:** pendiente de aprobación del administrador. **Hay una pregunta
que bloquea todo** (pregunta 1, `robots.txt`): mientras no se resuelva, la
recomendación es **pausar** la fuente como se hizo con Minhacienda y
Superservicios, aunque técnicamente es viable.

> El enlace que dio el usuario
> (`https://www.defensajuridica.gov.co/normatividad/`) es un **menú**, no un
> listado: cinco íconos que llevan a *Normas externas*, *Normas internas*,
> *Circulares externas*, *Circulares conjuntas* y *Directivas externas*. Los
> listados reales son **categorías de entradas (posts) de WordPress**, que
> se leen por la API REST (`/wp-json/wp/v2/posts?categories=<id>`).
>
> El sitio se **migró de SharePoint a WordPress entre octubre de 2025 y
> mayo de 2026**. La migración dejó miles de enlaces rotos (al SharePoint
> viejo y al host `sdje.defensajuridica.gov.co`, que ya no existe en DNS) y
> una categoría **"Intranet"** con ~7.900 resoluciones cuyas páginas piden
> iniciar sesión. Ver "Construcción del sitio" y "Fuera de alcance".

## Objetivo

Familia de scraper nueva `defensa_juridica`, desde **2015** (año de
expedición). Propuesta de alcance v1 (sujeta a las preguntas 1-4):

| Sección | De dónde (categoría WP, id) | tipo | título | Filas desde 2015 | Con PDF descargable |
|---|---|---|---|---|---|
| Circulares externas | `/category/circulares-externas/` (32) + las circulares de `/category/comunidad-juridica/lineamientos/` (485) | `Circular externa` | `CE_ANDJE_{número}_{año}` | 129 (126 + 3 que sólo están en Lineamientos) | ~115 |
| Resoluciones Dirección General | `/category/normas-internas/resoluciones-direccion-general/` (35) | `Resolución` | `R_ANDJE_{número}_{año}` | 144 (la última es de julio de 2025) | 144 |
| Circulares conjuntas | página `/circulares-conjuntas/` (HTML, 2 enlaces) | `Circular conjunta` | `CJ_ANDJE_{número}_{año}` | 2 (2015 y 2018) | 2 |

**Resoluciones Dirección General es una selección** (las de interés
general: delegaciones, comités, manual de funciones, planta…), no todo lo
que expide la ANDJE: 144 desde 2015 y **ninguna de 2026**. La serie
completa (~900 por año) está en la categoría "Intranet" (pregunta 2).

Familia **con anexos** (`_A01`, `_A02`) cuando un post trae varios PDF; sin
actuaciones, sin `family_params`.

## Construcción del sitio

- **WordPress** (tema Bridge + Elementor, Yoast SEO) detrás de **Azure
  Front Door** (`x-azure-ref`, `x-cache: TCP_MISS`, `cache-control:
  max-age=120`). **Sin WAF, sin captcha, sin desafío de JavaScript**: `curl`
  plano y `requests` reciben 200 en todo. Respuestas de 1,1-1,9 s (una de
  4,5 s).
- **TLS válido**: `*.defensajuridica.gov.co` → Sectigo Public Server
  Authentication CA OV R36 → Root R46 → USERTrust (cadena completa, vence
  2027-05-15). Sin `verify=False`.
- **API REST de WordPress, parcialmente abierta:**

  | Endpoint | Estado |
  |---|---|
  | `/wp-json/` (índice) | 403 `rest_forbidden` ("La API REST no está disponible públicamente") |
  | `/wp-json/wp/v2/categories`, `/documento`, `/tipo_documento`, `/coleccion` | 403 |
  | `/wp-json/wp/v2/posts` | **200** (10.333 posts) |
  | `/wp-json/wp/v2/pages` | 200 |
  | `/wp-json/wp/v2/media` | 200 (18.458 PDF) |

  Como `categories` está cerrado, los **ids de categoría** se sacaron de la
  clase `category-<id>` del `<body>` de cada página de categoría y se fijan
  como constantes en el código (32, 35, 485…). Si la ANDJE recrea una
  categoría, el id cambia: la sección vendría vacía y debe avisar (no
  fallar en silencio).
- **Listado** (familia modelo: `adr`/`dps` por la API de WordPress; aquí con
  `posts` en vez de `pages`):

  ```
  GET /wp-json/wp/v2/posts?categories=32&per_page=100&page=N
      &_fields=id,date,modified,link,title,categories,content
  ```

  Cabeceras `X-WP-Total` / `X-WP-TotalPages`. Circulares: 151 posts en 2
  páginas (118 KB + 58 KB); Resoluciones: 144 en 2 páginas; Lineamientos: 8
  en una. **Toda la sección en 2-3 peticiones**, así que cada corrida la lee
  entera.
- Cada post trae el **título** (`Circular Externa No.13 del 12 de noviembre
  de 2025`) y, en `content.rendered`, uno o varios enlaces al PDF:

  ```html
  <a href="/wp-content/uploads/2025/12/Circular-Externa-No.13-del-12-Noviembre-2025.pdf">…</a>
  ```

  Absolutos (`https://www.defensajuridica.gov.co/wp-content/uploads/…`) o
  relativos (`/wp-content/uploads/…`): se resuelven con `urljoin` contra
  `https://www.defensajuridica.gov.co/`.

| Dato | De dónde |
|---|---|
| tipo | la sección (no el título: hay `Circular 19 del 5 de julio de 2024` y `Circulas externa 16…` en Circulares externas) |
| número | título: primer número tras `No.`/`N°`/`N.º`/`No` o tras la palabra `Circular`/`Resolución` |
| fecha de expedición | título: `dd de <mes> [de] aaaa` |
| enlace(s) | `href` del `content` que apuntan a `/wp-content/uploads/` con extensión de documento |
| epígrafe | texto del `content` sin etiquetas, cuando lo hay (Lineamientos) |

- **PDF:** `200`, `application/pdf`, `Content-Length`, `ETag`,
  `Last-Modified`, sin `Content-Disposition` (la extensión sale del
  `Content-Type`). `HEAD` responde igual: la revisión de republicación por
  tamaño sirve (`checks_for_republication = True`, por defecto). **No se hizo
  un `HEAD` masivo** a los PDF por lo dicho en la pregunta 1; se probaron 4,
  de 0,2 a 8,7 MB.

### `robots.txt` (pregunta 1, bloqueante)

El `robots.txt` del sitio (reescrito tras la migración, comenta "SharePoint
heredado") dice:

```
Disallow: /wp-content/uploads/
Disallow: /category/
Disallow: /*/page/
Disallow: /intranet/
Disallow: /*?download=
```

**`/wp-content/uploads/` es donde están todos los PDF** de todas las
secciones. `/wp-json/` **no** está prohibido, así que el listado se puede
leer, pero el descargador tendría que bajar de una ruta prohibida. En el
proyecto se ha respetado `robots.txt` (Cámara de Comercio de Cartagena:
"no se usa: `robots.txt` prohíbe `/contenido.php`"). La regla parece
pensada para buscadores (va bajo un bloque de SEO junto a `/tag/`,
`/author/`, paginaciones y feeds), pero el texto es claro. **Se pide
decisión del administrador antes de programar**; mientras tanto la
recomendación es pausar.

## Fechas y filtro

- `f_public = f_providencia` = **fecha de expedición leída del título**.
  La fecha del post (`date`) **no sirve** como fecha principal:
  - En Circulares, 13 posts tienen fecha de post distinta a la del título:
    subidas días después (`04 del 17 de julio de 2026` → post del 21-07;
    `05 del 05 de agosto 2026` → 10-08), circulares viejas recargadas
    (`6 del 6 de julio de 2016` → post del 09-12-2025; `29 del 27 de
    noviembre de 2024` → 27-11-2025) y errores (`2 del 12 de enero de 2024`
    → post del 12-12-2024).
  - En Lineamientos, las circulares 16, 17 y 18 de diciembre de 2025 se
    publicaron el **27-03-2026** (3 meses después).
  - En Resoluciones, 6 posts con 1 día de diferencia.
- **Fallback:** si el título no trae fecha legible (las 5 circulares de
  2020 se titulan sólo `Circular 01`…`Circular 05`), se usa la **fecha del
  post** con aviso. Hoy son exactamente esas 5.
- Errores de digitación vistos en títulos (el lector debe tolerarlos o
  caer al fallback con aviso): `23 de3 marzo`, `del del 11`, `08de enero`,
  `096 dl 26`, `21 e febrero`, `5 de enro`, `20 octubre` (sin "de"),
  `05 de Agosto 2026` (sin "de"), `No 4. del`, `N.º`, `\xa0`, `​`.
- **Piso:** 2015. Filtro `fini <= fecha <= ffin`.
- **Retraso de carga:** de días a 3 meses. Como cada corrida lee la sección
  entera con 2-3 peticiones, mirar atrás no cuesta:
  **`scheduled_min_lookback_days = 120`**.
- **Identidad del documento:** `doc_id_uses_publication_date = False`
  (`doc_id` = sólo el enlace, como `dps`, `minsalud`, `icbf`). La fecha sale
  de texto libre del título; si la ANDJE corrige un `de3 marzo`, con la
  fecha dentro del `doc_id` el mismo PDF entraría como nuevo.
- **Salud de fuentes:** Resoluciones DG lleva 16 meses sin entradas
  (última: 24-07-2025); Circulares publica 5-30 al año, a tandas. Se fija
  `alerta_margen_dias` tras la corrida real; si Resoluciones sigue parada,
  la alerta saltaría siempre (pregunta 2).

## Número y nombre canónico

- Número **tal cual lo escribe la ANDJE**, sin quitar ni poner ceros
  (regla del administrador del 2026-11-26 para ADRES, DPS y Función
  Pública): `No.018` → `CE_ANDJE_018_2021`; `No. 05` → `CE_ANDJE_05_2025`;
  `1` → `CE_ANDJE_1_2026`; `Resolución No. 006` → `R_ANDJE_006_2015`.
- Para **comparar** (dedup) se usa el valor numérico: `02` y `2` son el
  mismo número.
- Año = el de la fecha del título (o del post, en el fallback).
- Prefijos que ya existen en el proyecto: `CE` (circular externa), `CJ`
  (circular conjunta), `R` (resolución). Sigla `ANDJE` (la que usa la
  entidad en su sitio y en sus títulos); no existe hoy en el repo.
- **Anexos:** si el post trae varios PDF de `/wp-content/uploads/`, el
  primero es el documento y los demás `_A01`, `_A02`… (12 posts en
  Circulares, 5 en Resoluciones). Hay posts con el **mismo PDF enlazado dos
  veces** (ícono + texto): se deduplica por URL dentro del post.
- `detalle` = texto del `content` sin el bloque de "Descargar".
- `save_path = storage_path(_SOURCE, fecha, tipo, f"{title}(extension)")`.

## Casos raros del sitio

| Caso | Qué se hace |
|---|---|
| Post sin PDF, sólo enlace a SUIN-Juriscol (12 circulares desde 2015: 2, 6, 7, 9, 13, 20, 22, 24 de 2015; 3 y 6 de 2016; 1 y 2 de 2017) | Se omite **con aviso**. No se baja de SUIN (otro sitio, HTML, no PDF). |
| Post sin ningún enlace (`Circular Externa No.14 del 27 de noviembre de 2025`; `Circular 14 de 2025 MGR Nacional` en Lineamientos) | Se omite con aviso. |
| Enlace roto por la migración: `http://circular_externa_14_2_jul_2015.pdf` (el archivo sí existe en `/wp-content/uploads/2025/12/`) | Se omite con aviso. **No** se adivina la ruta ni se busca en `/wp/v2/media` (pregunta 5). |
| Post que no es una circular dentro de Circulares (`-Instructivo para la creación del usuario MIGRACIÓN ARBITRAMENTOS`, 2018; `Acta de anulación de la circular externa No. 3`, 2015) | Título sin número/fecha de circular → se omite con aviso (pregunta 6). |
| La misma circular en Circulares externas y en Lineamientos (17 de 2024; 06 de 2025) | Dedup por (sección, valor numérico, año): gana Circulares externas; en silencio si el PDF es el mismo, con aviso si es distinto. |
| Circulares 16, 17 y 18 de 2025 **sólo** en Lineamientos | Entran como `Circular externa`. De Lineamientos sólo se toman posts cuyo título empieza por `Circular`; el resto (p. ej. `Lineamiento sobre el uso adecuado de los poderes…`) queda fuera (pregunta 4). |
| Título con año y post de otro año (`Circular Externa No.03 14 de junio de 2022`, post de 2023; `Circular Externa 2 del 12 de enero de 2024`, post de diciembre de 2024) | Manda el título. No se "arregla". |
| Número repetido en el mismo año con PDF distinto (hoy: `Circular externa No 02 – 24 de mayo de 2013`, dos posts, antes del piso) | Dedup por (sección, número, año), se queda el primero y se avisa. |
| Categoría "Normas internas" (33) | **No se usa**: sus 128 posts son copias viejas de Resoluciones DG y Acuerdos con enlaces al SharePoint antiguo (`/normatividad/normas-internas/resoluciones_2015/Lists/…`) que dan 404. Las 13 resoluciones desde 2015 que sólo están ahí (411/2020, 6 y 208/2019, 538/2017, 353/2016, 459-470/2015) no tienen PDF descargable. |

## Volumen esperado (desde 2015, por año del título)

| Sección | 2015 | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | Total |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Circulares externas (filas) | 23 | 9 | 4 | 6 | 6 | 5 | 4 | 3 | 17 | 29 | 15 + 3 | 5 | 129 |
| — sin PDF (SUIN / sin enlace / roto) | 9 | 2 | 2 | | | | | | | | 1 | | 14 |
| Resoluciones DG | 62 | 10 | 16 | 12 | 26 | 8 | 1 | 3 | 2 | 2 | 2 | 0 | 144 |
| Circulares conjuntas | 1 | | | 1 | | | | | | | | | 2 |

Corrida completa: **~260 PDF** (+ anexos), 5-6 peticiones de listado.
Corrida diaria: 5-6 peticiones de listado y 0-3 PDF nuevos. (Sin `HEAD`
masivo no hay tamaño total; las muestras son de 0,2 a 8,7 MB.)

## Fuera de alcance (v1)

- **Categoría "Intranet" (id 60, `/category/intranet/`): ~7.900
  resoluciones.** Es la serie completa de resoluciones de la ANDJE
  (2015: 452, 2016: 433, 2017: 546, 2018: 679, 2019: 544, 2020: 454,
  2021: 482, 2022: 853, 2023: 716, 2024: 934, 2025: 904, 2026: 881, al día:
  la 902 del 01-12-2026 se subió hoy). **No se propone usarla** sin
  autorización expresa (pregunta 2):
  - La página de cada post **redirige a `wp-login.php`**; el sitio la trata
    como contenido interno. `robots.txt` prohíbe `/intranet/`. Sólo se ve
    por la API REST de `posts`, que la expone (muy probablemente por
    descuido de configuración: el índice `/wp-json/` dice "no está
    disponible públicamente").
  - Aunque se autorizara: de 7.916 posts, **6.600 enlazan al SharePoint
    viejo** (`/nuestra-entidad-normatividad-resoluciones-lists-…pdf/`,
    404 en las 4 muestras), 113 no traen enlace y sólo **1.203 tienen PDF
    que baja** (874 de 2026, 240 de 2017, 87 de 2025). Los PDF viejos
    **sí están** en la biblioteca de medios (`/wp/v2/media?search=
    res_248_06_julio_2017` los encuentra, subidos en abril-mayo de 2026,
    a veces duplicados `-1.pdf`), pero sin relación con el post (`post:
    null`): habría que emparejarlos por nombre de archivo.
  - Errores de carga visibles: 16 PDF compartidos por varios números
    (867, 868 y 871 de 2026 enlazan el PDF de la 866; 878 el de la 874;
    680, 683 y 685 el de la 668…), 36 números repetidos en el mismo año.
  - Mezcla 15 posts que no son resoluciones (noticias, "Conoce la
    Circular…").
- **Conceptos de la Oficina Asesora Jurídica** (`/category/conceptos-oficina-asesora-juridica/`,
  id 18): 238 posts (2016-2026), pero **183 enlazan a
  `sdje.defensajuridica.gov.co`, que no resuelve en DNS**, y no aparecen en
  la biblioteca de medios. Sólo **42 tienen PDF** (34 de 2016). Otros 6
  enlazan `https://sdje…/wp-content/uploads/…` y bajan si se cambia el host
  a `www` (error de la migración). Cada post trae `Radicado de Salida`
  (41 de 42) y a veces `Fecha del Concepto`; la fecha del post es la de
  publicación (el de "e-KOGUI de empresas mixtas" es un concepto de 2017
  publicado en 2025). Incluye además un post que no es concepto
  ("Reconocimiento Público de Responsabilidad"). Pregunta 3.
- **Conceptos de extensión de jurisprudencia** (id 19): 80 posts, 79 con
  PDF, **todos con fecha de post de 2025** (fecha de la migración, no del
  concepto). Número `No: 62` en el texto; el radicado y a veces la fecha
  sólo en el nombre del archivo (`Rad_20231030059091_OAJ-13-06-23-11.pdf`;
  5 sin radicado: `1.pdf`, `6.pdf`, `SUJ-030-…`). Pregunta 3.
- **Acuerdos del Consejo Directivo** (id 34): 6 desde 2015; 3 enlazan a
  `sdje…` (no resuelve) y 3 a SUIN. **Ninguno descargable.**
- **Directivas externas** (página): 5 directivas de la **Procuraduría**
  (PGN/PGR), no de la ANDJE. Lo mismo las 2 directivas PGR de Normas
  externas.
- **Normas externas** (página): ~45 leyes, decretos y directivas
  presidenciales con enlace a SUIN-Juriscol (no son actos de la ANDJE), más
  **15 resoluciones de la ANDJE sobre el manual de funciones** con PDF en
  `/wp-content/uploads/2026/07/` (2015-2026; incluye 035 y 468 de 2026, que
  no están en Resoluciones DG). Pregunta 4.
- **Biblioteca** (`/biblioteca/`, tipo de contenido `documento`, 699
  fichas: cartillas, guías, estudios, informes, conceptos, lineamientos):
  la API REST de `documento` da 403; sólo HTML paginado
  (`/biblioteca/colecciones/tipo_documento/conceptos/page/N/`, prohibido por
  `robots.txt` `/*/page/`). Son publicaciones, no actos con número.
- Resoluciones de modificación presupuestal (id 40, 201 posts), estados
  contables, ejecución presupuestal, notificaciones por aviso, avisos de
  convocatoria, noticias.
- Antes de 2015.

## Integración

**Archivos nuevos:** `core/scrapers/families/defensa_juridica.py`
(`@register_family("defensa_juridica")`), `tests/families/test_defensa_juridica.py`.

**Archivos que se tocan:** `core/scrapers/families/__init__.py`,
`core/seed.py` (`_SOURCE = "Agencia Nacional de Defensa Jurídica del Estado"`,
`family_params={}`), `tests/test_seed.py` (conteos), ficha en
`docs/guia-despliegue-sistemas.md`.

Sin cambios fuera de la familia, sin migración Alembic. En producción:
`python -m core.seed` una vez.

Ajustes de `BaseScrapper`: `scheduled_min_lookback_days = 120`,
`doc_id_uses_publication_date = False`, `alerta_margen_dias` tras la
corrida real. `checks_for_republication` queda en `True`.

## Pruebas

`tests/families/test_defensa_juridica.py`, con `responses` y JSON real de
`/wp-json/wp/v2/posts`:

1. Título → número y fecha: `Circular Externa No.13 del 12 de noviembre de
   2025`, `Circular externa 5 del 23 de3 marzo de 2023`, `Resolución 015
   del 08de enero de 2026`, `Circular Externa No 4. del 3 de julio de
   2014`, `Resolución N° 370 del 20 octubre de 2020.`, `N.º 16`, `\xa0` y
   `​`; `Circular 01` → sin fecha (fallback a la del post con aviso).
2. Número tal cual: `No.018` → `CE_ANDJE_018_2021`; `1` → `CE_ANDJE_1_2026`;
   `006` → `R_ANDJE_006_2015`; dedup `02` = `2`.
3. Enlaces: relativo y absoluto → misma URL; `http://archivo.pdf` (roto) →
   omitido con aviso; SUIN → omitido con aviso; post sin enlace → aviso;
   mismo PDF dos veces en un post → uno; 3 PDF → documento + `_A01` +
   `_A02`.
4. Lineamientos: sólo entran los posts `Circular…`; la misma circular en
   Circulares externas gana; la 16/2025 sólo en Lineamientos entra.
5. Paginación con `X-WP-TotalPages` = 2.
6. Circulares conjuntas: lectura de la página HTML (2 enlaces).
7. Filtro por fecha y piso; `scheduled_min_lookback_days == 120`;
   `doc_id_uses_publication_date is False`.
8. `stop_event`, `limit`, una sección que falla (aviso y sigue), sección
   vacía (id de categoría cambiado) → aviso.

## Preguntas para el usuario / administrador

1. **`robots.txt` (bloqueante).** El sitio prohíbe `/wp-content/uploads/`,
   donde están **todos** los PDF. ¿Se respeta y se **pausa la fuente**
   (recomendado, como el precedente de Cartagena), se pide permiso a la
   ANDJE, o el administrador decide que esa regla (pensada para buscadores)
   no aplica a una descarga de documentos públicos a ritmo bajo?
2. **Categoría "Intranet" (~7.900 resoluciones, al día).** La propuesta es
   **no usarla**: el sitio la trata como interna (login en cada página,
   `/intranet/` prohibido en `robots.txt`) y sólo se ve por un hueco de la
   API. ¿Se confirma? Si se quisiera la serie completa, lo correcto sería
   pedírsela a la ANDJE o esperar a que la publique en una sección abierta.
   Consecuencia: Resoluciones DG trae sólo 144 resoluciones "de interés
   general" y ninguna de 2026; ¿se incluye igual?
3. **Conceptos.** ¿Se suman en una v2 los 42 conceptos de la Oficina
   Asesora Jurídica con PDF (título `CTO_ANDJE_{radicado}`; 183 más tienen
   el archivo perdido en la migración) y los 79 conceptos de extensión de
   jurisprudencia (sin fecha fiable)? ¿O se esperan a que la ANDJE repare
   los enlaces?
4. **Resoluciones del manual de funciones** (15, en la página Normas
   externas) y **lineamientos que no son circulares** (1 hoy): ¿se suman a
   Resoluciones / se dejan fuera (propuesto)?
5. **Enlaces rotos por la migración** cuyo archivo sí existe en la
   biblioteca de medios (circular 14 de 2015; 6 conceptos con host `sdje`):
   ¿se omiten con aviso (propuesto) o se buscan por nombre en
   `/wp/v2/media`?
6. **Posts que no son circulares** dentro de Circulares externas (el acta de
   anulación de la circular 3 de 2015 y un instructivo de 2018): ¿se omiten
   con aviso (propuesto)?
7. **Sigla `ANDJE`, piso 2015, prefijos `CE`/`R`/`CJ` y `f_public` = fecha
   de expedición del título:** ¿se aprueban?
8. **Circulares conjuntas** (2 documentos, una página HTML aparte): ¿valen
   la pena en v1 o se dejan fuera?

## Plan de implementación (si se aprueba)

1. Prueba + lector de título (número y fecha) y nombre canónico (casos 1-2).
2. Prueba + lectura de posts por la API, enlaces y anexos (casos 3, 5).
3. Prueba + Lineamientos y dedup con Circulares externas (caso 4).
4. Prueba + página de Circulares conjuntas (caso 6).
5. Prueba + `scrap()` con el sitio simulado (casos 7-8).
6. Import en `families/__init__.py`, seed y `tests/test_seed.py`.
7. Corrida real local desde 2015 y segunda corrida sin descargas nuevas;
   fijar `alerta_margen_dias`.
8. Ficha en `docs/guia-despliegue-sistemas.md`.
