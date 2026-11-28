# 008 · Configuración de jurisdicción

**Estado:** aprobada (H1) — 2026-11-16, por la persona que dirige el trabajo como responsable funcional (`AGENTS.md` §4.3), sobre el commit cae6aed (PR #217). Aceptó todas las recomendaciones de la spec salvo la de la decisión 19: el validador de los anexos en la raíz y su CI salen de esta feature (véase «Decisiones de la H1»)
**Enmiendas:** 1 (008-18) y 2 (008-07, 008-03 y 008-47), aprobadas el 2026-11-17 en la H2 (#218) por la misma persona como responsable funcional, con la H1 de esos criterios firmada de nuevo (véase «Enmiendas de la H2»)
_(propuesta → aprobada (H1) → en curso → hecha)_

**Módulo:** `jurisdiction` (carga, validación, aprobación y publicación), con las piezas comunes del motor de ingesta en `platform` (decisión 2), el punto 9 de la lista de preparación de `tax`, los permisos de `platform`, la auditoría de `audit`, el BFF, el frontend y la librería `liv-components` · **Menú:** 1.5.9 · **Tipo de cambio:** crítico (`AGENTS.md` §4.3: configuración de jurisdicción, `backend/**/liv/jurisdiction/**`, `backend/pom.xml`, `backend/bff/**`, migración con RLS, contratos OpenAPI, permisos de acción y `ui/**`)
**Fuentes:** Doc. 03 v0.5 §1 (decisión 1.1), §3.3 (F009, F010), §5 (§5.1 a §5.6), §7, §8 (pendiente 9) y §9 (§9.2 resultado del validador en Ipiales, §9.5 a §9.7); Doc. 01 v0.6 §2 (principios 1, 3, 4, 5, 7, 8 y 9), §3 (menú 1.5.9), §4 y §4.1 (roles, matriz de acciones y permiso `jurisdiction.config.read`), §5 (estados de la vigencia, V‑04 y V‑06), §6.1 (puntos 4 a 9), §6.7, §8 (auditoría), §9 (CA‑05, CA‑12) y §11 (pendiente 8); Doc. 05 v0.2 §5.1 y CA‑5.13; ERD 2.4 (relaciones externas de `ledger` hacia `core.jurisdiction_config`, nota de `tax.fiscal_year` y checklist previo a Flyway); `docs/arquitectura/01` §3.1 (nota 1), §3.2, §5.3 (materialización) y §6 (motor de ingesta); `docs/arquitectura/02` §4.2, §4.3, §5, §7 y §9; feature 004 (spec, decisiones de la H1, de la H2 y del cierre, hallazgos 1 a 6); feature 005 (decisión 6 de la H3 de R3a); feature 007 (decisión 6 de la H1, 007-11 y el puerto `PreparationItemCheck`); ADR 0003, 0025, 0032, 0034 y 0035; `AGENTS.md` §4.3 a §4.6, §5.1 y §5.2; anexos `config_jurisdiccion_plantilla_2026.yaml` y `config_jurisdiccion_52356_2026.yaml` y los casos comunes `1.0.casos.json` y `1.1.casos.json`

> Segunda feature de la Fase 1. La configuración de jurisdicción es la base del motor de liquidación: el motor no tiene reglas en el código y lo lee todo de la configuración publicada (`AGENTS.md` §5.1). Completa el punto 9 de la lista de preparación de la vigencia, que la feature 007 dejó con «Opción aún no disponible».
>
> Todo lo que esta spec dice de las reglas es una **propuesta de diseño pendiente de revisión jurídica** (`AGENTS.md` §8).

## Qué hace

Abre la opción **1.5.9 Configuración de jurisdicción**, que hoy aparece en el menú como «Próximamente». Con ella, la administración tributaria lleva el ciclo de vida del archivo YAML que reúne las reglas de su jurisdicción para una vigencia (Doc. 03 §5.1):

- **Cargar** el YAML de una vigencia de su administración. El sistema guarda el archivo original sin cambios, con su SHA‑256, y lo lee con las reglas de carga segura de la feature 004 (sin alias, etiquetas ni claves repetidas).
- **Validar** el archivo con las reglas CJ01 a CJ16 del Doc. 03 §5.4 y con dos reglas nuevas que propone esta spec (decisión 4). La validación corre en la misma operación que la carga. Da, por cada hallazgo, su clase (error, advertencia o no evaluable), el código de la regla, la ruta del campo y el motivo, y la lista de reglas `POR_CONFIRMAR` que el aprobador debe revisar. Un archivo con errores queda *Con errores* y no sigue; uno sin errores queda *Validada*.
- **Comparar** la versión nueva con la publicada (CJ11): qué cambió, con el valor anterior y el nuevo.
- **Aprobar o rechazar.** Una persona distinta de la que cargó el archivo lo revisa, marca como revisada cada regla `POR_CONFIRMAR` y acepta las advertencias (CJ02, Doc. 03 §5.3).
- **Publicar** la versión aprobada. La publicación es atómica: la versión nueva queda *Publicada*, la anterior queda *Reemplazada*, y se guardan la versión del esquema y la del validador con las que se validó (Doc. 03 §8, pendiente 9). Una corrección es siempre una versión nueva.
- **Consultar** las versiones de cada vigencia, su estado, quién las cargó y aprobó, su resultado de validación, y **descargar** el archivo original.
- **Cumplir el punto 9** de la lista de preparación de la vigencia (opción 1.4): «Configuración de jurisdicción publicada» queda cumplido cuando la vigencia tiene una versión publicada.

El **validador de los anexos en la raíz y su CI** (criterio 004‑13, que la feature 004 dejó para la 1.5.9) no son de esta feature: van en una feature aparte, pequeña (decisión 19 de la H1).

Cada administración ve y maneja solo sus configuraciones. Cada acción queda en la auditoría inmutable.

**Pantallas** (se diseñan en Figma después de la H1, en otra sesión; decisión 20):

| Pantalla | Contenido |
|---|---|
| 1.5.9 · Configuraciones | Vigencias de la administración con su versión publicada y la versión en curso, y la acción «Cargar configuración» |
| 1.5.9 · Cargar configuración | Diálogo para elegir la vigencia y el archivo YAML |
| 1.5.9 · Detalle de la versión | Datos de la versión, el resultado de la validación (errores, advertencias, no evaluables y reglas `POR_CONFIRMAR`), la comparación con la versión publicada (CJ11), la descarga del original y las acciones que correspondan al estado y al rol |
| 1.5.9 · Aprobar, rechazar y publicar | Diálogos: la aprobación con la marca de cada regla `POR_CONFIRMAR` y la aceptación de las advertencias; el rechazo con su motivo; la confirmación de la publicación |

## Por qué

- El motor de liquidación (Fase 2) no puede empezar sin una configuración publicada que leer: tarifas, calendario, redondeo, competencia y distribución están en ella (`AGENTS.md` §5.1). Cada liquidación guarda el `jurisdiction_config_id` con el que se calculó (Doc. 03 §5.6), y `ledger.tax_obligation` ya lo referencia (ERD 2.4).
- Hoy el validador CJ01 a CJ16 solo existe como evaluación a mano del Doc. 03 §9.2. Llevarlo a código confirma ese resultado y protege cada publicación futura.
- La habilitación de la liquidación exige el punto 9 de la lista de preparación (Doc. 01 §6.1). Sin esta feature, ninguna vigencia puede habilitarse.

## Criterios de aceptación

_Cada criterio se comprueba con sí/no y tiene su número propio `008-xx`. Si verifica una regla o un criterio de un documento funcional, ese código va delante (`CJxx`, `CA‑x.xx`, `V‑xx`). Los estados se escriben con su etiqueta en la interfaz; sus códigos son los seis del Doc. 03 §5.3 más *Rechazada* y *Anulada*, de la decisión 7; *Cargada* es solo de paso (008-05) (*Cargada* = `CARGADA`, *Con errores* = `CON_ERRORES`, *Validada* = `VALIDADA`, *Aprobada* = `APROBADA`, *Publicada* = `PUBLICADA`, *Reemplazada* = `REEMPLAZADA`, *Rechazada* = `RECHAZADA`, *Anulada* = `ANULADA`). Una versión **en curso** es una *Validada* o *Aprobada*. Los roles de cada acción son los de la decisión 6. Las «decisiones» que se citan son las de la H1 (véase «Decisiones de la H1»)._

**A. Consulta**

- [ ] **008-01** — Dado un usuario con permiso de consulta (`jurisdiction.config.read`: `ADMIN_SISTEMA`, `CARGADOR_TABLAS`, `APROBADOR_TABLAS`, `JURIDICO` o `AUDITOR`, Doc. 01 §4.1), cuando abre la opción 1.5.9, entonces ve las vigencias de su administración, de la más reciente a la más antigua, cada una con su versión publicada (si la hay) y su versión en curso (si la hay); la opción deja de mostrarse como «Próximamente». _Prueba:_ pendiente
- [ ] **008-02** — Dada una vigencia, cuando ese usuario abre su historial, entonces ve todas sus cargas con el número de versión (008-26), el estado, el SHA‑256, quién cargó y cuándo, quién aprobó o rechazó y cuándo, el motivo del rechazo o de la anulación, y cuándo se publicó o se reemplazó. Al abrir una carga ve su resultado de validación completo (008-29) y su comparación con la versión publicada (CJ11, 008-21). _Prueba:_ pendiente
- [ ] **008-03** — Dado un usuario sin ese permiso (por ejemplo, `CONSULTA` o `LIQUIDADOR`), cuando abre la opción 1.5.9 por su URL o llama a su API, entonces recibe «Sin permiso» (403) (Doc. 01 §4.1). Excepción: una petición de más del tope duro recibe el 413 del BFF, que la corta por su tamaño sin conocer los permisos (008-07; enmienda 2). _Prueba:_ pendiente
- [ ] **008-04** — Dado un usuario con permiso de descarga (decisión 6), cuando descarga el archivo original de una carga, entonces recibe exactamente los bytes cargados, con el mismo SHA‑256, siempre como adjunto (`Content-Disposition: attachment`), con un tipo de contenido fijo, `X-Content-Type-Options: nosniff` y un nombre de archivo que genera el servidor; nunca se muestra en línea. La descarga queda en la auditoría (Doc. 01 §8, «Descargar original»; `docs/arquitectura/02` §7). Sin ese permiso, recibe 403. _Prueba:_ pendiente

**B. Carga**

- [ ] **008-05** — Dado un usuario con permiso de carga (decisión 6) y una vigencia de su administración *En preparación* (decisión 9), cuando carga un YAML, entonces, en una sola operación, se guarda el archivo original sin cambios, con su SHA‑256 calculado al recibirlo, el usuario y el instante, y se valida (008-29). Si la validación no termina (por ejemplo, por un fallo de la base), no queda nada guardado: una carga nunca se queda en *Cargada*. El SHA‑256 que calcula la API es el del archivo que envió el navegador, también pasando por el BFF. _Prueba:_ pendiente
- [ ] **V‑04 · 008-06** — Dada una vigencia que no existe en la administración, o que no está *En preparación* (por ejemplo, *Planeada*; o *Cerrada*, por V‑04), cuando se intenta cargar una configuración para ella, entonces se rechaza con el motivo y no se crea nada (decisión 9). _Prueba:_ pendiente
- [ ] **008-07** — Dado un archivo que el cargador seguro rechaza, cuando se carga, entonces se rechaza antes de interpretarlo, con el código del motivo de los casos comunes (`TAMANO` si supera 1 MiB, `CODIFICACION` si no es UTF‑8, `CLAVE_REPETIDA`, `ALIAS`, `ETIQUETA`, `ESCALAR_AMBIGUO`…; criterio 004‑10), no se crea ninguna carga y el intento queda en la auditoría con el SHA‑256 y el motivo, salvo por encima del tope duro (véase abajo). Un archivo de más de 1 MiB recibe el motivo `TAMANO` y no un error genérico. La API y el BFF tienen el mismo tope duro del cuerpo, algo mayor que 1 MiB, que fija el plan (decisión 10; enmienda 2):
  - **la API** cuenta los bytes al leer, sin depender de la cabecera `Content-Length`. Hasta el tope, da `TAMANO` y audita el intento con su SHA‑256. Por encima, deja de leer, responde 413 con el código `TAMANO` y lo deja en su registro técnico, sin auditoría;
  - **el BFF** mira el `Content-Length` que envía el navegador antes de reenviar y, si no viene, cuenta los bytes mientras reenvía. Por encima del tope, responde 413 con el código `TAMANO` sin leer el resto del cuerpo y lo deja en su registro técnico, sin auditoría.

  _Prueba:_ pendiente
- [ ] **008-08** — Dado el cargador de producción, entonces supera los casos de carga de todos los archivos `*.casos.json` (ADR 0034), y ningún punto de la API acepta `application/yaml` ni interpreta YAML fuera de ese cargador (decisión 3). El cargador de producción reemplaza al de las pruebas (`SafeYamlLoader`): el backend tiene un solo cargador, que usan también las pruebas del esquema y de los casos comunes (ADR 0034, «Casos de carga»). _Prueba:_ pendiente
- [ ] **008-09** — Dado un archivo con el mismo SHA‑256 que la versión publicada o que la versión en curso de la misma vigencia y administración, cuando se carga, entonces se rechaza y dice con qué versión coincide (Doc. 01 §2, principio 5, como `F003` para los catálogos). El mismo archivo en otra administración no choca. El SHA‑256 es el de los bytes cargados: el mismo contenido con otro fin de línea (CRLF en lugar de LF) es otro archivo. _Prueba:_ pendiente
- [ ] **008-10** — Dada una vigencia que ya tiene una versión en curso, cuando se carga otra, entonces se rechaza hasta que la versión en curso se publique, se rechace o se anule (decisión 8). Si dos personas cargan a la vez, solo una carga queda en curso. Una carga *Con errores* no bloquea. _Prueba:_ pendiente

**C. Validación**

Reglas del Doc. 03 §5.4:

- **Clases.** Cada hallazgo es un *error* (impide aprobar), una *advertencia* (el aprobador la acepta) o un *no evaluable* (informa, no se acepta ni bloquea).
- **Advertencias.** Una advertencia se identifica por la ruta que señala: un valor `PENDIENTE`, por su ruta; una regla, por la ruta del objeto que tiene su `estado` (también cuando el `PENDIENTE` es su `estado`). Si varias reglas señalan la misma ruta, es una sola advertencia con todos sus códigos (decisión 13).
- **Datos fijos.** El validador no contiene valores tributarios: compara contra lo que dice el propio archivo (`AGENTS.md` §4.5); los únicos datos fijos son constantes que no son tributarias y que están en el texto de las reglas, como el DANE 88 de CJ08, los valores de las enumeraciones o un booleano exigido; nunca tarifas, porcentajes, fechas ni montos, como el 1 % de CJ05 (decisión 14).

- [ ] **CJ01 · 008-11** — Dado un YAML, cuando se valida, entonces se valida contra el esquema de la versión que declara en `esquema_version` (hoy 1.0 o 1.1), nunca contra otra. Una versión que no existe es un error de CJ01. Si CJ01 da errores, las reglas CJ02 en adelante no se evalúan y el resultado lo dice. El validador supera los casos de validación de cada archivo `*.casos.json` con el registro de versiones que fija el ADR 0034, y el enrutado por versión se prueba aparte con el registro completo. _Prueba:_ pendiente
- [ ] **CJ02 · 008-12** — Dada una regla obligatoria (decisión 11) con `estado: PENDIENTE`, cuando se valida, entonces es un error de CJ02. `cartera.intereses_mora` y `cartera.prescripcion` son obligatorias solo si alguna modalidad activa liquida. `cartera.prescripcion.competente` no cuenta para CJ02. Un campo numérico de `cartera` (fracción o año) en `PENDIENTE` cuya regla más cercana con `estado` no está en `PENDIENTE` es un error. CJ02 se evalúa sobre el `estado` de la regla, no sobre cada valor que contiene (interpretación confirmada el 2026-11-10, `AGENTS.md` §5.2). _Prueba:_ pendiente
- [ ] **CJ02 · 008-13** — Dado un archivo, cuando se valida, entonces cada valor `PENDIENTE` que no dio un error es una advertencia, y cada regla `POR_CONFIRMAR` queda en la lista de reglas por revisar del aprobador, con su ruta y su norma (Doc. 03 §9.2). Las advertencias y la lista se informan también cuando hay errores, salvo cuando CJ01 da errores (008-11). _Prueba:_ pendiente
- [ ] **CJ03 · 008-14** — Dada una `norma` citada en cualquier parte del archivo que no existe en la sección `normas`, cuando se valida, entonces es un error con la ruta de la cita. _Prueba:_ pendiente
- [ ] **CJ04 · 008-15** — Dados los rangos de tarifa de una categoría que se usa (decisión 12), cuando tienen un hueco, un solapamiento o un último rango que no es abierto (`hasta_inclusivo: null`), o cuando el primero no empieza en 0 (decisión 12), entonces es un error; el inferior es exclusivo y el superior inclusivo. Una categoría que no se usa y no tiene rangos (`PUBLICO` en Ipiales) es una advertencia de su regla (interpretación confirmada, decisión 12). _Prueba:_ pendiente
- [ ] **CJ05 · 008-16** — Dada la categoría de eléctricos, cuando una de sus tarifas supera el límite legal, entonces es un error (Ley 1964/2019 art. 3). Con la decisión 14, el límite es la `tarifa_maxima` de la categoría, que es obligatoria (si falta, es un error), y la aprobación exige marcarla como revisada (008-34). _Prueba:_ pendiente
- [ ] **CJ06 · 008-17** — Dada la distribución de cada modalidad que liquida, activa o no, cuando sus porcentajes no suman exactamente 1 (100 %), entonces es un error. La modalidad `PARTICIPACION_20`, que no liquida, no se suma (interpretación confirmada, decisión 12). _Prueba:_ pendiente
- [ ] **CJ08 · 008-18** — Dado un ajuste `SAN_ANDRES` en `base_gravable.ajustes`, cuando el código DANE de la jurisdicción no es 88, entonces es un error. Si el código DANE está en `PENDIENTE`, CJ08 es *no evaluable*: no se puede comparar, y CJ17 ya da el error de ese DANE (enmienda 1). _Prueba:_ pendiente
- [ ] **CJ09 · CJ10 · 008-19** — Dada una vigencia sin catálogo de avalúos publicado (la opción 1.5.4 aún no existe), cuando se valida, entonces CJ09 y CJ10 son hallazgos *no evaluables* («no hay catálogo publicado»), que no bloquean la publicación, y la comprobación queda para la feature del catálogo, que la hace contra la configuración publicada (F009 y F010; decisión 5). _Prueba:_ pendiente
- [ ] **CJ12 · 008-20** — Dadas las modalidades de `competencia`, cuando no hay ninguna activa, cuando están activas a la vez `CONVENIO_DEPTO` y `PARTICIPACION_20`, cuando `UEDF_INTERNACION` está activa sin `jurisdiccion.zona_frontera: true`, cuando `CONVENIO_DEPTO` está activa sin número, fecha de inicio o fecha de fin del convenio, o cuando `ADMINISTRACION_DIRECTA` está activa en una jurisdicción que no es departamento ni distrito capital (decisión 15) o junto con `CONVENIO_DEPTO` o `PARTICIPACION_20`, entonces es un error. Cada combinación de la tabla del Doc. 03 §9.5 («Control de exclusión») y cada uno de sus «otros controles» da el resultado que dice la tabla; el plan enumera los casos. _Prueba:_ pendiente
- [ ] **CJ11 · 008-21** — Dada una vigencia con una versión publicada, cuando se valida una versión nueva, entonces el resultado muestra cada valor que cambió, se agregó o se quitó, con su ruta, el valor anterior y el nuevo, agrupado por sección. Sin versión publicada, dice «Primera versión: no hay nada que comparar». CJ11 es *no evaluable* o informativo: nunca da errores. _Prueba:_ pendiente
- [ ] **CJ13 · 008-22** — Dado un grupo del calendario, cuando no cumple `fecha_inicio_pago ≤ fecha_limite_descuento ≤ fecha_limite_pago_sin_intereses`, entonces es un error; cuando el límite sin intereses es posterior a `vigencia.fin`, es una advertencia. Las fechas son obligatorias solo si alguna modalidad activa liquida. _Prueba:_ pendiente
- [ ] **CJ14 · 008-23** — Dados los plazos de los vehículos nuevos, cuando un plazo por días no trae los días, una fecha fija no trae la fecha, o los días del descuento superan los del plazo sin intereses, entonces es un error. _Prueba:_ pendiente
- [ ] **CJ15 · 008-24** — Dada cualquier publicación nueva, **declare el `esquema_version` que declare** (también `"1.0"`), cuando se valida, entonces se aplican todas las condiciones de CJ15 del Doc. 03 §5.4: si alguna modalidad activa liquida y falta `cartera.intereses_mora`, es un error; `base` incluye `TAX` y no `INTEREST`; `sobre_sanciones` es coherente con `base`; `bloquear_si_falta_tasa` es `true`; con un método de `redondeo_causacion` distinto de `SIN_REDONDEO`, el `multiplo` es mayor que 0; e `inicio` coincide con `calendario.inicio_mora`. _Prueba:_ pendiente
- [ ] **CJ16 · 008-25** — Dada cualquier publicación nueva, con la misma regla de versiones que CJ15, cuando se valida, entonces se aplican todas las condiciones de CJ16 del Doc. 03 §5.4 (sanciones, prescripción, antigüedad y formato bancario), con `sistema_determinacion` en `PENDIENTE` como **error**. CJ16 da solo dos advertencias:
  - `prescripcion.competente` en `PENDIENTE`, que es la misma advertencia de ese valor `PENDIENTE` (008-13) y lleva los dos códigos, CJ02 y CJ16;
  - una configuración que trae a la vez `recaudo.archivo_banco.formato` y `formato_preferido`.

  _Prueba:_ pendiente
- [ ] **CJ17 (nueva) · 008-26** — Dado un archivo, cuando su `jurisdiccion.codigo_dane` o su `jurisdiccion.tipo` no coinciden con la entidad territorial de la administración del usuario, cuando su `vigencia.anio` no es el año de la vigencia elegida, cuando `vigencia.inicio` y `vigencia.fin` no son las fechas de esa vigencia, o cuando `vigencia.version_config` no es el número de la versión que le toca, entonces es un error (decisión 6 de la H1 de la feature 007; decisión 4). El número que le toca es el de la última versión publicada de la vigencia más uno, o 1 si no hay ninguna. Varias cargas pueden tener el mismo número (por ejemplo, una rechazada y la que la corrige), pero solo una versión publicada o reemplazada lo tiene por administración y vigencia. _Prueba:_ pendiente
- [ ] **CJ18 (nueva) · 008-27** — Dada una fecha del archivo con la forma correcta pero que no existe en el calendario (por ejemplo, `2026-02-30`), cuando se valida, entonces es un error (decisión 2 de la H2 de la feature 004; decisión 4). _Prueba:_ pendiente
- [ ] **008-28** — Dado un municipio que solo recibe la participación del 20 % (solo `PARTICIPACION_20` activa) con las seis secciones mínimas del esquema, cuando se valida, entonces no le exige las secciones de liquidación y puede quedar *Validada* (Doc. 03 §5.5; decisión 2 de la H1 de la feature 004). _Prueba:_ pendiente
- [ ] **008-29** — Dada una validación, entonces evalúa todas las reglas y da todos sus hallazgos, no solo el primero (salvo lo que dice 008-11 de CJ01). Con algún error, la carga pasa a *Con errores*; sin errores, a *Validada*. El resultado queda guardado con la versión del esquema y la del validador con que se obtuvo (decisión 17) y no cambia después. _Prueba:_ pendiente
- [ ] **008-30** — Dados los decimales del archivo (tarifas, porcentajes, montos), entonces el cargador, el validador y la versión guardada los conservan exactos, sin pasar por `float` ni `double`: los porcentajes `0.7`, `0.2` y `0.1` suman exactamente 1 en CJ06, y una tarifa `0.015` se lee de vuelta de la versión publicada como el decimal exacto `0.015`, con su escala (`AGENTS.md` §5.1, aritmética exacta). _Prueba:_ pendiente
- [ ] **CA‑5.13 · 008-31** — Dadas las copias de los dos anexos en el backend, versión 1.1, cuyo SHA‑256 con fin de línea LF es el del Doc. 03 §9.2 (008-32), validadas para la vigencia 2026 de una administración de prueba con DANE 52356, tipo `MUNICIPIO` y sin versión publicada, entonces:
  - el de Ipiales da 0 errores, las 17 advertencias y las 19 reglas `POR_CONFIRMAR` que lista el §9.2, CJ09 y CJ10 *no evaluables* y CJ11 como primera versión; CJ17 y CJ18 se cumplen (amplían el §9.2, que no las evaluó);
  - la plantilla da errores de CJ02, CJ12, CJ16 y CJ17 (su DANE es `PENDIENTE`), como dice el §9.2 más la regla nueva.

  El conjunto exacto de hallazgos de cada uno (clase, código y ruta) lo enumera el plan a partir del §9.2 y se aprueba en la H2; la prueba compara el conjunto completo, no solo los conteos. Son las pruebas *golden* del validador. _Prueba:_ pendiente
- [ ] **008-32** — Dadas las copias de los anexos en el backend (las de `1.0/` y las de `1.1/`), entonces se guardan en Git con fin de línea LF en cualquier sistema operativo (`.gitattributes` del backend), y una prueba comprueba que el SHA‑256 de las copias de `1.1/`, las que usan las pruebas *golden* de 008-31, es el del Doc. 03 §9.2. Las de `1.0/` son una instantánea anterior y tienen otro SHA‑256. Los anexos de `docs/funcional/anexos/` en LF van con la feature aparte (decisión 19). Mientras esa feature no exista, nada compara los anexos con sus copias: un cambio de los anexos espera a esa feature (véase «Documentos que cambian», fila «Anexos YAML»). _Prueba:_ pendiente

**D. Aprobación, rechazo y anulación**

- [ ] **Doc. 03 §5.3 · CA‑05 · 008-33** — Dada una versión en curso, cuando la intenta aprobar, rechazar o publicar la persona que la cargó, entonces se rechaza, no cambia nada y el intento queda en la auditoría, también si esa persona tiene a la vez el rol que carga y el que aprueba. La regla la aplica el dominio, no solo la interfaz (Doc. 01 §2, principio 3; `docs/arquitectura/02` §4.3; decisión 6). _Prueba:_ pendiente
- [ ] **CJ02 · 008-34** — Dada una versión *Validada*, cuando un usuario con permiso de aprobación, distinto del cargador, la aprueba, entonces debe marcar como revisada cada regla `POR_CONFIRMAR` de la lista (y la `tarifa_maxima` de eléctricos, decisión 14) y aceptar las advertencias; si falta alguna marca, la aprobación se rechaza y dice cuáles faltan. También se rechaza, con su motivo, si el resultado de validación es de una versión del validador distinta de la actual (por ejemplo, después de un despliegue): la versión se rechaza y se carga de nuevo. Al aprobar, la versión pasa a *Aprobada* con el aprobador, el instante, las marcas, el SHA‑256 del archivo y el identificador del resultado de validación que revisó. _Prueba:_ pendiente
- [ ] **008-35** — Dada una versión *Validada* o *Aprobada*, cuando un aprobador distinto del cargador la rechaza con un motivo, entonces pasa a *Rechazada* con el motivo; sin motivo, se rechaza la acción (decisión 7). Así, una versión aprobada que no se puede publicar (008-39) tiene salida. _Prueba:_ pendiente
- [ ] **008-36** — Dada una versión *Validada*, cuando la persona que la cargó la anula con un motivo, entonces pasa a *Anulada*. Nadie más la anula (el aprobador la rechaza, 008-35), y una versión *Aprobada*, *Publicada* o *Reemplazada* no se anula (decisión 7; Doc. 01 §4, «anular lote propio no aprobado»). _Prueba:_ pendiente
- [ ] **008-37** — Dada una acción que el ciclo de vida no permite desde el estado actual (por ejemplo, aprobar una versión *Con errores* o publicar una *Validada*), cuando se pide, entonces se rechaza con el estado actual y no cambia nada, también cuando otra persona cambió el estado un instante antes. _Prueba:_ pendiente

**E. Publicación**

- [ ] **008-38** — Dada una versión *Aprobada*, cuando un usuario con permiso de publicación, distinto del cargador, la publica, entonces, en una sola transacción: la versión pasa a *Publicada* con el instante; la versión publicada anterior de esa vigencia, si la hay, pasa a *Reemplazada* y apunta a la nueva; y queda a lo sumo una versión *Publicada* por administración y vigencia, también con dos publicaciones a la vez (Doc. 03 §5.6, índice único parcial). En la misma transacción, la publicación emite un evento en el paquete raíz de `jurisdiction` (administración, vigencia, identificador de la versión y versión reemplazada), por el registro persistente de eventos, que escuchan la auditoría y, después, las features que llenen sus tablas (decisión 1). Si algo falla, no cambia nada, no sale el evento y la versión sigue *Aprobada*. _Prueba:_ pendiente
- [ ] **008-39** — Dada una publicación, cuando se ejecuta, entonces comprueba, dentro de su transacción:
  - que el SHA‑256 y el resultado de validación son los que se aprobaron;
  - que la versión del validador es la misma;
  - que la versión publicada contra la que se comparó (CJ11) sigue siendo la publicada;
  - que la vigencia sigue *En preparación*;
  - y que, al volver a validar el archivo, el resultado tiene exactamente los mismos hallazgos que el aprobado.

  Si algo de esto no se cumple, la publicación se rechaza con el motivo, la versión sigue *Aprobada* y se puede rechazar (008-35). La fila de la vigencia no se bloquea: basta con comprobar su estado dentro de la transacción, porque hoy ninguna transición sale de *En preparación*. Bloquearla con `FOR SHARE` chocaría con la política RLS de `tax.administration_fiscal_year`, que en ese modo solo deja ver las vigencias *Planeadas*. La coordinación con la vuelta a *En preparación* y la habilitación la agrega la feature 1.5.1. _Prueba:_ pendiente
- [ ] **008-40** — Dada una versión publicada, entonces guarda la versión del esquema (`schema_version`) y la versión del validador con que se validó y aprobó (Doc. 03 §8, pendiente 9; decisión 6 de la H3 de R3a de la feature 005; decisión 17). _Prueba:_ pendiente
- [ ] **008-41** — Dada una carga, desde que se guarda, entonces ni la API ni el rol de la aplicación en la base de datos pueden cambiar su archivo, su SHA‑256, su contenido, su resultado de validación, su número de versión ni sus datos de carga; tampoco los de aprobación una vez aprobada. Solo cambian su estado, su reemplazo y los datos de la transición, por las transiciones válidas. Una corrección es una carga nueva (Doc. 01 §2, principios 1 y 4; `AGENTS.md` §5.1). _Prueba:_ pendiente
- [ ] **008-42** — Dada una administración y una vigencia con versión publicada, entonces existe una consulta de la versión publicada, por administración y vigencia, que devuelve su identificador (el `jurisdiction_config_id` que guardarán la liquidación y la obligación; Doc. 03 §5.6) y que usa el punto 9 (008-43). La publicación no llena otras tablas (decisión 1). _Prueba:_ pendiente

**F. Lista de preparación de la vigencia (punto 9)**

- [ ] **Doc. 01 §6.1 · 008-43** — Dada una vigencia, cuando un usuario abre su preparación (opción 1.4), entonces el punto 9, «Configuración de jurisdicción publicada», está *cumplido* si la vigencia tiene una versión *Publicada* y *pendiente* si no, con el motivo `JURISDICTION_CONFIG_NOT_PUBLISHED`, que el contrato `tax.yaml` documenta y la pantalla muestra con su texto; ya no muestra «Opción aún no disponible». Se lee bajo el RLS de la administración, y un fallo de la lectura falla la lista entera, como pide el contrato de `PreparationItemCheck`. Los demás puntos no cambian (007-11), y «Habilitar liquidación» sigue inhabilitado mientras falten otros (V‑03, CA‑14). _Prueba:_ pendiente

**G. Aislamiento entre administraciones**

- [ ] **CA‑12 · 008-44** — Dadas las administraciones A y B, cuando un usuario de A consulta, carga, aprueba, publica o descarga configuraciones, entonces solo ve y maneja las de A: las de B no aparecen, no se pueden abrir por su identificador ni se pueden inferir por un conteo o por el mensaje de un rechazo. La administración se toma de la sesión (`docs/arquitectura/02` §5.1 y §5.3). _Prueba:_ pendiente
- [ ] **008-45** — Dada la configuración 2026 publicada en A, cuando B publica la suya de 2026, entonces las dos conviven sin conflicto, y una configuración con el DANE de A no se puede cargar en B (CJ17). _Prueba:_ pendiente

**H. Auditoría**

- [ ] **008-46** — Dada cualquier carga, validación, aprobación, rechazo, anulación, publicación, reemplazo o descarga del original, entonces queda un evento en `audit.audit_event` con la entidad de la configuración y su identificador, la vigencia, la versión, el usuario, la administración, el estado anterior y el nuevo, el instante y el `correlation_id`. La validación registra los totales de hallazgos por clase y por código; la aprobación, el número de marcas y la referencia al resultado aprobado; el rechazo y la anulación, su motivo; la publicación, la versión reemplazada. Los datos van con un tamaño acotado (totales y referencias, no listas completas), dentro del límite de `audit_event` (Doc. 01 §2, principio 9, y §8; `docs/arquitectura/02` §9). _Prueba:_ pendiente
- [ ] **008-47** — Dado un intento rechazado por segregación de funciones (008-33) o por el cargador seguro (008-07), entonces queda en la auditoría aunque la operación no cambie nada. Un cuerpo por encima del tope duro no es un intento auditado: queda solo en el registro técnico de la API o del BFF, o ni siquiera se envía, porque la pantalla lo rechaza antes (008-07; enmienda 2). Cómo se registra un rechazo, si la transacción de la operación se deshace, lo decide el plan (decisión 18). _Prueba:_ pendiente

**I. Validador de los anexos en la raíz y su CI: trasladado a una feature aparte**

_Por la decisión 19 de la H1, estos criterios salen de esta feature y pasan a una feature aparte, pequeña («validador de anexos y CI»), que se hace después o en paralelo. Conservan su número para que se puedan rastrear; en esta feature no se implementan ni se marcan. Su diseño de partida son los pasos 4 y 5 del plan de la feature 004._

- **004‑13 · 008-48** — ~~Dado un PR que cambia uno de los YAML de `docs/funcional/anexos/`, el CI valida cada anexo contra el esquema publicado por el backend (IN‑11).~~ Feature aparte.
- **008-49** — ~~El validador de la raíz falla sin anexos, con un nombre fuera de la convención, con una versión no publicada o con un SHA‑256 del esquema distinto del fijado.~~ Feature aparte.
- **008-50** — ~~El juez es el validador de la rama base, con un segundo *check* del validador del PR y la guarda del *workflow* (ADR 0027).~~ Feature aparte.
- **008-51** — ~~El validador de la raíz supera los casos comunes con el registro del ADR 0034.~~ Feature aparte.
- **008-52** — ~~Los dos *checks* son obligatorios en el *ruleset* de `main`.~~ Feature aparte.

**J. Calidad**

- [ ] **008-53** — Dadas las pantallas de la opción 1.5.9, entonces están construidas solo con componentes de `liv-components`, coinciden con su diseño aprobado en Figma, pasan axe sin violaciones de WCAG 2.1 AA y tienen sus pruebas de navegador en `e2e/` en verde contra el entorno local (ADR 0030). Las pruebas de navegador cargan su propia copia de los YAML, guardada en `e2e/` con fin de línea LF, y no dependen de un SHA‑256 escrito a mano que cambie con el sistema operativo. Los componentes nuevos se diseñan e implementan en `liv-components` en su propio cambio (`AGENTS.md` §6). _Prueba:_ pendiente

## Rebanadas

_Agrupación aprobada por la persona el 2026-11-27, al pasar la feature al método de rebanadas verticales (ADR 0040). Reagrupa las tareas T1 a T78 de `tasks.md` (plan por oleadas, ADR 0033), que se conserva como referencia del detalle: archivos, pruebas y orden. Las decisiones H2‑1 a H2‑24 de `plan.md` siguen vigentes. Todas tocan una zona roja._

| # | Rebanada | Proyectos | Criterios | *Issue* |
|---|---|---|---|---|
| R0 | Reglas y decisiones: documentos funcionales y ADR 0036 a 0039, sin pantalla (T1 a T10) | raíz | — (fija las reglas) | #251 |
| R1 | Esqueleto: ver las configuraciones de cada vigencia, con la tabla, su RLS y sus permisos, el contrato de consulta, la API y la lista | `backend/`, `frontend/` | 008-01, 008-03, 008-44 y 008-45 (lectura) | #252 |
| R2a | Validador: cargador seguro y CJ01 a CJ03, sin pantalla | `backend/` | 008-08, 008-11 a 008-14 | #253 |
| R2b | Validador: CJ04 a CJ06, CJ08 y CJ12 a CJ16, sin pantalla | `backend/` | 008-15 a 008-18, 008-20, 008-22 a 008-25 y 008-28 | #254 |
| R2c | Validador: CJ09 a CJ11, CJ17, CJ18 y pruebas *golden*, sin pantalla | `backend/` | 008-19, 008-21, 008-26, 008-27 y 008-29 a 008-32 | #255 |
| R3 | Cargar una configuración: motor de ingesta, tope en el BFF, ciclo de vida, carga con su auditoría, iconos y `FileField`, y el diálogo de carga | `backend/`, `backend/bff/`, `ui/`, `frontend/` | 008-05 a 008-07, 008-09, 008-10, 008-41, 008-46 y 008-47 (carga) | #256 |
| R4 | Ver una versión: historial, detalle con pestañas y descarga, con `Tab` | `backend/`, `ui/`, `frontend/` | 008-02 y 008-04 | #257 |
| R5 | Aprobar, rechazar, anular y publicar, con segregación de funciones y auditoría, `Checkbox` y `TextArea`, y los diálogos | `backend/`, `ui/`, `frontend/` | 008-33 a 008-40, 008-42, 008-46 y 008-47 (acciones) | #258 |
| R6 | Punto 9 de la lista de preparación de la vigencia (1.4) y `tax.yaml` 1.2.0 | `backend/`, `frontend/` | 008-43 | #259 |
| Cierre | Validación en local, pruebas de navegador y la opción 1.5.9 abierta en el menú | `backend/`, `e2e/` | 008-53 y todos marcados | #260 |

**Por qué este orden:**
- **R2a, R2b y R2c no tienen pantalla.** Es la única excepción a «vertical», y es a propósito: el validador completo va antes de exponer la carga (`AGENTS.md` §4.1, principio 3) y es lo de más riesgo.
- **El contrato y la auditoría se reparten por rebanada:** cada una agrega su parte del contrato y audita su propio caso de uso.
- **Cada componente nuevo de `liv-components` va primero en la rebanada que lo usa:** 0.6.0 en R3, y las versiones siguientes en R4 y R5. Las publica el *workflow* con la aprobación de la persona.

**Orden:** R0 → R1 → R2a → R2b → R2c (en serie en `backend/`; los componentes de `ui/` pueden adelantarse) → R3 → R4 → R5 → R6 → Cierre. Como máximo tres rebanadas en curso y una por proyecto.

## Fuera de alcance

- **Editar la configuración en la aplicación:** se carga un archivo; no hay editor ni formulario.
- **La materialización de la configuración en las tablas de `tax`, `ledger` y `documents`** y el cambio de las opciones 1.5.5 a 1.5.8 (decisión 1): las agrega la feature que crea cada tabla.
- **CJ09 y CJ10 contra el catálogo de avalúos:** los evalúa la feature del catálogo (1.5.2 a 1.5.4; decisión 5).
- **Volver a validar una versión publicada con un validador anterior** (CJ15, excepción de las configuraciones 1.0): hoy hay una sola versión del validador; la acción y la conservación de versiones anteriores las trae la feature que publique la segunda versión del validador (decisión 17).
- **Cargar y publicar con la vigencia *Lista* o *Habilitada*, la vuelta a *En preparación* y la habilitación** (007-13 a 007-17): son de la feature 1.5.1, que amplía la regla de 008-05 junto con su transición (decisión 9). Esta feature no cambia el estado de la vigencia.
- **Registrar las normas de la configuración en la opción 1.3** con su PDF (Doc. 01 §2, principio 8): CJ03 comprueba solo que cada norma citada existe en la sección `normas` del archivo (decisión 22).
- **La precedencia jurisdicción → nacional** del Doc. 03 §5.5 (decisión 21).
- **Exportar a Excel** las versiones o el resultado de la validación: llega con la primera feature de consultas 1.6 (pendiente 6 del Doc. 01 §11).
- **El antivirus, el almacenamiento de objetos y la descarga por URL firmada** del `docs/arquitectura/02` §7 (decisión 10): llegan con la feature de la opción 1.3, o antes de producción si esa feature llega después, y entonces se escanean y se migran los originales.
- **Cambiar los anexos YAML o el esquema** (versión 1.2): si hace falta, va en su propio proceso (Doc. 03 y feature del esquema). Esta feature valida los anexos tal como están.
- **El validador de los anexos en la raíz, su CI, su *ruleset* y los anexos en LF** (criterios 004‑13 y 008-48 a 008-52): feature aparte (validador de anexos y CI), por la decisión 19.
- **Lo que hacen los Módulos 4 y 5 con las secciones `recaudo` y `cartera`:** aquí solo se validan.
- **Liquidar con la configuración publicada:** es la Fase 2.

## Decisiones de la H1

_La persona que dirige el trabajo aprobó la H1 el 2026-11-16, como responsable funcional (`AGENTS.md` §4.3, excepción del equipo de una persona), sobre el commit cae6aed del PR #217. Aceptó las recomendaciones de las 24 preguntas de la spec, salvo la 19, en la que sacó de la feature el validador de los anexos en la raíz y su CI. Precisó además las decisiones 1, 2 y 10. Cada decisión conserva su número de pregunta, que es el que citan los criterios. Son propuestas de diseño pendientes de revisión jurídica (`AGENTS.md` §8)._

| # | Tema | Decisión | Alternativa descartada |
|---|---|---|---|
| 1 | Qué hace la publicación | Guarda solo la **copia inmutable** de la configuración completa: el archivo original y su contenido. Cada feature que cree una tabla (1.3, 1.5.5 a 1.5.8, Módulo 4) agrega el paso que la llena desde lo publicado, también desde las versiones que ya estén publicadas, una vez, de forma idempotente, sin tocar la copia y con auditoría. Las opciones 1.5.5 a 1.5.8 solo muestran esos datos; no registran valores propios. Los puntos 4 a 7 de la lista de preparación verifican lo que se llenó. Se mantiene `docs/arquitectura/01` §5.3 (materializar **y** guardar el JSONB); solo cambia cuándo se construye cada tabla | Crear y llenar ya todas las tablas (casi duplicaba la feature y adelantaba decisiones de la 1.3, de la 1.5.5 a 1.5.8 y del Módulo 4); que la 1.5.5 a 1.5.8 conservaran su registro propio (dos fuentes de la misma regla) |
| 2 | Roles y motor común | **Roles:** carga `CARGADOR_TABLAS`; aprueban y publican `JURIDICO` o `APROBADOR_TABLAS`, siempre distintos del cargador (tabla de abajo). El Doc. 03 §9.5 se ajusta para que el administrador del sistema no active las modalidades por fuera de este flujo: las modalidades las declara el archivo que carga `CARGADOR_TABLAS` y las revisa quien aprueba. Se acepta el riesgo de un administrador con dos cuentas. El control que lo compensa (auditar y alertar las asignaciones de rol que crucen cargar y aprobar) queda para la feature de la opción 1.2, que dirá de qué fuente sale la alerta, porque hoy los roles se asignan en Keycloak (véase «Documentos que cambian»). **Motor de ingesta:** se construyen en `platform` solo las piezas comunes que la 1.5.9 necesita (recepción con SHA‑256, guarda del original, máquina de estados con segregación, reporte de hallazgos y auditoría de transiciones), sin el *staging* por filas. Entran por interfaces que define `platform` y que implementa `jurisdiction`. Los estados son los del Doc. 03 con la decisión 7, y el diagrama de `docs/arquitectura/01` §6 se alinea | Que cargue `ADMIN_SISTEMA`; un motor propio en `jurisdiction`, que se extrae después (contradice `docs/arquitectura/01` §6) |
| 3 | Cargador de YAML de producción | El validador de esquemas pasa a producción (ADR 0032). La biblioteca de lectura de YAML del cargador seguro se declara de forma explícita, sin Jackson YAML, con un ADR si no la cubre el 0032. Ningún punto de la API acepta `application/yaml` (008-08). El detalle va en la H2 | Jackson YAML (haría que Spring aceptara YAML sin las reglas de carga segura) |
| 4 | Reglas nuevas | CJ17 (identidad con la administración y la vigencia, y `version_config`) y CJ18 (fechas reales) se agregan al Doc. 03 §5.4 | Dejar esas comprobaciones sin código de regla |
| 5 | CJ09 y CJ10 | Son *no evaluables* mientras no haya catálogo publicado y no bloquean; las comprueba la feature del catálogo contra la configuración publicada | Bloquear la publicación hasta que haya catálogo (el punto 9 no se cumpliría hasta la 1.5.4) |
| 6 | Permisos de acción | Los de la tabla de abajo, con su prueba de matriz en la migración | — |
| 7 | Estados | Nombres del Doc. 03. Se agregan *Rechazada* (el aprobador, con motivo, desde *Validada* o *Aprobada*) y *Anulada* (el cargador, con motivo, sobre la suya *Validada*). *Cargada* es solo de paso. *Con errores*, *Rechazada*, *Anulada* y *Reemplazada* son finales | Los nombres en masculino de los anexos |
| 8 | Versiones en curso | Una sola por vigencia | Varias en curso (la comparación CJ11 de la segunda quedaría desactualizada) |
| 9 | Estados de la vigencia | Solo se carga y se publica con la vigencia *En preparación*. La feature 1.5.1 amplía la regla junto con la vuelta a *En preparación* | Admitir también *Lista* y *Habilitada* ya |
| 10 | Archivo original | Excepción temporal a `docs/arquitectura/02` §7, registrada en un **ADR**: el original va en la base de datos, inmutable, con un máximo de 1 MiB y solo texto UTF‑8 que el cargador seguro acepta; la descarga la sirve la API como adjunto. La excepción termina con la feature de la opción 1.3 o antes de producción, lo que llegue primero (así lo traía la recomendación aceptada). Esa feature trae ClamAV y el almacenamiento de objetos, escanea los originales ya guardados y los migra con una migración que conserva su SHA‑256 | Construir ya el almacenamiento de objetos y ClamAV |
| 11 | Reglas obligatorias de CJ02 | Las de la lista del Doc. 03 §5.4 más las que el archivo marque `obligatoria: true`. `obligatoria: true` en `intereses_mora` o en `prescripcion` no las vuelve obligatorias si ninguna modalidad activa liquida | Solo la lista, o solo la marca |
| 12 | CJ04 y CJ06 | Se confirman las interpretaciones del Doc. 03 §9.2. Una categoría se usa si alguna regla de `categorias` la asigna y, para `PUBLICO`, solo si `sujecion.servicio_publico.gravado` es `true`. El primer rango empieza en 0 | — |
| 13 | Qué es una advertencia | Una por ruta, con todos los códigos que la señalan. Un `PENDIENTE` en el `estado` de una regla se informa en la ruta de la regla. *No evaluable* es una clase aparte | Contar una advertencia por cada regla que la señala (daría 19 en Ipiales) |
| 14 | CJ05 sin valores en el código | Se compara con la `tarifa_maxima` de `ELECTRICO`, que es obligatoria, y el aprobador la marca como revisada contra la norma | Un dato nacional de referencia (exigía decidir quién lo carga y una excepción a §4.5); el límite en el esquema (el esquema no fija valores tributarios, 004‑11) |
| 15 | `ADMINISTRACION_DIRECTA` | CJ12 tal como está: solo `DEPARTAMENTO` o `DISTRITO_CAPITAL`. Se corrige la redacción de `AGENTS.md` §5.2 y del Doc. 03 §9.5 | Admitirla en cualquier distrito |
| 16 | Dependencias entre módulos | Solo la dirección `tax → jurisdiction`: `jurisdiction` define un puerto para leer la vigencia y `tax` lo implementa, y el punto 9 lo implementa `tax` con la consulta de 008-42. Hay un ADR nuevo para las flechas `jurisdiction → platform`, `jurisdiction → shared` y `audit → jurisdiction`, y para `tax → jurisdiction` en `ModularityTest` | Llamadas directas en los dos sentidos (ciclo) |
| 17 | Versión del validador | `MAYOR.MENOR.PARCHE` del conjunto de reglas CJ, escrito en el backend. Se guarda en cada validación y en cada publicación, junto con `schema_version`. Sin acción de revalidar | — |
| 18 | Auditar un rechazo | El plan decide el mecanismo, con su ADR si cambia el patrón del ADR 0025. Los datos de cada evento son totales y referencias | — |
| 19 | Validador de los anexos en la raíz | **Sale de esta feature.** El validador de los anexos, su CI, el *ruleset* y los anexos en LF van en una feature aparte, pequeña, después o en paralelo. Salen los criterios 008-48 a 008-52 (bloque I) y la parte de los anexos de 008-32 | Dejarlo en esta feature como un bloque aparte (era la recomendación) |
| 20 | Pantallas y Figma | Se diseñan en la sección «1.5.9 · Configuración de jurisdicción» las cuatro pantallas y los componentes que falten. Se aprueban antes de la H2, y los componentes se implementan en su propio cambio de `liv-components` | — |
| 21 | Precedencia jurisdicción → nacional | Cada configuración es completa y no se combina con otra; la pregunta pasa al Doc. 03 §8 | — |
| 22 | Normas sin la 1.3 | No se exige que las normas estén registradas en la 1.3; basta CJ03 | Exigir la 1.3 antes de publicar |
| 23 | Modelo de datos | La feature crea el esquema `jurisdiction` y su tabla. El plan propone el modelo (ERD 2.5), y la H2 aprueba el modelo y la autorización de migrar con el checklist previo a Flyway abierto | — |
| 24 | Tamaño y partición | Una sola feature, con los cuatro bloques de abajo, sin el validador de la raíz (decisión 19) | Partirla más |

**Precisiones de la revisión posterior a la H1.** No cambian ninguna decisión; dicen cómo se cumplen dentro de las reglas del proyecto:
- **Decisión 1 y el grafo de módulos.** El evento de la publicación (008-38) es el gancho para llenar las tablas después. `tax` y `ledger` las llenan escuchándolo, de forma idempotente y eventual, después de la publicación, no en su misma transacción; por eso el Doc. 03 §5.3 deja de decir «transaccional» para ese paso. `documents` no puede leer `jurisdiction`, porque cerraría un ciclo: a `documents.legal_instrument` lo llena el publicador de `jurisdiction` por la fachada de `documents`. Cada feature lo confirma con su ADR.
- **Decisión 1 y las versiones ya publicadas.** Si las tablas se llenan por versión (con la clave `jurisdiction_config_id`, incluidas las *Reemplazadas* que alguna liquidación use) o solo con la *Publicada* de cada vigencia, lo decide la primera feature que cree una tabla. La recomendación es por versión, porque cada liquidación guarda su `jurisdiction_config_id`.

**Permisos de acción (decisiones 2 y 6)**

| Permiso | Roles | Acción |
|---|---|---|
| `jurisdiction.config.read` | `ADMIN_SISTEMA`, `CARGADOR_TABLAS`, `APROBADOR_TABLAS`, `JURIDICO`, `AUDITOR` (ya existe, Doc. 01 §4.1) | Consultar versiones y resultados |
| `jurisdiction.config.upload` | `CARGADOR_TABLAS` | Cargar y anular la versión propia |
| `jurisdiction.config.approve` | `JURIDICO`, `APROBADOR_TABLAS` | Aprobar y rechazar, siempre distinto del cargador (008-33) |
| `jurisdiction.config.publish` | `JURIDICO`, `APROBADOR_TABLAS` | Publicar una versión aprobada, siempre distinto del cargador (008-33); puede ser el mismo que aprobó |
| `jurisdiction.config.download` | `CARGADOR_TABLAS`, `APROBADOR_TABLAS`, `JURIDICO`, `AUDITOR` | Descargar el original |

**Tamaño estimado (decisión 24).** Sin contar *lockfiles* ni archivos generados: del orden de **7.300 a 10.300 líneas en unos 27 a 35 PR**.

| Bloque | Proyecto | Contenido | Tamaño aproximado |
|---|---|---|---|
| B | `backend/` | Cargador de producción y validador CJ02 a CJ18, de dominio puro, con sus pruebas, las *golden* de Ipiales y de la plantilla y el `.gitattributes` de las copias | 2.500 a 3.500 líneas, 8 a 10 PR |
| C | `backend/` | ADR, piezas comunes del motor de ingesta en `platform`, migración, ciclo de vida, permisos, auditoría, contrato OpenAPI nuevo y cambio de `tax.yaml`, punto 9 y BFF | 3.000 a 4.000 líneas, 10 a 13 PR |
| D | `ui/` | Componentes nuevos de `liv-components` | 600 a 1.000 líneas, 3 o 4 PR |
| E | `frontend/` y `e2e/` | Copia del contrato, pantallas y pruebas de navegador | 1.200 a 1.800 líneas, 6 a 8 PR |

B puede empezar después de la H2; D, después de Figma; C, después de B y de su ADR; y E, después de C y D. El bloque A (raíz) es ahora la feature aparte: entre 700 y 1.000 líneas, en 3 o 4 PR, más el cambio del *ruleset* por la persona.

## Enmiendas de la H2

_Aprobadas el 2026-11-17 por la persona que dirige el trabajo, como responsable funcional, al resolver la H2 del `plan.md` (#218): la 1 con la decisión H2‑5, sobre el commit 995e7dd, y la 2 con la decisión H2‑8, después de la primera verificación acotada de ese commit. Cambian reglas, así que la H1 se firmó de nuevo para esos criterios. La enmienda 1 va al Doc. 03 v0.6 §5.4. La 2 no cambia ningún documento funcional; sí `docs/arquitectura/01` y `02` (véase el plan, «Documentos que cambian»). La persona amplió la enmienda 2 a 008-03 y 008-47 después de la segunda verificación acotada, la del cambio de H2‑8._

| # | Criterios | Cambio | Motivo |
|---|---|---|---|
| 1 (H2‑5) | 008-18 | CJ08 es *no evaluable* cuando `jurisdiccion.codigo_dane` está en `PENDIENTE` | La plantilla trae el ajuste `SAN_ANDRES` con el DANE en `PENDIENTE`: leído al pie de la letra, CJ08 daba un error que 008-31 no espera. Sin DANE no se puede comparar, y CJ17 ya bloquea |
| 2 (H2‑8) | 008-07, 008-03 y 008-47 | Por encima del tope duro, el intento ya no queda en la auditoría (tampoco en la de 008-47): el BFF mira el `Content-Length` del navegador antes de reenviar (o cuenta los bytes si no viene) y responde 413 `TAMANO` sin leer el resto del cuerpo, y la API, si le llega un cuerpo así, deja de leer y responde lo mismo; los dos lo dejan en su registro técnico. La API cuenta los bytes al leer, sin depender de `Content-Length`, y audita con su SHA‑256 todo lo que llega dentro del tope. Un usuario sin permiso que envía más del tope recibe ese 413 y no el 403 de 008-03, porque el BFF no conoce los permisos | Auditar por encima del tope exigía que el BFF avisara a la API, y ese aviso dio altos en tres rondas de revisión: necesitaba un mecanismo de autorización nuevo y chocaba con el *gateway*, que quita el `Content-Length` al reenviar |

## Documentos que cambian

_Para el orquestador: esta sesión no los toca. Cada cambio va en su propio PR de documentos, con la versión de cada documento, después de la H1 (o de la H2, si es del modelo o de un ADR)._

| Documento | Cambio | Por |
|---|---|---|
| Doc. 03 (v0.6) | §5.2: la fila `vigencia` (se valida contra la vigencia de la administración, no se materializa en `tax.fiscal_year`), las filas que «se materializan» (las llena después la feature de cada tabla) y la nota de la precedencia; §5.3: los estados *Rechazada* y *Anulada* y la etiqueta de la publicación (guarda la copia inmutable; ya no «materialización transaccional en tablas»); §5.4: CJ17 y CJ18, el alcance de CJ02, CJ04, CJ05 y CJ06, las clases de hallazgo, CJ09 y CJ10, y la versión del validador; §5.5: la precedencia; §5.6: el esquema `jurisdiction` y sus columnas; §7: los cambios a otros documentos; §8: el pendiente 9 resuelto y la precedencia; §9.2: CJ09, CJ10, CJ17 y CJ18; §9.4 y §9.5: el administrador no activa las modalidades por fuera del flujo de la 1.5.9, y `ADMINISTRACION_DIRECTA` | Decisiones 1, 2, 4, 5, 7, 11 a 15, 17, 21 y 23 |
| Doc. 01 (v0.7) | §3: el esquema de la 1.5.9; §4: las filas de la 1.5.9 en la matriz de acciones; la tabla de permisos de acción de la 1.5.9 (como la de §5); §6.1: la tabla del punto 9 y los puntos 4 a 7; §6.7: las opciones 1.5.5 a 1.5.8 solo muestran lo publicado; §8: los eventos de la 1.5.9; §11: el pendiente 8 para la 1.5.9 | Decisiones 1, 2, 6, 9 y 23 |
| Doc. 05 (v0.3) | §5.1: las sanciones se leen de la configuración publicada y la opción 1.5.8 solo las muestra | Decisión 1 |
| ERD (2.5) | El esquema `jurisdiction` con su tabla (o tablas) y las tablas de las piezas comunes del motor de ingesta donde vivan (decisión 2), con RLS, permisos de `liv_app`, la FK de `ledger.tax_obligation` y la nota del checklist previo a Flyway | Decisión 23 (en la H2) |
| ADR nuevos | Dependencias entre módulos (decisión 16); excepción temporal de §7 de seguridad, con su fin en la feature 1.3 o antes de producción, lo que llegue primero, y las obligaciones de esa feature: escanear y migrar los originales ya guardados (decisión 10); cargador de YAML de producción, si no lo cubre el 0032 (decisión 3); auditoría de rechazos, si cambia el patrón del 0025 (decisión 18) | Decisiones 3, 10, 16 y 18 |
| `AGENTS.md` | §5.2: `ADMINISTRACION_DIRECTA` | Decisión 15 |
| `docs/arquitectura/01` | §3.1 (nota 1): el esquema `jurisdiction` deja de ser propuesta; §3.2: las flechas nuevas; §5.3: cuándo se construye cada materialización, y que la validación de los anexos (IN‑11) llega con la feature aparte, no con la 1.5.9; §6: los estados del motor de ingesta | Decisiones 1, 2, 16 y 23 |
| `docs/arquitectura/02` | §7: remisión al ADR de la excepción | Decisión 10 |
| Anexos YAML | Comentario del ciclo de vida (`CARGADO` → `CARGADA`…) y la referencia al «administrador del sistema», en su propio proceso. Va **después de la feature aparte o dentro de ella**, porque cambia el SHA‑256 de los anexos: en ese mismo proceso se rehace el resultado del Doc. 03 §9.2 con su SHA‑256 nuevo y se actualizan las copias de `1.1/` del backend y la prueba de 008-32 | Decisiones 2 y 7 |
| `backend/.gitattributes` | Fin de línea LF para las copias de los anexos | 008-32 |
| *Roadmap* (`spec/constitution/roadmap.md`) | La feature aparte «validador de anexos y CI» (criterios 004‑13 y 008-48 a 008-52, `.gitattributes` de la raíz para los anexos y la ruta crítica `tools/config-jurisdiccion/**` en `AGENTS.md` §4.3) entra al *backlog* de la Fase 1, con prioridad antes de cualquier PR que toque los anexos, y hereda el alcance del ADR 0034 para el validador de la raíz; la línea de la 1.5.9 deja de decir que incluye ese validador. En la 1.2 (usuarios, roles y permisos) se anota el control de la decisión 2 (alertar las asignaciones de rol que crucen cargar y aprobar). Las dos cosas van también a las decisiones abiertas y los próximos pasos de `ESTADO.md` | Decisiones 2 y 19 |
