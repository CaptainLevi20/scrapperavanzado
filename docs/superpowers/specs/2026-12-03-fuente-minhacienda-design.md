# Fuente Ministerio de Hacienda y Crédito Público (Minhacienda) — diseño

**Fecha:** 2026-12-03
**Entidad:** Ministerio de Hacienda y Crédito Público (`minhacienda`, sigla propuesta `MHCP`)
**Estado:** pendiente de aprobación del administrador. **Recomendación: la
fuente sigue pausada** (el sitio sigue detrás de Radware Bot Manager).

> El enlace que dio el usuario (`https://www.minhacienda.gov.co/resoluciones-2026`)
> es una página de **Liferay DXP** con una "Biblioteca de documentos"
> (portlet `document_library`, instancia `rcan`). Igual que en el intento
> anterior (ver paso 2, punto 6 de `docs/guia-integracion-fuentes.md` y
> `2026-08-13-fuente-mininterior-design.md`), **todo el contenido del sitio
> pasa por el desafío JavaScript de Radware Bot Manager**. Según la regla del
> proyecto no se intenta saltar: no se resuelve el desafío, no se usa un
> navegador automatizado para pasarlo ni se falsifica la huella del cliente.
> Este diseño sólo documenta la evidencia, lo que se sabe de la estructura y
> las alternativas legítimas que se probaron.

## Objetivo

Familia de scraper `minhacienda`, con las resoluciones y circulares que
expide el Ministerio. **No se puede construir hoy** desde el sitio oficial.
Lo que se sabe de las secciones sale de los índices públicos de buscadores
(no de leer el sitio), por eso **no hay conteos verificados**:

| Sección | URL | tipo | prefijo de título | Filas desde 2015 |
|---|---|---|---|---|
| Resoluciones y circulares 2015-2025 | `/normativa/resoluciones-y-circulares/<año>` (una página por año, cada una con su propia instancia del portlet: `wpis` 2016, `tgkb` 2017, `kqhs` 2019, `akun` 2020, `kqgs` 2021, `cpwy` 2024…) | `Resolución` / `Circular` | `R_MHCP_{número}_{año}` / `C_MHCP_…` / `CE_MHCP_…` (circular externa) | no medible (bloqueado) |
| Resoluciones 2026 | `/resoluciones-2026` (instancia `rcan`) | `Resolución` / `Circular` | ídem | no medible; un buscador muestra "Número de elementos 22" en una carpeta, y números hasta la 1630 (17-07-2026), lo que sugiere >1.500 resoluciones al año en total |
| CONFIS — resoluciones | `/confis/resoluciones/<año>` | `Resolución` | por decidir (pregunta 4) | no medible |
| Resoluciones PAP (COVID-19) | `/normativa/covid-19/resoluciones-pap` | `Resolución` | `R_MHCP_…` | no medible; sólo 2020-2021 |
| Presupuesto de emergencia | `/presupuesto-emergencia` | `Resolución` | `R_MHCP_…` | no medible; 2022 |

Los decretos y leyes del sector **no** se proponen aquí: no son actos del
Ministerio y ya los cubre el código común `D…`/`L…` (ver Integración).

## Construcción del sitio

Pruebas del 2026-12-03 (~22:47 UTC) con `requests` y un `User-Agent` de
navegador corriente, sin cookies previas, una petición por URL:

- **Vendedor:** Radware Bot Manager (antes ShieldSquare / "perfdrive").
  Toda URL de contenido responde en el primer salto:

  ```
  HTTP 302
  server: rdwr
  Location: https://validate.perfdrive.com/6d681a70928cb440a30ccb4f8b66356a/?ssa=…&ssc=<URL pedida>&…&ssk=botmanager_support@radware.com&…
  ```

  y la página de destino (`200`, 14 KB, `via: 1.1 google`) se titula
  **"Radware Bot Manager Block"**: un script que arma `SSJSConnectorObj`,
  pone cookies `__uzma`/`__uzdbm_*` y exige ejecutar JavaScript.
- **URL bloqueadas** (todas `302` → `validate.perfdrive.com`):
  `/`, `/resoluciones-2026`, `/normativa/resoluciones-y-circulares`,
  `/confis/resoluciones/2026`,
  `/resoluciones-2026/-/document_library/rcan/view_file/3385547`
  (ficha de un archivo), `/c/document_library/get_file?fileEntryId=…`,
  `/documents/d/guest/…`, `/w/<artículo>`, la API JSON de Liferay
  (`/api/jsonws`) y la API headless (`/o/headless-delivery/v1.0/…`).
  `http://` → `301` a `https://` con `server: rdwr` (también pasa por
  Radware).
