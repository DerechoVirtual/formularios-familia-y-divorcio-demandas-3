---
name: indice
description: "Índice de los 25 formularios de Familia: separación, divorcio y medidas — Demandas y solicitudes III. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Familia: separación, divorcio y medidas — Demandas y solicitudes III: índice de formularios

> Plugin `formularios-familia-y-divorcio-demandas-3` · 25 formularios · normativa revisada el 25-11-2026.

## Qué es

Para las crisis matrimoniales: separación y divorcio de mutuo acuerdo o contencioso, nulidad matrimonial, convenio regulador, medidas provisionales y definitivas y su modificación, pensión compensatoria, uso de la vivienda familiar y su ejecución, con especialidades forales. Los asuntos de los hijos y la economía familiar tienen sus propios plugins.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-familia-y-divorcio-demandas-3:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-familia-y-divorcio`: Demandas y solicitudes I
- `formularios-familia-y-divorcio-demandas-2`: Demandas y solicitudes II
- `formularios-familia-y-divorcio-demandas-4`: Demandas y solicitudes IV
- `formularios-familia-y-divorcio-contestaciones-y-recursos`: Contestaciones y oposiciones y Recursos
- `formularios-familia-y-divorcio-tramite`: Escritos de trámite
- `formularios-familia-y-divorcio-documentos`: Comunicaciones y cartas, Actas, estatutos y escrituras y Contratos y pactos

### Demandas, peticiones y solicitudes iniciales (25)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0024 | Demanda de modificación de medidas definitivas porque el progenitor custodio cambia de domicilio | `demanda-modificacion-medidas-definitivas-porque-civ-0024` |
| CIV-0038 | Demanda de nulidad canónica por grave defecto de discreción de juicio y prórroga de competencia | `demanda-nulidad-canonica-grave-defecto-discrecion-civ-0038` |
| CIV-0055 | Demanda de nulidad matrimonial ante el Tribunal Eclesiástico | `demanda-nulidad-matrimonial-ante-tribunal-eclesiastico-civ-0055` |
| CIV-0082 | Demanda de juicio ordinario para reclamar derechos sobre bienes adjudicados como privativos | `demanda-juicio-ordinario-reclamar-derechos-sobre-civ-0082` |
| CIV-0088 | Demanda de nulidad del matrimonio cuando no hay hijos menores | `demanda-nulidad-matrimonio-cuando-no-hay-hijos-menores-civ-0088` |
| CIV-0098 | Demanda de separación contenciosa con hijos menores y mayores dependientes y petición de medidas | `demanda-separacion-contenciosa-hijos-menores-mayores-civ-0098` |
| CIV-0124 | Demanda de modificación de las medidas definitivas de un proceso matrimonial (Derecho catalán) | `demanda-modificacion-medidas-definitivas-proceso-civ-0124` |
| CIV-0150 | Demanda de reducción de la pensión alimenticia por el aumento de ingresos del progenitor custodio | `demanda-reduccion-pension-alimenticia-aumento-ingresos-civ-0150` |
| CIV-0195 | Demanda de juicio ordinario para anular el convenio regulador por vicio del consentimiento | `demanda-juicio-ordinario-anular-convenio-regulador-civ-0195` |
| CIV-0250 | Demanda de mutuo acuerdo de medidas paternofiliales | `demanda-mutuo-acuerdo-medidas-paternofiliales-civ-0250` |
| CIV-0297 | Demanda de separación con hijos menores que sustituye por definitivas las medidas previas | `demanda-separacion-hijos-menores-sustituye-definitivas-civ-0297` |
| CIV-0313 | Demanda de reconocimiento y ejecución de sentencia suiza de divorcio (tratado de 1896) | `demanda-reconocimiento-ejecucion-sentencia-suiza-civ-0313` |
| CIV-0316 | Demanda de separación con hijos menores y solicitud simultánea de medidas provisionales | `demanda-separacion-hijos-menores-solicitud-simultanea-civ-0316` |
| CIV-0326 | Demanda de mutuo acuerdo de modificación de medidas definitivas sobre guarda y custodia | `demanda-mutuo-acuerdo-modificacion-medidas-definitivas-civ-0326` |
| CIV-0330 | Demanda de nulidad matrimonial por defecto de forma con indemnización al cónyuge de buena fe | `demanda-nulidad-matrimonial-defecto-forma-civ-0330` |
| CIV-0331 | Demanda de nulidad matrimonial por error en la identidad o cualidades del cónyuge, con indemnización | `demanda-nulidad-matrimonial-error-identidad-cualidades-civ-0331` |
| CIV-0349 | Demanda de modificación del convenio regulador pedida por ambos cónyuges o uno con el otro | `demanda-modificacion-convenio-regulador-pedida-ambos-civ-0349` |
| CIV-2211 | Demanda de separación con medidas provisionales y pensión compensatoria temporal | `demanda-separacion-medidas-provisionales-pension-civ-2211` |
| CIV-2212 | Demanda de separación con pensión compensatoria en una prestación única | `demanda-separacion-pension-compensatoria-prestacion-civ-2212` |
| CIV-2216 | Demanda de separación con medidas provisionales y pensión compensatoria indefinida | `demanda-separacion-medidas-provisionales-pension-civ-2216` |
| CIV-2251 | Demanda de juicio verbal del hijo mayor de edad que reclama alimentos a sus padres divorciados | `demanda-juicio-verbal-hijo-mayor-edad-reclama-civ-2251` |
| CIV-2253 | Demanda de medidas provisionales coetáneas a la separación, nulidad o divorcio con hijos menores | `demanda-medidas-provisionales-coetaneas-separacion-civ-2253` |
| CIV-2259 | Demanda de medidas provisionales coetáneas a la separación o divorcio con alimentos a hijos mayores | `demanda-medidas-provisionales-coetaneas-separacion-civ-2259` |
| CIV-2263 | Demanda de nulidad matrimonial por error en las cualidades personales del otro contrayente | `demanda-nulidad-matrimonial-error-cualidades-civ-2263` |
| CIV-2289 | Demanda de medidas provisionales con hijos menores y petición de litisexpensas | `demanda-medidas-provisionales-hijos-menores-peticion-civ-2289` |
