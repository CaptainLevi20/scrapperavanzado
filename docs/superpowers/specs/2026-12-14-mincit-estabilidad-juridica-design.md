# MinCIT — Contratos de Estabilidad Jurídica (sección nueva de `mincit`) — diseño

**Fecha:** 2026-12-14
**Entidad:** Ministerio de Comercio, Industria y Turismo (familia existente
`mincit`, sigla `MCIT`)
**Estado:** pendiente de aprobación del administrador. No hay código: este
documento es sólo el diseño (paso 3 de `docs/guia-integracion-fuentes.md`).

> El enlace que dio el usuario
> (`https://www.mincit.gov.co/minindustria/temas-de-interes/contratos-de-estabilidad-juridica`)
> **no es un listado de normatividad** ni una página del "Comité de
> Estabilidad Jurídica" con actas o decisiones. Es una página informativa
> de Kentico ("Temas de interés" del Viceministerio de Industria, "Última
> actualización: 27 de julio de 2026") sobre un régimen **derogado**: la
> Ley 963 de 2005 (contratos de estabilidad jurídica) fue derogada por el
> artículo 166 de la Ley 1607 de 2012, y desde el 26 de diciembre de 2012 no
> se pueden pedir contratos nuevos. La página es un archivo histórico: 92
> PDF, **casi todos de 2005 a 2014**. El Comité no publica actas,
> conceptos ni decisiones en ella.

## Objetivo

Decidir si vale la pena sumar a la familia `mincit` lo que publica esa
página y, si se aprueba, cómo. **Recomendación: no agregarla** (ver
"Recomendación"). Lo que sigue describe la página y la integración mínima
por si el administrador decide traerla igual.

### Qué hay en la página (verificado el 2026-12-14, una sola petición)

| Bloque | Documentos (PDF únicos) | Años | Desde 2015 | Qué son |
|---|---|---|---|---|
| Prima Contratos de Estabilidad Jurídica | 8 | 2012-2017 | **3** (oficios del 11/02/2015, 08/03/2016 y 11/01/2017) | 6 oficios anuales sobre la prima (PDF escaneados, sin texto) + Resolución 1732 de 2012 y Resolución 2657 de 2014 **del Ministerio de Hacienda** (metodología de la prima). |
| Normatividad y Jurisprudencia → Normatividad | 12 | 2005-2022 | **1** (Resolución 001 del 20/05/2022 del Comité) | Ley 963/2005, Decreto 2950/2005, Decreto 1474/2008, CONPES 3366 y 3406, Ley 1430/2010, Ley 1450/2011, Ley 1607/2012, Resolución 2233/2005 (MinCIT, secretaría técnica del Comité) y las resoluciones 01/2005, 0002/2008 y 001/2022 **del Comité de Estabilidad Jurídica** (su reglamento y sus dos reformas). |
| Normatividad y Jurisprudencia → Jurisprudencia | 5 | 2006-2012 | 0 | Sentencias C-242/2006, C-320/2006, C-961/2006, C-077/2012, C-785/2012 de la Corte Constitucional. |
| Contratos de Estabilidad Jurídica en Ejecución | 67 (31 contratos + 36 otrosíes) | contratos 2007-2014; otrosíes 2009-2018 | **1** (Otrosí No. 2 del 30/10/2018, contrato de Compañía de Galletas Noel, 2009) | Contratos `EJ-NN de AAAA` entre la Nación (MinCIT, MinHacienda, MinMinas, MinTransporte, MinTIC, MinAgricultura) y empresas privadas (Bavaria, Argos, EPM, ISA, Comcel, Bimbo, Jerónimo Martins…), y sus otrosíes. |
| **Total** | **92** | | **5** | |

Contratos por año de firma (carpeta del enlace): 2007: 3, 2008: 31, 2009:
23, 2010: 8, 2012: 1, 2014: 1 (los números incluyen otrosíes, que cuelgan
de la carpeta del contrato). El último contrato es el EJ-01 de 2014
(Jerónimo Martins Colombia); el último documento nuevo de cualquier clase
es el oficio de prima de enero de 2017 y el otrosí de octubre de 2018.

### Lo que ya trae la familia

La **Resolución 001 del 20 de mayo de 2022** del Comité **ya entra hoy**
por `/normatividad/resoluciones/2022` (fila 2 de la tabla `Listado`,
expedición 20/05/2022, publicación 28/12/2022, 601 KB, enlace
`/getattachment/230c56b7-…/Resolucion-001-del-20-de-mayo-de-2022.aspx`)
con el título `R_MCIT_0001_2022`. El PDF de la página de estabilidad
jurídica pesa lo mismo (616.338 bytes). Es decir, **de los 5 documentos
desde 2015, 1 ya está y 4 son nuevos** (3 oficios de prima y 1 otrosí).

## Recomendación

**En contra.** Razones:

1. **No es normatividad del ministerio.** Lo normativo de la página son
   leyes, decretos y CONPES de 2005-2012 (fuera del piso de 2015 y, los
   decretos y leyes, del Gobierno o del Congreso), dos resoluciones de
   MinHacienda y las resoluciones del Comité, cuya única expedida desde
   2015 ya la trae `mincit`. El resto son **contratos** entre la Nación y
   empresas, sus otrosíes y oficios administrativos sobre la prima.
2. **Régimen cerrado.** Ley 963 derogada desde 2012; no se celebran
   contratos nuevos. Desde 2015 hay 4 documentos nuevos y ninguno desde
   2018. Una sección que no va a recibir nada no aporta a la corrida
   diaria y sí suma una página frágil que mantener.
3. **Sin fechas fiables.** La página no tiene la tabla `Listado` de
   `/normatividad` (sin columnas de expedición ni de publicación): la
   fecha sólo está en el texto libre ("Oficio 11 de enero de 2017",
   "Otrosí No. 2 del 30 de octubre de 2018", y para muchos otrosíes ni
   eso: "Otrosí N° 1"). Los archivos se volvieron a subir en la migración
   del sitio (`Last-Modified` de julio de 2026 en todos), así que tampoco
   sirve el encabezado HTTP.
4. Si el interés es jurídico (los contratos como "normas particulares"
   de estabilidad), lo correcto sería una **carga única** del archivo
   histórico, no una sección de la corrida diaria (pregunta 2).

Si el administrador decide traerla igual, la propuesta mínima es la de
abajo.

## Secciones propuestas (sólo si se aprueba)

| Bloque | tipo | título | Docs ≥ 2015 | Docs totales |
|---|---|---|---|---|
| Contratos en ejecución (contratos) | `Contrato de Estabilidad Jurídica` | `CEJ_MCIT_{número}_{año}` (p. ej. `CEJ_MCIT_01_2014`) | 0 | 31 |
| Contratos en ejecución (otrosíes) | `Contrato de Estabilidad Jurídica` | `CEJ_MCIT_{número}_{año}_OTROSI{n}` (p. ej. `CEJ_MCIT_5_2009_OTROSI3`, Leasing Bancolombia) | 1 | 36 |
| Prima (oficios) | `Oficio` | `OF_MCIT_{AAAAMMDD}` (sin número en la página: `OF_MCIT_20170111`) | 3 | 6 |
| Normatividad del Comité (resoluciones) | `Resolución` | `R_CEJ_{número}_{año}` (sigla propia del Comité, para no chocar con `R_MCIT_0001_2022`) o **excluir 2022** por estar ya | 0 nuevas | 3 |

`CEJ` y `OF` no existen hoy como prefijos en el proyecto (`grep`: 0
coincidencias de `CEJ_` y de `OF_` en `core/`); se proponen nuevos
(pregunta 4). El "número" del contrato es el de la serie `EJ-NN` (tal cual,
regla del 2026-11-26: sin poner ni quitar ceros); el año es el del contrato,
no el del otrosí.

Propuesto **fuera** en cualquier caso: leyes, decretos, CONPES, sentencias
y las dos resoluciones de MinHacienda (son de otras entidades y anteriores
a 2015; las leyes y decretos ya los trae `mincit` desde `/normatividad`
cuando son del sector, y las sentencias son de la Corte Constitucional).

## Construcción del sitio

- **Kentico** (mismo host y plataforma que `/normatividad`), sin WAF, sin
  captcha, sin desafío de JavaScript; respondió `200` a `requests` con
  `User-Agent` de navegador. TLS válido (no hace falta `verify=False`).
- **Una sola página**, ~158 KB, sin paginación ni filtros. No tiene la
  tabla `<table id="Listado">` que lee `_extraer_filas`; el contenido son
  bloques de acordeón con títulos (`2014`, `2012`… `2007`,
  "N - Contrato de Estabilidad Jurídica") y párrafos con un `<a>` por
  documento y una línea descriptiva ("Celebrado entre la Nación,
  Ministerio de … y la Sociedad …").
- Enlaces: `/getattachment/minindustria/temas-de-interes/contratos-de-estabilidad-juridica/<bloque>/<año>/<n>-contrato-de-estabilidad-juridica/<slug>/<archivo>.pdf.aspx`.
  **No usan GUID** (a diferencia de `/normatividad`, que enlaza
  `/getattachment/<guid>/…`): la ruta depende del árbol de páginas de
  Kentico, así que un cambio de nombre de carpeta cambia el enlace. La
  ruta redirige a `/mincit_files/mincit/<xx>/<guid>.pdf`
  (`application/pdf`, con `Content-Length`, `ETag`, `Last-Modified`): la
  revisión de republicación por `HEAD` funciona.
- Los oficios de prima son PDF **escaneados** (sin capa de texto): no se
  puede leer el número ni el remitente del PDF.
- Inconsistencias del sitio: carpetas `1-contrato-de-estabilidad-juridica`
  y `1-contrato-de-estabilidad-juridica-1` en el mismo año (2008); la
  numeración "N - Contrato" de la página no es el número `EJ-NN` del
  contrato; entradas sin contrato y sólo con otrosíes (2008 "2 -" y "7 -",
  2009 "7 -"); entrada "4 - Contrato" de 2008 vacía; CONPES 3406 enlaza
  un archivo llamado `conpes-3366.pdf`.

## Fechas y número (sólo si se aprueba)

- **Fecha**: del texto del enlace o de su línea, con
  `(\d{1,2}) de (enero|…|diciembre) de (\d{4})` ("Oficio 11 de enero de
  2017" → `2017-01-11`; "Otrosí No. 2 del 30 de octubre de 2018" →
  `2018-10-30`). Si no hay día, el año del slug (`otrosi-no-1-de-2012`) o
  de la carpeta del contrato con `AAAA-01-01` y aviso. `f_public =
  f_providencia` = esa fecha (la página no tiene fecha de publicación).
  Como la familia usa `filters_by_publication_date = True` y filtra por
  `f_public`, aquí se filtraría por la fecha del documento; se documenta
  como excepción de la sección.
- **Número**: `EJ-?\s*(\d+)\s+de\s+(\d{4})` en el texto del contrato
  ("Contrato de Estabilidad Jurídica EJ- 8 de 2009", "Contrato EJ-03 de
  2009"); otrosí: `Otro\s*s[ií]\s*(?:N[°º.o]*\s*)?(\d+)`.
- **Identidad**: `doc_id_uses_publication_date` ya es `True` en la familia;
  como estas fechas salen de texto libre, cualquier corrección de redacción
  cambiaría la fecha y volvería a bajar el archivo. Riesgo bajo (la página
  casi no cambia).

## Cambios en la familia existente (sólo si se aprueba)

- `core/scrapers/families/mincit.py`: una función nueva
  `_scrap_estabilidad_juridica(session, fini, ffin, on_progress)` que pide
  la página una vez por corrida, recorre los `<a href^="/getattachment/minindustria/temas-de-interes/contratos-de-estabilidad-juridica/">`
  del bloque de contratos (y del de prima, si se aprueba), arma número y
  fecha con los patrones de arriba y devuelve `RawDocModel`. Se llama al
  final de `scrap()`, después de `_PAGINAS_SUELTAS`, con el mismo manejo
  de error (aviso y sigue) y la misma deduplicación por URL. No cambia
  nada de las cuatro categorías actuales ni sus títulos.
- Sin cambios en `core/seed.py`, `tests/test_seed.py` ni
  `families/__init__.py` (misma familia, misma fuente).
- `tests/families/test_mincit.py`: fragmento real de la página (un
  contrato con dos otrosíes, un otrosí con fecha completa, un oficio de
  prima) para probar número, fecha, título, filtro por fecha, un enlace
  sin fecha (aviso), la página caída (aviso y las demás categorías siguen)
  y que el resto de categorías no cambia.
- Ficha de MinCIT en `docs/guia-despliegue-sistemas.md`: una línea con lo
  que se agrega.
- Volumen: 4 documentos desde 2015 (≈ 1 MB); 92 si se hace la carga
  histórica completa.

## Riesgos

- Enlaces por ruta de árbol (no GUID): un renombre de carpeta en Kentico
  cambia todas las URL y la corrida bajaría todo otra vez como nuevo.
- Estructura de acordeón sin tabla: más frágil que `Listado`; un rediseño
  la rompe sin aviso (se mitigaría con un aviso si la página no trae
  ningún enlace reconocible).
- La página puede desaparecer en una limpieza de "Temas de interés" por
  tratarse de un régimen derogado.

## Fuera de alcance

- Leyes, decretos, CONPES, sentencias y resoluciones de MinHacienda de la
  página (de otras entidades y/o anteriores a 2015).
- Actas o decisiones del Comité de Estabilidad Jurídica: **no se publican**
  en esta página ni en `/normatividad` (sólo sus tres resoluciones de
  reglamento).
- Otras páginas de "Temas de interés" del Viceministerio de Industria.

## Preguntas para el usuario / administrador

1. **¿Se descarta la sección (recomendado)?** Desde 2015 hay 4 documentos
   nuevos (3 oficios de prima 2015-2017 y 1 otrosí de 2018), ninguno desde
   2018, y la única resolución del Comité posterior a 2015 (001/2022) ya
   entra como `R_MCIT_0001_2022`.
2. Si interesa el archivo de contratos por su valor jurídico, **¿carga
   única** de los 67 contratos y otrosíes (2007-2018) en vez de sección de
   la corrida diaria?
3. **¿Qué se entendía por "Comité de Estabilidad Jurídica"?** Si el
   usuario esperaba actas o decisiones del Comité, no están publicadas;
   habría que pedirlas a MinCIT (correo de contacto de la página) o
   descartarlas.
4. Si se aprueba: **prefijos y tipos** `CEJ_MCIT_…` (tipo `Contrato de
   Estabilidad Jurídica`, otrosí con sufijo `_OTROSI{n}`) y `OF_MCIT_AAAAMMDD`
   (tipo `Oficio`) para los oficios de prima, ¿o se dejan fuera los
   oficios?
5. Si se aprueba: las resoluciones del **Comité** de 2005 y 2008 (antes del
   piso): ¿fuera (propuesto)?
