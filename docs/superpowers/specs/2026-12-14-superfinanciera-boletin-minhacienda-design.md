# Superfinanciera — Boletín Minhacienda, capítulo Superintendencia Financiera (sección nueva de `superfinanciera`) — diseño

**Fecha:** 2026-12-14
**Entidad:** Superintendencia Financiera de Colombia (familia existente
`superfinanciera`, sigla `SF`)
**Estado:** pendiente de aprobación del administrador. No hay código: este
documento es sólo el diseño (paso 3 de `docs/guia-integracion-fuentes.md`).

> La publicación 20046
> (`/publicaciones/20046/normativanormativa-generalboletin-minhacienda-capitulo-superintendencia-financiera-20046/`)
> es el **índice del boletín oficial** en el que la SFC publica sus actos
> (el "capítulo Superintendencia Financiera" del Boletín del Ministerio de
> Hacienda). Cada boletín (≈ 4 al mes) enumera las resoluciones, cartas
> circulares y circulares externas que trae, con enlace a cada acto, y un
> enlace "Copia de Boletín". **Los actos son los mismos archivos que ya
> trae la sección `normativa` (publicación 20149)**: 2.896 de 2.921 enlaces
> desde 2015 apuntan al mismo `idFile`, y los 25 restantes también están en
> 20149 (con otro `idFile` o bajo el año anterior). Lo único que no está en
> 20149 es la "Copia de Boletín" (un **ZIP** con esos mismos archivos más un
> `index.htm`), 59 hojas de "Requerimientos" (2015-2019) y una resolución
> del Consejo Asesor (2025).

## Objetivo

Decidir si se agrega a `superfinanciera` una sección "Boletín" y cómo.
**Recomendación: no agregarla** (ver "Recomendación"); lo que sigue
documenta el sitio y la integración posible por si el administrador la
quiere igual.

### Qué hay (recorrido completo 2015-2026, hecho el 2026-12-14)

| Contenido de las páginas mensuales | 2015 | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | Total | ¿Está en 20149? |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Boletines (número) | 38 (326-363) | 33 | 34 | 41 | 47 | 48 | 46 | 43 | 41 | 48 | 52 | 47 (797-843) | **518** | No (20149 sólo trae el número en la columna `Boletín*`) |
| Resoluciones | 123 | 116 | 155 | 83 | 134 | 135 | 104 | 109 | 130 | 174 | 129 | 112 | 1.504 | Sí (salvo 1, ver abajo) |
| Cartas circulares | 110 | 87 | 100 | 82 | 90 | 80 | 77 | 83 | 74 | 79 | 73 | 83 | 1.018 | Sí |
| Circulares externas (incl. 2 conjuntas de 2021) | 53 | 55 | 41 | 37 | 35 | 43 | 37 | 29 | 18 | 19 | 22 | 12 | 401 | Sí |
| Anexos de los actos | 59 | 67 | 59 | 50 | 55 | 44 | 55 | 50 | 31 | 34 | 31 | 26 | 561 | 558 sí (mismo `idFile`) |
| "Requerimientos" (`.xlsx`) | 26 | 18 | 8 | 2 | 5 | | | | | | | | 59 | No |
| "Copia de Boletín" (`.zip`) | 38 | 33 | 34 | 41 | 47 | 48 | 46 | 43 | 41 | 48 | 52 | 47 | 518 | No |

(Años por la página mensual del boletín. Boletines consecutivos del 326 al
843, sin huecos ni números repetidos; "Copia de Boletín" exactamente una
por boletín.)

**Cruce con 20149** (se recorrieron las 36 páginas de año 2015-2026 de 20149
más Resoluciones 2013 y 2014, con `_parse_pagina_anio` de la familia):

- 2.896 de 2.921 actos: **mismo `idFile`** → mismo enlace → el worker ya
  los tiene; serían duplicados exactos.
- 17 resoluciones de los boletines de 2015-2016 son de **2013-2014**
  (p. ej. Resolución 2219 del 15/12/2014, publicada en el boletín 327 del
  30/01/2015): están en 20149 bajo 2013/2014, mismo `idFile`.
- 7 actos con la misma clave (tipo, número, año) que en 20149 pero otro
  `idFile` (re-cargas: R 1511/2015, R 0309/2017, CC 100/2017, CC 32 y
  33/2023, CC 15/2024, y CC 55/2023, cuyo enlace en 20046 es una ruta
  relativa rota `cc55_23.pdf`). Traerlos duplicaría el documento con otro
  enlace.
- **1 acto que no está en 20149:** "Resolución Consejo Asesor de la SFC
  01" (boletín de mayo de 2025, `idFile=1075894`).

## Recomendación

**En contra de una sección nueva.** La publicación 20046 es otra vista de
lo mismo que ya trae `normativa.py`:

1. **Los actos ya están.** 99 % con el mismo enlace; el resto, re-cargas o
   años anteriores ya cubiertos. Una sección por actos sólo produciría
   duplicados (y con otro `doc_id` en los 7 casos de re-carga).
