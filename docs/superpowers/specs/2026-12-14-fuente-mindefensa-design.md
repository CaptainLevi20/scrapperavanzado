# Fuente Ministerio de Defensa Nacional (Mindefensa) — diseño

**Fecha:** 2026-12-14
**Entidad:** Ministerio de Defensa Nacional (`mindefensa`, sigla propuesta `MDEF`)
**Estado:** pendiente de aprobación del administrador. No hay código: este
documento es sólo el diseño (paso 3 de `docs/guia-integracion-fuentes.md`).
**Investigación incompleta:** no se pudieron contar los documentos de las
secciones propias del sitio (ver "Lo que falta medir"). Antes de aprobar,
hace falta esa medición o la decisión de la pregunta 1.

> El usuario dio sólo la portada (`https://www.mindefensa.gov.co/`). La
> página de normatividad es `https://www.mindefensa.gov.co/transparencia/normatividad`,
> y **no es un listado**: es un párrafo con enlaces. El enlace
> "Normatividad expedida por la Entidad" no lleva al sitio del ministerio
> sino a `https://normograma.info/mindef/index.html`, la "Compilación
> Jurídica del MINDEF", que firma **Avance Jurídico Casa Editorial S.A.S.**
> (`<meta name="Author">` y `Copyright` de la página).
> Es el mismo problema que se dejó sin resolver el 2026-08-13
> (`2026-08-13-fuente-mineducacion-design.md`, "Fuentes descartadas"): en
> ese momento se saltó Mindefensa porque su normatividad propia es un
> producto de la empresa del usuario. **Sigue igual**, aunque el sitio
> del ministerio se rehízo en diciembre de 2025 (ver Construcción del sitio).

## Objetivo

Familia de scraper nueva `mindefensa`, desde **2015** (fecha de
expedición), con los actos que expide el propio ministerio. Hay **dos
orígenes posibles** y ninguno resuelve todo. El administrador debe elegir
uno (pregunta 1).

### Opción A — listados propios del sitio del ministerio (propuesta, si se mide)

Son listas de contenido de Oracle Content Management (ver Construcción).
Todas leen el tipo de contenido `Normatividad` filtrado por
`fields.tipo_normatividad`, salvo "Actos administrativos", que es otro tipo.

| Sección | Página | Consulta de la lista | tipo | título | Desde 2015 |
|---|---|---|---|---|---|
| Resoluciones | `/ministerio/contratacion/resoluciones` | `Normatividad` con `tipo_normatividad eq "Resoluciones"`, orden `updateddate:desc`, 30 por página | `Resolución` | `R_MDEF_{número}_{año}` | **sin medir** |
| Circulares | `/ministerio/contratacion/circulares` | `Normatividad` con `tipo_normatividad eq "Circulares"`, orden `name:asc`, 10 por página | `Circular` | `C_MDEF_…` / `CE_MDEF_…` / `CJ_MDEF_…` | **sin medir** |
| Actos administrativos (por confirmar) | `/servicio-al-ciudadano/actos-administrativos` | tipo `Actos-Administrativos`, orden `fields.fecha_acto_administrativo:desc`, 30 por página | por definir | por definir | **sin medir** |

Ojo: Resoluciones y Circulares cuelgan de **Ministerio → Contratación**,
junto a "Manuales", "Pautas" y "Contratos por años". Es muy probable que
sean sólo las resoluciones y circulares **de contratación** (manuales,
delegaciones de ordenación del gasto) y no toda la normatividad del
ministerio. No se pudo comprobar sin leer las listas. "Actos
administrativos" está en Servicio al Ciudadano, junto a "Notificaciones",
y puede ser una sección de actos particulares (notificaciones), no de
normas generales (pregunta 3).

### Opción B — la Compilación Jurídica (`normograma.info/mindef`)

"Compilación normativa interna del Ministerio de Defensa Nacional" tiene
cinco listados propios del ministerio, por año (selector de 1989 a 2026):

| Tipo | Página |
|---|---|
| Acuerdos | `compilacion/cnidmddna_ministerio_defensa_nacional.html` |
| Circulares | `compilacion/cnidmddnc_ministerio_defensa_nacional.html` |
| Directivas | `compilacion/cnidmddnd_ministerio_defensa_nacional.html` |
| Memorandos | `compilacion/cnidmddnm_ministerio_defensa_nacional.html` |
| Resoluciones | `compilacion/cnidmddnr_ministerio_defensa_nacional.html` |

No se propone, por tres razones:

1. Es un producto de Avance Jurídico. Que IURISYNC lo recorra es una
   decisión de negocio, no técnica (pregunta 1).
