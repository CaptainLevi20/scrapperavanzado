# Fuente Ministerio de las Culturas, las Artes y los Saberes (Mincultura) — diseño

**Fecha:** 2026-12-14
**Entidad:** Ministerio de las Culturas, las Artes y los Saberes (`mincultura`,
sigla propuesta `MCU`, ver pregunta 6)
**Estado:** pendiente de aprobación del administrador. No hay código: este
documento es sólo el diseño (paso 3 de `docs/guia-integracion-fuentes.md`).

> El usuario sólo dio la portada (`https://www.mincultura.gov.co/`). **El
> sitio no tiene un listado propio de normatividad**: ni de resoluciones, ni
> de circulares, ni de conceptos, ni de directivas. En "Transparencia → 2.
> Normativa" (`/transparencia/Paginas/transparencia.aspx`) los enlaces
> "Leyes y normatividad aplicable" y "Sistema de búsquedas de normas, propio
> de la entidad" llevan al **Normograma de Avance Jurídico**
> (`normograma.mincultura.gov.co`), que es una compilación **en HTML, sin
> PDF, curada y desactualizada** (ver abajo). Lo único que se parece a un
> listado de actos propios con PDF en el portal es la página **"Actos
> administrativos (página temporal)"** de la Oficina Asesora Jurídica, y
> casi todo lo que publica son notificaciones (autos de procesos
> sancionatorios y de cobro coactivo, avisos, citaciones, tutelas).
>
> **Conclusión de la investigación: la fuente, tal como se pidió
> ("normatividad de la entidad desde 2015"), no es viable hoy.** Se
> propone **pausarla** (pregunta 1) y, si el administrador quiere algo, una
> v1 mínima con la página de la Oficina Jurídica (pregunta 2).

## Objetivo

Familia de scraper `mincultura`, desde **2015** (fecha de expedición), con
lo que expide el propio Ministerio. Lo que existe hoy en línea:

| Sección candidata | URL | Formato | tipo / título propuesto | Filas desde 2015 | Veredicto |
|---|---|---|---|---|---|
| Actos administrativos de la Oficina Asesora Jurídica ("página temporal") | `https://www.mincultura.gov.co/despacho/Paginas/oficina-asesora-juridica/servicios-informacion/actos-administrativos.aspx` | Tabla HTML en una página SharePoint + PDF | `Resolución` → `R_MCU_{número}_{año}` (sólo resoluciones, ver pregunta 2) | **47** filas (publicadas 2024: 1, 2025: 25, 2026: 21); de ellas **6 resoluciones** (0326/2024, 0218/2024, 0216/2025, 1144/2025, 0236/2026, 0687/2026) | Única candidata con PDF. Muy pequeña. |
| Normograma de Avance Jurídico, compilación nueva | `https://normograma.mincultura.gov.co/compilacion/ndsccydsr_ministerio_culturas_artes%C2%A0y_los%C2%A0saberes.html` | **HTML transcrito** (`docs/2024/resolucion_659_2025.htm`), sin PDF | — | 67 resoluciones (2018: 1, 2023: 32, 2024: 23, 2025: 11) | **No viable**: el formato HTML no lo acepta `core/verificacion_archivos.py`; es una selección temática. |
| Normograma de Avance Jurídico, compilación antigua | `https://normograma.mincultura.gov.co/mincultura/compilacion/…` | HTML transcrito | — | 36 resoluciones de 2023 en el índice del sector; boletines de novedades hasta enero de 2024; control de versiones "1 de marzo de 2022" | **No viable** (igual que la anterior, y además abandonada). |
| Normograma institucional en Excel ("Formato normograma 2024-2026") | `/transparencia/Documents/2-normativa/normograma/NORMOGRAMA%202025%20-%202026.xlsx` | XLSX con enlaces | — | 42 resoluciones propias (2024: 20, 2025: 12, 2026: 10) y 6 decretos | **No viable**: es una lista de normas *aplicables*; los enlaces de las resoluciones apuntan a una **carpeta personal de OneDrive de una funcionaria** (`mcultura-my.sharepoint.com/personal/…`) o a texto suelto ("Actualizacion Normograma"). No se tocó la carpeta. |
| PDF sueltos en páginas del portal (Secretaría General, Transparencia "Estructura organizacional", Noticias `/noticias/Documents/AAAA/…`, convocatorias) | varias | PDF | — | sin contar (decenas) | **No viable**: no hay listado; habría que rastrear el portal entero. |