2. **La "Copia de Boletín" no es un boletín en PDF.** Es un ZIP
   (`842-1126.zip`, `327_0115.zip`…) con los mismos PDF/DOC/XLS de los
   actos más un `index.htm` (la tabla de contenido: "No. 327 Volumen 11
   Enero 30 de 2015 · Páginas 44 · Resolución 2219 (Diciembre 15)… (Página
   1)"). Muestras de 2015, 2021 y 2026: las tres traen `index.htm(l)`.
   **`core/verificacion_archivos.py` rechaza un ZIP con un `.htm` dentro**
   (`_EXTENSIONES_PERMITIDAS_EN_ZIP`), así que los 518 quedarían como
   fallidos. Aceptarlos exigiría cambiar la verificación (fuera de la
   familia; la guía dice que eso se consulta) para guardar ~518 ZIP que
   repiten archivos que ya están.
3. **"Requerimientos" no es normatividad y trae datos personales.** Son
   hojas `.xlsx` (2015-2019) de notificación por aviso: "Ante la
   imposibilidad de ubicar a las personas que se relacionan a
   continuación…", con nombre del peticionario, radicado y funcionario. No
   deberían entrar al repositorio.
4. Lo único nuevo con valor jurídico es **una** resolución del Consejo
   Asesor (2025).

Alternativas más útiles que una sección (preguntas 2 y 3):

- **Traer sólo la Resolución del Consejo Asesor** como caso suelto (o
  ignorarla).
- **Usar el boletín como dato, no como documento:** la fecha del boletín
  es la fecha de **publicación** del acto (la de 20149 es la de expedición:
  la Resolución 2219 de 2014 es del 15/12/2014 y salió en el boletín del
  30/01/2015). Podría guardarse en `detalle` ("Boletín 327 del
  30/01/2015, página 1"). Hoy la columna `Boletín*` de 20149 ya trae el
  número y `normativa.py` la ignora a propósito; sumar la fecha obligaría
  a pedir además 12 páginas mensuales por año de la corrida. No se propone
  en v1.

## Sección propuesta (sólo si se aprueba pese a lo anterior)

| Sección | Origen | tipo | título | Docs desde 2015 |
|---|---|---|---|---|
| Boletín (copia completa) | enlace "Copia de Boletín" de cada boletín | `Boletín` | `BOL_SF_{número}_{año}` (p. ej. `BOL_SF_842_2026`) | 518 (≈ 0,2-1,5 MB c/u; ≈ 400-500 MB en total, estimado con 3 muestras) |
| Resolución del Consejo Asesor | enlace "Resolución Consejo Asesor de la SFC NN" | `Resolución` | `R_SF_CA_{número}_{año}` (`R_SF_CA_01_2025`) | 1 |

- Prefijo `BOL` como `supersalud` (`BOL_SNS_…`), `supersociedades`
  (`BOL_SS_…`) y `minsalud` (`BOL_MSPS_…`). Aquí basta número y año (el
  número es consecutivo global, no por trimestre ni mes). Número tal cual
  (regla del administrador del 2026-11-26).
- Tipo `Boletín` y no `Boletín Jurídico` (no es un boletín de conceptos
  como los de Supersalud/Supersociedades, sino la gaceta de actos).
- Fuera en cualquier caso: los actos y anexos sueltos (duplicados de
  20149), los "Requerimientos" (datos personales) y los enlaces sin texto
  (4: `''`, `'('`, todos con `idFile` que ya está en 20149).
- **Condición previa:** que la verificación de archivos acepte `.htm` /
  `.html` dentro de un ZIP (o que los boletines se guarden sin verificar),
  decisión que no es de esta familia (pregunta 4).

## Construcción del sitio

- **Misma plataforma** que 20149 (CMS de publicaciones de la SFC,
  `loader.php`). Sin WAF, sin captcha ni desafío de JavaScript; `200` con
  `requests` y `User-Agent` de navegador, sin cookies obligatorias. TLS
  válido. Lento: entre 4 y 15 s por página mensual (~210 KB) durante el
  recorrido (144 páginas + 38 de 20149 a ~1 petición cada 1,5 s de pausa
  tardaron ~45 min).
- **Índice** (20046): una tabla `año × mes` de 2013 a 2026 (14 filas × 12
  meses, todas con enlace; diciembre de 2026 ya existe y se va llenando).
  Los `href` son **inconsistentes**: ruta completa
  (`/publicaciones/10084021/normativa/…/enero--10084021/`), id corto
  (`/10115979`), `/jsp/10114897`, `/publicaciones/10102664` y hasta
  `publicacion10102379` (relativo, roto tal cual). Lo estable es el **id de
  8 dígitos**: `https://www.superfinanciera.gov.co/publicaciones/<id>/`
  redirige siempre a la página buena (probado en los 144 meses).
- **Página mensual**: contenido libre de editor dentro de
  `<div class="pgel">`: por cada boletín un `<h2>Boletín 842 de
  30/11/2026</h2>` seguido de `<ul><li>` con `<a href="/loader.php?lServicio=Tools2&lTipo=descargas&lFuncion=descargar&idFile=N">Resolución 1908</a> (Noviembre 30). <descripción> (Página 1)`,
  `Anexo` como `<a>` adicional dentro del mismo `<li>`, y al final
  `<a …>Copia de Boletín</a>`. Mismo formato de 2015 a 2026 (con `&nbsp;`
  entre palabras en los años viejos: "Copia\xa0Boletín",
  "Circular\xa0Externa").
- **Descarga**: `loader.php?…&idFile=N` → `200`,
  `application/octet-stream`, `Content-Disposition: attachment;
  filename="842-1126.zip"` (boletín: `<número>-<MMAA>.zip` o
  `<número>_<MMAA>.zip`), **sin `Content-Length`** (igual que en 20149).

## Fecha y número (sólo si se aprueba)

- Del `<h2>`: `Bolet[ií]n\s*(\d+)\s*de\s*(\d{1,2})/(\d{1,2})/(\d{4})`.
  `f_public = f_providencia` = fecha del boletín (es su fecha de
  publicación y de "expedición"). Número = grupo 1.
- **Fechas con mes y día invertidos**: boletines 778, 779 y 780 (agosto de
  2025) dicen `08/15/2025`, `08/22/2025`, `08/29/2025`. Regla: si el
  "mes" es > 12, se invierte; si la fecha no cuadra con el mes de la
  página, aviso.
- Respaldo del número: el nombre del ZIP (`842-1126.zip` → 842).
- Filtro: por año/mes de la página (sólo se piden los meses del rango
  `[fini, ffin]`, más el mes anterior por boletines de fin de mes cargados
  tarde) y luego por la fecha del boletín.
- Identidad: el `idFile` del ZIP es estable; se deja
  `doc_id_uses_publication_date` en su valor por defecto como en el resto
  de la familia.

## Cambios en la familia existente (sólo si se aprueba)

- Módulo nuevo `core/scrapers/families/superfinanciera/boletin.py` con
  `scrap_boletin(fini, ffin, source, limit, stop_event, on_progress)`:
  pide el índice 20046, saca el id de 8 dígitos de cada mes del rango,
  pide esas páginas y arma un `RawDocModel` por "Copia de Boletín" (y por
  la resolución del Consejo Asesor, si se aprueba). Aviso y sigue si un
  mes falla o no tiene `div.pgel`; aviso si el índice no trae ningún mes.
- `superfinanciera/__init__.py`: llamar a `boletin.scrap_boletin` después
  de `normativa` y antes de `conceptos`, con el mismo manejo de `limit` y
  `stop_event`.
- Sin cambios en `normativa.py`, `conceptos.py`, `core/seed.py`,
  `tests/test_seed.py` ni `families/__init__.py` (misma familia y fuente).
- Pruebas nuevas `tests/families/test_superfinanciera_boletin.py` con
  `responses` y fragmentos reales (índice con las cinco formas de `href`;
  mes de noviembre de 2026; mes de 2015 con `&nbsp;`; agosto de 2025 con
  fechas invertidas): número, fecha, título, filtro por rango, mes caído,
  `stop_event`, `limit`. Y en `test_superfinanciera_registry.py`, que el
  orden de las tres secciones se respete.
- `core/verificacion_archivos.py` (pregunta 4): permitir `.htm`/`.html`
  dentro de un ZIP, con su prueba. Fuera de la familia.
- Ficha de Superfinanciera en `docs/guia-despliegue-sistemas.md`.

## Riesgos

- Duplicación de espacio: cada boletín repite archivos que ya están
  guardados como actos individuales (~400-500 MB).
- Página de editor libre, no tabla: un cambio de plantilla del editor
  rompe el parser (mitigado con aviso si un mes no trae ningún `<h2>`
  de boletín).
- Enlaces de mes inconsistentes; si el CMS cambia los ids de 8 dígitos,
  el índice deja de resolver.
- Sitio lento: una corrida histórica completa de esta sección son ~145
  páginas (~15-30 min) antes de descargar nada.

## Fuera de alcance

- Los actos y anexos individuales enlazados en el boletín (ya los trae
  `normativa.py` desde 20149).
- "Requerimientos" (notificaciones por aviso con datos personales,
  2015-2019).
- Boletines de 2013-2014 (antes del piso).

## Preguntas para el usuario / administrador

1. **¿Se descarta la sección (recomendado)?** Todo acto del boletín desde
   2015 ya entra por 20149; lo único distinto son los ZIP "Copia de
   Boletín", que repiten esos archivos y hoy los rechaza la verificación.
2. **Resolución del Consejo Asesor de la SFC 01 de 2025** (única pieza que
   no está en 20149): ¿se trae como caso suelto (`R_SF_CA_01_2025`) o se
   ignora?
3. ¿Interesa guardar la **fecha y el número del boletín** de cada acto en
   su `detalle` (fecha de publicación, distinta de la de expedición)?
   Sería un cambio de `normativa.py`, no una sección nueva.
4. Si se aprueba la sección de boletines: ¿se acepta cambiar
   `core/verificacion_archivos.py` para permitir `.htm`/`.html` dentro de
   un ZIP? Sin eso, los 518 boletines quedan fallidos.
5. Si se aprueba: ¿título `BOL_SF_{número}_{año}` y tipo `Boletín`?