2. **Es una selección**: sólo "normas de carácter general". En 2026 trae
   6 resoluciones (66, 144, 355, 411, 699 y 14499), muy pocas para lo
   que expide un ministerio.
3. **No hay archivo original**: cada norma es una página `.htm` transcrita
   (`compilacion/docs/resolucion_mindefensa_0411_2026.htm`), sin PDF
   enlazado. HTML no está entre los formatos que acepta
   `core/verificacion_archivos.py`. Habría que cambiar el descargador o
   guardar la transcripción, y ninguna de las dos cosas cabe en una familia
   normal (regla de oro de la guía).

### Opción C — pausar

Si la opción A resulta ser sólo contratación y la B no se autoriza, la
fuente no tiene un listado propio y completo de normatividad. Entonces se
recomienda **pausarla**, como Minhacienda.

### Propuestos fuera en cualquier opción (preguntas 2 y 4)

| Página / tipo | Por qué |
|---|---|
| `/ministerio/contratacion/leyes-y-decretos` (`Leyes` o `Decretos`) | Leyes del Congreso y decretos del Gobierno nacional (de contratación). No son actos del ministerio. Mismo criterio que ANSV y DPS. Si se traen, usan el código común `L…`/`D…` de `core/naming.py`. |
| `/ministerio/contratacion/manuales` (`Manual`) | Documentos de gestión, no actos expedidos. |
| `/ministerio/asuntos-legales/proyectos-de-decreto-y-resoluciones` (tipo `proyecto-decreto`), `…/proyectos-actos-administrativos` | Borradores en consulta pública. |
| `/ministerio/asuntos-legales/agenda-regulatoria` | Planeación, no actos. |
| `/ministerio/asuntos-legales/normas-vigentes` | Enlace a `normograma.info/mindef/docs/arbol/1000.htm` (opción B). |
| `/ministerio/asuntos-legales/sentencias-y-conciliaciones` (tipo `Sentencias-Conciliaciones` y párrafos) | Sentencias de jueces y de la Corte IDH que el ministerio publica por orden judicial. No son actos suyos, y la Rama ya está cubierta por `samai`/`rama_judicial`. |
| Notificaciones (`/servicio-al-ciudadano/notificaciones/*`) | Avisos a particulares. |
| Decreto 1874 de 2021 y Decreto 1268 de 2017 (enlaces en Normatividad) | Enlazan a Presidencia y a Función Pública, que ya son otras fuentes. |

**No hay conceptos ni directivas en el sitio propio.** En las 213 páginas
del árbol del sitio no aparecen. Las directivas y los memorandos sólo están
en la opción B.

## Construcción del sitio

- **Oracle Content Management, Sites** (antes Oracle WebCenter Sites
  en la nube). El sitio se llama `Sitio-Web-Ministerio-Defensa` y lo
  sirve WebLogic (cookies `JSESSIONID`, `X-Oracle-OCI-WCS-Sites-Route`).
  Los identificadores de página (`1765969914114` = 2025-12-17) indican que
  el sitio nuevo salió en diciembre de 2025. Las URL del portal anterior
  (`/irj/portal/Mindefensa/…`, SAP NetWeaver) dan **404**. La Compilación
  todavía enlaza a ellas.
- **Es una aplicación de una sola página.** Cada URL devuelve el mismo
  esqueleto HTML con `SCS.pageData` (JSON con los componentes de la
  página) y carga `/sites/builder/_sitesclouddelivery/renderer/controller.js`.
  **El HTML no trae ningún documento.** Las listas (`scs-contentlist`) se
  llenan en el navegador con la **API REST de entrega de contenido** de
  Oracle (`/content/published/api/v1.1/items?q=(type eq "Normatividad" and
  fields.tipo_normatividad eq "Resoluciones")&orderBy=…&limit=…&offset=…`).
  La API recibe el `channelToken` del canal publicado, y ese token viene en
  claro en cada página (`SCS.siteInfo.properties.channelAccessTokens`,
  `defaultToken`, vence en 2099). Es lo que usa cualquier visitante.
- **Árbol del sitio:**
  `GET /sites/web/ui/idcs?IdcService=SCS_GET_STRUCTURE&siteId=Sitio-Web-Ministerio-Defensa`
  devuelve JSON con las 213 páginas. Con locale `es-CO` da 404. De ahí
  salen las páginas de las tablas.
- **Transporte propuesto (opción A):** la API de entrega, filtrando por
  tipo y `tipo_normatividad` como hace la página, con `totalResults=true`
  y paginando con `limit`/`offset` (Oracle permite hasta 500 por página).
  No hay familia en el proyecto con esta plataforma. Lo más parecido en
  forma es `ansv` (API JSON pública con filtros en el servidor).