Para dar la escala: los números de resolución vistos en 2025-2026 llegan a
**1920 de 2025** y **1539 de julio de 2026**, es decir, el Ministerio
expide del orden de **2.000 resoluciones al año**; en línea, con PDF y en un
listado, hay **6 desde 2024**.

**Circulares, conceptos, directivas, acuerdos:** no se encontró ningún
listado ni en el portal ni en el Normograma (búsquedas en el sitio y en
buscadores, `site:mincultura.gov.co`). Lo único es una circular suelta
(019, gasto público, enlazada como "lineamiento" en Transparencia).

## Fuera de alcance

- **Leyes y decretos**: son del Congreso y de la Presidencia; el Normograma
  y el Excel los enlazan a SUIN-Juriscol. Si algún día se traen, usarían el
  código común `L…`/`D…` de `core/naming.py` (como `mindeporte`,
  `minvivienda`), sin sigla.
- **Notificaciones de la Oficina Jurídica** (autos de procesos
  administrativos sancionatorios PAS, autos de mandamiento de pago PCC,
  avisos, citaciones, comunicaciones con radicado `MC…S…`, autos de
  tutela y de acción popular de juzgados): 41 de las 47 filas. No son
  normatividad; además llevan nombres de particulares (pregunta 3).
- El Normograma de Avance Jurídico (HTML) y el Excel del normograma (ver
  Objetivo).
- Proyectos de regulación, agenda regulatoria, SUCOP, Diario Oficial,
  Gaceta (revista), planes, políticas y manuales.
- Las entidades adscritas (Archivo General, ICANH, Instituto Caro y
  Cuervo, Biblioteca Nacional, Museo Nacional…), que son otras fuentes.

## Construcción del sitio

- **Portal principal**: **SharePoint Server (16.0.0.20326)** detrás de
  **Cloudflare** (`Server: cloudflare`, `cf-cache-status: BYPASS` en los
  PDF). Sin desafío de JavaScript, sin captcha y sin 403 con un
  `User-Agent` de navegador por `requests` (unas 25 peticiones en total).
  Pone la cookie `SPUsageId`, que no hace falta.
- **API REST de SharePoint cerrada**: `/_api/web/…` responde **401**
  ("Acceso denegado") al anónimo. Las vistas de biblioteca
  (`/despacho/Documents/Forms/AllItems.aspx`,
  `/transparencia/Documents/Forms/AllItems.aspx`) también **401**. No se
  insistió. Por eso no hay modelo `minsalud`/`supersalud` (SharePoint REST)
  aquí: sólo queda leer el HTML de la página.
- **`robots.txt`**: prohíbe `/_layouts/`, `/_vti_bin/` y `/_catalogs/`. La
  página de actos y los PDF en `/despacho/Documents/…` están permitidos.
  `sitemap.xml` → `sitemap0.xml` con 500 URL, casi todas de especiales
  (COP16, País Raíz); ninguna de normatividad.