- **URL que no pasan por Radware** (responde Liferay directo, cabecera
  `Liferay-Portal: Liferay Digital Experience Platform`):
  - `/robots.txt` (`Disallow:` vacío: robots **no** prohíbe nada; el
    bloqueo es del bot manager, no de la política de robots).
  - `/sitemap.xml` (índice de 1.083 sitemaps, uno por página Liferay) y sus
    hijos. Listan **páginas y artículos** (`/w/…`, p. ej. 996 noticias),
    **no** archivos de la Biblioteca de documentos: no sirven para saber
    qué resoluciones hay ni sus enlaces.
  - `/documents/<grupo>/<carpeta>/<archivo>.pdf` (el patrón clásico de
    Liferay): una ruta inventada devolvió `404` de Liferay, no el `302` de
    Radware. Es decir, los PDF **podrían** bajarse sin desafío, pero sólo
    conociendo su URL, y la única forma de conocerla es el listado, que está
    bloqueado. Usar listas de terceros (buscadores) para armar URL no es un
    listado confiable ni completo y no se propone.
- `minhacienda.gov.co` sin `www` no responde (timeout); no existe
  `normograma.minhacienda.gov.co`.

**Conclusión:** no hay forma de leer los listados sin pasar el desafío. La
fuente **sigue pausada**. Si algún día el Ministerio retira el bot manager
o publica un listado abierto, se retoma este diseño (pregunta 1).

## Fechas y filtro

No verificable mientras siga bloqueado. Por los nombres de archivo que
muestran los buscadores (`Resolución_1487_junio_30_2026.pdf`,
`Resolucion_0702_marzo_30_2021_Firmada.pdf`,
`Resolución_2653_diciembre_ 28_2020.pdf`), el número y la fecha de
expedición vienen en el título del archivo. Liferay además guarda la fecha
de carga del archivo (posible `f_public`). Piso propuesto: **2015**, como el
resto de ministerios (pregunta 3).

## Número y nombre canónico

- Sigla propuesta **`MHCP`** (la que usan el Diario Oficial y la Rama
  Judicial en sus compilaciones: "MHCP Resolución 942 de 2020"). No choca
  con ninguna sigla actual (`MA`, `MADS`, `MCIT`, `MDEP`, `ME`, `MI`, `MJ`,
  `MME`, `MTRA`, `MVCT`, `MSPS`); `SDHBOG`/`SHACIENDABOG` son de la
  Secretaría de Hacienda de Bogotá, otra entidad.
- Resoluciones `R_MHCP_{número}_{año}`, circulares `C_MHCP_…`, circulares
  externas `CE_MHCP_…`, con el número **tal cual** lo escribe la entidad
  (decisión del administrador del 2026-11-26 para las fuentes nuevas).
- Decretos y leyes, si alguna vez entraran: `codigo_ley_decreto` de
  `core/naming.py` (`D…`/`L…`, rellenado a 4).

## Casos raros

Sin datos: no se pudo leer ninguna página. Se esperan (por los buscadores)
archivos con número sin ceros y con ceros (`0595`, `1630`), sufijos
`_Firmada` y espacios sueltos en el nombre del archivo.

## Volumen esperado

Desconocido. Indicio: la resolución 1630 es del 17-07-2026, así que el
Ministerio expide del orden de **2.500-3.000 resoluciones al año**, aunque
el sitio publique sólo una parte (las de interés general).

## Alternativas legítimas que se probaron