- **Archivos:** el sitio los sirve como activos digitales:
  `/sites/web/content/management/api/v1.1/assets/<CONT…>/native?download=true&siteId=Sitio-Web-Ministerio-Defensa`
  (también aparecen como `[!--$SCS_CONTENT_URL--]/<nombre>.pdf` y
  `[!--$SCS_DIGITAL_ASSET--]<CONT…>`). Prueba con un PDF real de
  Sentencias: **`HEAD` responde 404** y `GET` responde 200
  `application/pdf` sin `Content-Length` y con `Last-Modified` vacío.
  Por eso **`checks_for_republication = False`**, como en `colpensiones`.
- **Protección:** hay un F5 delante (`server: volt-adc`, F5 Distributed
  Cloud, y cookies `TS01…` de F5 ASM). En unas 20 peticiones con
  `requests` y `User-Agent` de navegador **no hubo desafío, captcha ni
  bloqueo**: todas las páginas respondieron 200 al primer intento y sin
  cookies previas. Hay que vigilarlo en la corrida real. Si aparece un
  desafío, no se intenta saltarlo y se pausa la fuente.
- **`robots.txt`:** no existe (404). No hay nada que prohíba.
- **TLS válido:** certificado `mindefensa.gov.co` de Let's Encrypt (YE1),
  cadena completa y verificada por `requests`. Vence el 2027-01-23 y se
  renueva solo. No hace falta `verify=False`.
- **Compilación (opción B):** `normograma.info`, IIS 8.5 / ASP.NET, HTML
  estático, sin protección. Los listados son por año y los documentos son
  `.htm`.

## Lo que falta medir

Durante la investigación, la consulta a la API de entrega de contenido
(`/content/published/api/v1.1/…` con el `channelToken` de la página)
**fue bloqueada por los permisos del entorno de trabajo, no por el
sitio**. Por eso no se pudieron ver:

- cuántos elementos hay por `tipo_normatividad` y cuántos desde 2015;
- qué campos trae el tipo `Normatividad` (número, fecha de expedición,
  epígrafe, archivo) y el tipo `Actos-Administrativos`
  (`fecha_acto_administrativo` es el único campo confirmado, por el orden
  de la lista);
- si Resoluciones y Circulares son sólo de contratación;
- qué otros valores de `tipo_normatividad` existen (sólo se vieron los que
  usan las páginas: `Resoluciones`, `Circulares`, `Leyes`, `Decretos`,
  `Manual`).

Para medirlo basta con unas 5 peticiones a
`/content/published/api/v1.1/items?q=(type eq "Normatividad")&totalResults=true&limit=500&channelToken=…`
y a `/content/published/api/v1.1/types/Normatividad?channelToken=…`
(pregunta 5). Con eso se completan este diseño, las secciones de Fechas y
Número y la tabla de volumen.

## Fechas y filtro (provisional, opción A)

- `f_public = f_providencia` = fecha de expedición, si el tipo
  `Normatividad` la trae en un campo propio. Si no la trae, se usa la
  fecha del epígrafe ("Resolución 411 del 3 de febrero de 2026"). **No**
  se usa `updateddate`: la página de Resoluciones ordena por esa fecha y
  cambia cada vez que alguien edita el elemento.
- Filtro en el servidor si el campo de fecha existe
  (`fields.<fecha> ge "AAAA-MM-DD"`); si no, se trae el tipo completo (es
  barato si son cientos) y se filtra en el scraper. **Piso:** 2015.
- **`doc_id_uses_publication_date = False`**, como en `ansv`: el enlace al
  activo (`…/assets/<CONT…>/native…`) es estable.
- `scheduled_min_lookback_days` y `alerta_margen_dias`: se fijan cuando se
  mida el retraso de carga. Si las secciones son de contratación, publican
  poco: `alerta_margen_dias` alto (≥ 180).

## Número y nombre canónico

- **Sigla `MDEF`** (pregunta 6). La usa la Compilación del propio
  ministerio ("Resolución 14499 de 2026 MDEF") y ya aparece en el archivo
  del usuario (circular conjunta `C_MME-MJD-MDEF_40008_2025`, ver
  `core/reorganize.py` y `tests/test_core_reorganize.py`). La alternativa
  es `MDN`, que el ministerio usa en sus nombres de archivo
  (`Info_ninos_MDN.pdf`) y en los identificadores del portal anterior
  (`mdn_…`). Ninguna choca con las siglas de las familias que ya existen.