- **TLS válido** en `www.mincultura.gov.co` (Let's Encrypt YE1, `Verify
  return code: 0`) y en `normograma.mincultura.gov.co`. No hace falta
  `verify=False`.
- **Normograma** (`normograma.mincultura.gov.co`): Avance Jurídico, HTML
  estático ISO-8859-1 en ASP.NET detrás de Cloudflare. La raíz `/` muestra
  hoy "**Mantenimiento programado** — Temporalmente fuera de servicio";
  las rutas `/mincultura/…` y `/compilacion/…` siguen respondiendo.
- **Página "Actos administrativos" (la candidata)**: página de publicación
  de SharePoint editada a mano. Dentro de `#DeltaPlaceHolderMain` hay un
  título de año (`2026`, `2025`, `2024`) y debajo una `<table>` por año
  (40 + 26 + 2 filas `<tr>`, 47 con datos). Columnas: **PUBLICACIÓN**
  (`dd/mm/aaaa`), **# DE ACTO ADMINISTRATIVO** (texto libre), **NOMBRE**
  (epígrafe) y **DOCUMENTO** (uno o dos enlaces "Ver notificación", "Ver
  aviso", "Ver resolución"). Todo en una página (~145 KB), sin paginación.
  El texto viene lleno de espacios de ancho cero (`​`) en medio de las
  palabras y de las fechas (`26/11​​/2026`): hay que quitarlos antes de
  leer nada.
- **Archivos**: PDF en `/despacho/Documents/oficina-asesora-juridica/…` y
  `/despacho/Documents/despacho/[AAAA/]…`. `HEAD` responde `200` con
  `Content-Length`, `ETag` y `Last-Modified`, sin redirecciones: la
  revisión de republicación por tamaño serviría
  (`checks_for_republication = True`, por defecto). Los nombres de archivo
  son libres (`0687 DM RESOLUCION ADOPTA LA METODOLOGIA….pdf`,
  `PUBLICACIÓN WEB Resolución No. 0236 de 2026_PAS 2025-0007.pdf`).

## Fecha y número (si se aprueba la v1 mínima)

- **Número**: de la columna "# DE ACTO", con la regla
  `Resoluci[oó]n\s+(No\.?\s*)?(\d+)` (formatos vistos: `Resolución
  0687-2026 del 19 de noviembre de 2026`, `Resolución No. 0236 del 17 de
  febrero de 2026`, `DM Resolución 0216-2025`, `Resolución 1144-2025 - PAS
  2025-0019`). Tal cual, sin quitar ni poner ceros (regla del
  administrador del 2026-11-26).
- **Año**: el que sigue al número (`-2026`) o el de la fecha de
  expedición si viene ("del 19 de noviembre de 2026"); si no, el año de la
  columna PUBLICACIÓN con `title_unverified=True`.
- **Fecha**: la de expedición si la columna la trae ("del 17 de febrero de
  2026", 2 de 6); si no, la de **publicación** (columna 1, siempre
  presente). Ojo: la resolución 0218-2024 se publicó el 12/05/2025; con la
  fecha de publicación caería en 2025. Propuesta: `f_public` = fecha de
  publicación (lo que el sitio da siempre) y
  `filters_by_publication_date = True`.
- **Dos enlaces por fila** (p. ej. "Ver publicación" + "Ver notificación"
  de la 0236/2026, que son la publicación del aviso y la resolución): el
  documento es el que tenga "RESOLUCION" en el nombre del archivo; el
  otro, `_A01`.
- `doc_id_uses_publication_date = False` (la página se edita a mano; la
  ruta del PDF es estable).

## Nombres

- Formato `{PREFIJO}_{SIGLA}_{número}_{año}`: `R_MCU_0687_2026`.
- **Sigla**: el Ministerio no tiene una sigla corta oficial. Usa "MC" en
  sus radicados (`MC24197S2025`) y el Normograma pone "MC" detrás del
  número; en el repo `MC` ya significa "Medidas cautelares" en `samai`.
  Propuesta **`MCU`** (sin coincidencias en el repo; en la línea de `MCIT`,
  `MDEP`, `MVCT`). Alternativa `MINCULTURA` (pregunta 6).
- Las resoluciones del Despacho llevan el prefijo **"DM"** en el número
  (`DM 0054 de 2025`, `DM_0738_RESOLUCION…`). Se propone **no** meterlo en
  el título (`R_MCU_0054_2025`), porque no hay otra serie con la que
  pueda chocar en lo publicado.
- Leyes y decretos (fuera de alcance) usarían `codigo_ley_decreto`.

## Republicación y mirar atrás

- La página publica con días o meses de retraso respecto a la expedición
  (0218/2024 publicada en mayo de 2025; 0236 del 17/02/2026 publicada el
  09/04/2026). Filtrando por fecha de publicación,
  `scheduled_min_lookback_days = 30` basta (una sola petición por corrida).
- `alerta_margen_dias`: la página publica una **resolución cada 2-4
  meses**; con 6 en dos años, **`alerta_margen_dias = 240`** tentativo.

## Riesgos

- **"Página temporal"**: el propio nombre dice que puede desaparecer o
  cambiar de URL; es una tabla editada a mano, sin estructura fija.
- **Cobertura ridícula**: 6 resoluciones de ~2.000 al año. El usuario
  podría creer que la fuente "trae Mincultura" cuando trae casi nada.
- **Datos personales**: las notificaciones (fuera de alcance) nombran a
  particulares en procesos sancionatorios y de cobro; si se traen, se
  guardarían en IURISYNC.
- **Cloudflare**: hoy deja pasar; si un día activa un desafío, la fuente
  se pausa sin intentar saltarlo (regla del paso 2).
- **Normograma en mantenimiento** y API REST cerrada: no hay plan B dentro
  del sitio.

## Integración (sólo si se aprueba la v1 mínima)

`core/scrapers/families/mincultura.py` (`@register_family("mincultura")`,
`_SOURCE = "Ministerio de las Culturas, las Artes y los Saberes"`,
`family_params={}`), `tests/families/test_mincultura.py` con el HTML real
de la página (espacios de ancho cero, dos enlaces por fila, filas de
autos que se descartan), y los cambios de siempre en
`core/scrapers/families/__init__.py`, `core/seed.py`, `tests/test_seed.py`
y la ficha en `docs/guia-despliegue-sistemas.md`. Sin migración.

## Preguntas para el usuario / administrador

1. **Viabilidad:** el Ministerio no publica un listado de su normatividad
   (ni resoluciones, ni circulares, ni conceptos). ¿Se **pausa la fuente**
   (propuesto) hasta que la entidad publique un listado, como se hizo con
   Minhacienda y Superservicios?
2. **v1 mínima:** si no se pausa, ¿se trae sólo la página "Actos
   administrativos (página temporal)" de la Oficina Jurídica, filtrando las
   **resoluciones** (6 desde 2024)? Hay que dejar claro al usuario que es
   una fracción mínima de lo que expide el Ministerio (~2.000 al año).
3. **Notificaciones** (autos PAS y de cobro coactivo, avisos, citaciones,
   tutelas: 41 filas con nombres de particulares): ¿fuera (propuesto)?
4. **Normograma de Avance Jurídico** (67 resoluciones curadas, 2018-2025,
   en HTML): ¿se descarta (propuesto)? Traerlo exigiría aceptar HTML en
   `core/verificacion_archivos.py`, que hoy no lo admite, y no sería la
   normatividad completa.
5. **Pedir a la entidad**: ¿vale la pena que el usuario solicite al
   Ministerio (derecho de petición / Oficina Jurídica) dónde publica sus
   resoluciones, o si hay un repositorio público (la carpeta de OneDrive
   enlazada en el Excel del normograma es personal y no se usó)?
6. **Sigla:** ¿`MCU` (propuesto), `MINCULTURA` u otra? `MC` ya se usa en
   `samai`.
7. **Fecha:** en la v1 mínima, ¿fecha de publicación de la tabla
   (propuesto, siempre presente) o de expedición (sólo en 2 de 6 filas)?