| Alternativa | Resultado | ¿Sirve? |
|---|---|---|
| **Datos abiertos** (`datos.gov.co`, API de catálogo, atribución "Ministerio de Hacienda y Crédito Público - MinHacienda") | 10 conjuntos, todos presupuestales (ejecución PGN, regalías, ingresos). Ninguno de normativa. | No |
| **Gestor Normativo de Función Pública** (`funajax.php?t=ejecuta_busqueda_avanzada2`, la misma API de la familia `funcion_publica`; cadena TLS completada con el intermedio Let's Encrypt `YR1` y `Root YR` cruzado con `ISRG Root X1`) | Entidades `2460` "Ministerio de Hacienda y Crédito Público", `51` "Ministerio de Hacienda", `3483` "Sector Hacienda". **Sólo decretos**: 2024 → 4, 2025 → 12, 2026 → 13; 2015-2022 → 0. **0 resoluciones y 0 circulares** (tipdoc 29, 6, 825). | No para resoluciones. Los decretos ya llegan por el código común `D…` desde otras fuentes. |
| **Diario Oficial** (`svrpubindc.imprenta.gov.co/diario/`, JSF/PrimeFaces, sin protección) | La búsqueda por entidad `05` "Ministerio de Hacienda y Crédito Público (899.999.090-2)" + tipo `03` Resolución + 01/11-30/11/2026 devuelve **10 ediciones** (53.687 … 53.707); con tipo `02` Decreto, 5. Devuelve **ediciones completas del Diario**, no resoluciones sueltas, y el PDF se abre con un postback JSF. | Técnicamente posible, pero sería otra fuente (Imprenta Nacional): habría que partir cada edición en normas. Sólo trae las resoluciones de carácter general que se publican en el Diario. Pregunta 2. |
| **Normogramas de Avance Jurídico** (Cancillería, DIAN, CREG) | Tienen `docs/resolucion_minhacienda_NNNN_AAAA.htm`, pero sólo las que le interesan a cada entidad (Cancillería, mayo de 2016: 1). Las páginas mensuales recientes no existen (Cancillería responde un 200 genérico). | No: selección parcial de terceros. |
| **SUIN-Juriscol** (`www.suin-juriscol.gov.co`) | Cadena TLS incompleta (falta el intermedio Sectigo `Public Server Authentication CA EV R36`; con él responde 200). Hoy es una aplicación Angular; no se investigó su API. Por diseño cubre sobre todo leyes y decretos. | Poco probable para resoluciones; no investigado a fondo. |
| **URF** (Unidad de Regulación Financiera, `www.urf.gov.co`, adscrita al Ministerio) | Liferay **sin** bot manager. `/transparencia/normativa/decretos/2026` lista 10 decretos de 2026 con PDF en `/documents/283253/3083471/…`; publica un inventario normativo en Excel. | Sirve sólo para **decretos** de regulación financiera (que firma el Ministerio). Sería una fuente aparte. Pregunta 5. |

## Fuera de alcance

- Cualquier forma de pasar el desafío de Radware (resolverlo, navegador
  automatizado, cookies copiadas de un navegador, huellas falsas).
- Armar URL de `/documents/…` a partir de buscadores.
- Proyectos de resolución, agenda regulatoria, noticias.

## Integración

**Ningún cambio de código ni de seed** mientras la fuente siga pausada.
Si se retoma:

- Archivos nuevos `core/scrapers/families/minhacienda.py`
  (`@register_family("minhacienda")`) y `tests/families/test_minhacienda.py`;
  import en `core/scrapers/families/__init__.py`; `core/seed.py`
  (`_SOURCE = "Ministerio de Hacienda y Crédito Público"`); conteos en
  `tests/test_seed.py`; ficha en `docs/guia-despliegue-sistemas.md`.
- `minhacienda` entra a `_MINISTERIO_FAMILIES` (`core/db/repository.py`)
  para la dedup de decretos y leyes con los demás ministerios.

## Pruebas

No aplica hasta que se retome. Las mismas del diseño de `dps` (fechas,
número → título, filtro y piso, `stop_event`/`limit`, sección vacía) con
HTML real del listado de Liferay.

## Preguntas para el usuario / administrador

1. **¿Se confirma que Minhacienda sigue pausada?** (Propuesto: sí. El sitio
   entero responde `302` → `validate.perfdrive.com` / "Radware Bot Manager
   Block".) ¿Se le escribe al Ministerio (PQRSD o datos abiertos) pidiendo
   un listado abierto o que se excluya `/normativa` del bot manager?
2. **Diario Oficial:** ¿vale la pena una fuente aparte de la Imprenta
   Nacional (búsqueda por entidad y tipo de norma), sabiendo que entrega
   ediciones completas que habría que partir y que sólo trae las
   resoluciones de carácter general? Serviría también para otras entidades
   bloqueadas, no sólo ésta.
3. **Piso:** ¿2015, como los demás ministerios, si se retoma?
4. **Secciones:** si se retoma, ¿sólo "Resoluciones y circulares", o
   también CONFIS (resoluciones de otro órgano, el Consejo Superior de
   Política Fiscal, con prefijo propio), PAP-COVID y presupuesto de
   emergencia?
5. **URF:** ¿se quiere una fuente aparte para los decretos de regulación
   financiera de la URF (sitio sin bot manager)? Serían decretos `D…` que
   entrarían a la dedup común.
6. **Sigla `MHCP`:** ¿se aprueba?