- Número **tal cual** viene (regla del administrador del 2026-11-26: sin
  quitar ni poner ceros). Para comparar números al deduplicar se usa el
  valor numérico. Las resoluciones del ministerio van de 1 a 5 cifras
  (14499 en 2026).
- Circulares: `C`, o `CE`/`CJ` si el epígrafe dice "Externa" o "Conjunta",
  como en `ansv` y `auditoria`.
- Anexos `_A01`, `_A02`… si un elemento trae varios archivos.
- `link = {"url": "https://www.mindefensa.gov.co/sites/web/content/management/api/v1.1/assets/<id>/native?download=true&siteId=Sitio-Web-Ministerio-Defensa", "method": "GET"}`
  (pregunta 7: se confirma con la API qué URL de archivo entrega cada
  elemento).
- `save_path = storage_path(_SOURCE, fecha, tipo, f"{title}(extension)")`,
  con `_SOURCE = "Ministerio de Defensa Nacional"`.

## Riesgos

| Riesgo | Efecto | Qué se hace |
|---|---|---|
| Las secciones propias son sólo de contratación | La fuente entregaría una parte mínima de la normatividad del ministerio | Se mide (pregunta 5) y el administrador decide entre A, B y C. |
| El token del canal cambia o el canal deja de ser público | La API responde 401/403 y la corrida queda vacía | Se lee el token de `SCS.siteInfo` de la página en cada corrida, no se escribe fijo en el código. Si aun así falla, aviso y la sección se salta. |
| El F5 activa un desafío de JavaScript | Bloqueo | No se salta. Se pausa la fuente. |
| `HEAD` no sirve | Sin revisión de republicación | `checks_for_republication = False`. |
| Sitio recién migrado (dic. 2025) | Puede faltar histórico 2015-2025 o haber enlaces rotos | Se verá en la medición. Lo que falte no se busca en el portal anterior: ya no existe. |
| Opción B: documentos `.htm` | No pasan la verificación de archivos | Fuera de una familia normal. Requiere decisión y cambio aparte. |

## Fuera de alcance (v1)

- Leyes, decretos, manuales, proyectos, agenda regulatoria, sentencias y
  conciliaciones, notificaciones (tabla de Objetivo).
- La Compilación (`normograma.info/mindef`), salvo que el administrador
  elija la opción B.
- Las entidades del sector (Fuerzas Militares, Policía, Sanidad Militar,
  CREMIL, CASUR…). Cada una tiene su propio sitio.
- Antes de 2015.

## Integración (si se aprueba la opción A)

**Archivos nuevos:** `core/scrapers/families/mindefensa.py`
(`@register_family("mindefensa")`), `tests/families/test_mindefensa.py`
(con `responses` y JSON real de la API de entrega).

**Archivos que se tocan:** `core/scrapers/families/__init__.py`,
`core/seed.py` (`_SOURCE = "Ministerio de Defensa Nacional"`,
`family_params={}`), `tests/test_seed.py` (conteos), ficha en
`docs/guia-despliegue-sistemas.md`. Sin migración. En producción:
`python -m core.seed` una vez.

## Preguntas para el usuario / administrador

1. **Origen de la fuente.** La normatividad propia del ministerio
   ("Normatividad expedida por la Entidad") está en la Compilación de
   Avance Jurídico (`normograma.info/mindef`), igual que en agosto. ¿Qué
   se hace?
   - **A** (propuesta, sujeta a la medición de la pregunta 5): sólo las
     listas propias del sitio del ministerio.
   - **B:** la Compilación. Es un producto propio, es una selección y sus
     documentos son `.htm` sin PDF original.
   - **C:** pausar la fuente.
2. **Secciones de la opción A:** ¿Resoluciones y Circulares de
   Contratación, aunque probablemente sean sólo de contratación?
3. **"Actos administrativos"** (Servicio al Ciudadano): ¿se incluye si
   resultan ser actos generales, o se deja fuera si son notificaciones a
   particulares (propuesto)?
4. **Leyes y Decretos** de la página de Contratación: ¿fuera (propuesto) o
   con el código común `L…`/`D…`?
5. **Permiso para medir:** ¿se autoriza consultar la API pública de entrega
   de contenido de Oracle con el token que publica la propia página (unas
   5 peticiones) para completar conteos, campos y fechas? Sin eso, el
   diseño de la opción A no se puede cerrar.
6. **Sigla:** ¿`MDEF` (propuesta: la usan la Compilación y el archivo
   actual) o `MDN`?
7. **Republicación:** el sitio no responde `HEAD` en los archivos. ¿Se
   acepta `checks_for_republication = False`?
