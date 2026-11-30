# Documento 03 — Configuración por jurisdicción y estructura real de las tablas base 2026

> **Proyecto:** Liquidación del impuesto anual de vehículos automotores
> **Documentos relacionados:** `01_Menu_y_Cargue_Tablas_Base_Liquidacion.md` · `02_Homologacion_y_Reglas_de_Liquidacion.md` · `04_Cuenta_Corriente_y_Recaudo.md` · `05_Cartera_Intereses_Sanciones_Prescripcion.md`
> **Insumos analizados:** Tablas 1 a 9 de la Resolución MinTransporte 20253040048935 del 26‑nov‑2025 (XLSX) y el texto de la resolución (PDF).
> **Entregables asociados:** `config_jurisdiccion_plantilla_2026.yaml` · `Prevalidacion_Tablas_Base_Gravable_2026.xlsx`
> **Versión:** 0.6 — fija las reglas de la opción 1.5.9 con la feature 008 (H1 del 2026-11-16 y H2 del 2026-11-17): la publicación guarda la copia inmutable y las tablas las llena cada feature (§5.2); ciclo de vida con *Rechazada* y *Anulada* y los códigos `CJC-01` a `CJC-04` (§5.3); reglas nuevas CJ17 y CJ18, clases de hallazgo, alcance de CJ02, CJ04 a CJ06, CJ08, CJ09, CJ10 y CJ12, y versión del validador (§5.4); cada configuración es completa (§5.5); tabla `jurisdiction.jurisdiction_config` (§5.6); las modalidades solo se activan por el flujo de la 1.5.9 (§9.4 y §9.5); pendiente 9 resuelto y pendientes 10 a 12 nuevos (§8). Son propuestas pendientes de revisión jurídica (antes: 0.5, secciones `recaudo` y `cartera`, reglas CJ15 y CJ16 y el resultado de Ipiales con CJ01 a CJ16; 0.4, criterio del 20 % por dirección declarada y descuento efectivo tras redondeo)

---

## 1. Decisiones incorporadas

| # | Decisión del equipo | Cómo queda en el diseño |
|---|---|---|
| 1.1 | La jurisdicción se soporta en un **archivo de configuración** con los parámetros y reglas de liquidación del municipio o departamento | Archivo YAML por jurisdicción y vigencia, cargado en la nueva opción **1.5.9**, con su propio ciclo de carga, validación, aprobación y publicación (§5.3; v0.6: sin *staging* por filas) |
| 1.2 | Las tablas del Ministerio vienen en **miles de pesos** (21.600 = $21.600.000) | `multiplicador_tablas: 1000` fijo en la configuración; el asistente de carga ya no lo pregunta, lo toma de la configuración y lo valida con la regla F010 (§3.3) |
| 1.3 | Se entregan las tablas base 2026 | Se analizó la estructura real y se prevalidaron las 9 tablas con el motor de validación (§2 y §3) |

---

## 2. Resultado de la prevalidación de las tablas 2026

Las 9 tablas pasaron las validaciones bloqueantes: **ningún error**. Pueden publicarse una vez el aprobador revise las 13 advertencias.

| Tabla | Contenido | Referencias (filas) | Avalúos (referencia × año modelo) | Filas genéricas "no incluidos" | Potencia en kW | Errores | Advertencias |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Automóviles | 4.836 | 117.756 | 131 | 1 | 0 | 1 |
| 2 | Camionetas y camperos | 3.373 | 82.501 | 76 | 0 | 0 | 0 |
| 3 | Camionetas doble cabina | 622 | 14.758 | 33 | 0 | 0 | 4 |
| 4 | Eléctricos | 234 | 5.850 | 0 | 118 | 0 | 0 |
| 5 | Motos, motocarros, cuatrimotos y eléctricos de dos/tres ruedas | 2.753 | 68.321 | 21 | 48 | 0 | 6 |
| 6 | Pasajeros | 874 | 21.034 | 34 | 0 | 0 | 0 |
| 7 | Carga | 3.090 | 71.610 | 235 | 0 | 0 | 2 |
| 8 | Ambulancias | 49 | 1.225 | 0 | 0 | 0 | 0 |
| 9 | Híbridos | 259 | 6.475 | 0 | 0 | 0 | 0 |
| | **Total** | **16.090** | **389.530** | **530** | **167** | **0** | **13** |

**Las 13 advertencias.** Son 12 filas que forman 6 pares con los mismos atributos de identificación (clase, marca, línea, cilindraje, tonelaje y pasajeros) pero valores distintos, más un automóvil con potencia en kW dentro de la tabla de combustión. Al homologar, el sistema no puede decidir solo entre los dos registros de cada par, así que van a revisión manual:

| Tabla | CTR | Referencia |
|---:|---|---|
| 3 | 15864 / 15865 | FORD F‑650 SUPER DUTY 7200 |
| 3 | 15873 / 15874 | FORD RANGER XL 4X4 MT 1996 |
| 5 | 11337 / 11340 | BRP CAN AM OUTLANDER 450 |
| 5 | 15457 / 16719 | KAWASAKI KLE300C 300 |
| 5 | 16771 / 16772 | TRIUMPH STREET TWIN 900 |
| 7 | 16167 / 16168 | MITSUBISHI ‑ FUSO FAV1PH2LNQA 3907 |
| 1 | 15741 | BYD SEAGULL con "55 Kw" en la tabla de automóviles (eléctrico fuera de la Tabla 4) |

El detalle fila por fila, con los 1.388 hallazgos informativos, está en `Prevalidacion_Tablas_Base_Gravable_2026.xlsx`.

---

## 3. Estructura real del archivo del Ministerio (reemplaza el layout supuesto del Doc. 01 §6.3)

### 3.1 Formato

| Aspecto | Valor real |
|---|---|
| Formato | **XLSX** (no CSV). El importador acepta XLSX de forma nativa y CSV como alternativa |
| Archivos | Uno por tabla (9 archivos); hoja única `Bases Gravables` |
| Filas 1–3 | Título: "MINISTERIO DE TRANSPORTE" y "TABLA N.‑ BASE GRAVABLE DE … PARA EL AÑO FISCAL 2026 (CIFRAS EN MILES DE PESOS)" |
| Filas 4–5 | **Encabezado en dos filas**: la fila 4 trae los grupos (CAPACIDAD (6), AÑO MODELO (7)); la fila 5 trae las subcolumnas (TONELAJE, PASAJEROS, años) |
| Fila 6 en adelante | Datos |
| Unidad | Miles de pesos, enteros, sin decimales |

### 3.2 Mapeo de columnas

| Col. | Encabezado | Destino en el modelo | Observaciones |
|---|---|---|---|
| A | `#` | `source_row_number` auxiliar | Consecutivo del Ministerio; no es llave |
| B | `CTR` | `catalog_entry.ministry_reference_code` | **Llave de la referencia.** Único en las 9 tablas (16.090 valores, sin repetidos) |
| C | `ID` | `catalog_entry.ministry_internal_id` (nuevo) | 674 filas vacías y 158 repetidas: **no sirve como llave** |
| D | `FECHA` | `catalog_entry.ministry_record_date` (nuevo) | Fecha de creación de la referencia; frecuentemente vacía |
| E | `PROYECCION` | `catalog_entry.origin_type` (nuevo) | `Inicial`, `Adición` o vacío |
| F | `TIPO (1)` | `vehicle_reference.vehicle_type` | Coincide con la tabla, salvo en las tablas 4 y 9, donde indica la tecnología (ELECTRICOS / HIBRIDOS) |
| G | `CLASE (2)` | `original_vehicle_class` | En las tablas 4 y 9 la clase es mixta (AUTOMOVIL, CAMIONETAS Y CAMPEROS, CARGA, BUS…) |
| H | `MARCA (3)` | `original_brand` | |
| I | `LINEA (4)` | `original_line` | Incluye las filas genéricas "LINEAS Y CILINDRAJES NO INCLUIDOS ANTERIORES A AÑO BASE" |
| J | `CILINDRAJE (5)` | `original_engine_cc` **o** `power_kw` (nuevo) | Numérico en cc; en eléctricos llega como texto con kW ("276 KW", "2,0 Kw", "2.7 kW / 3.63 HP") |
| K | `TONELAJE` | `vehicle_reference.load_capacity` | Decimal (p. ej. 3,4); atributo de búsqueda en la Tabla 7 |
| L | `PASAJEROS` | `vehicle_reference.passenger_capacity` | Atributo de búsqueda en la Tabla 6 |
| M | `2001 y Anteriores` | `vehicle_valuation.model_year = 2001`, `source_column = "2001 y Anteriores"` | Aplica a todo modelo ≤ 2001 (art. 6) |
| N–AK | `2002` … `2025` | `vehicle_valuation.model_year` | 24 columnas; con la M suman 25 años modelo |

**Conversión:** `commercial_value = valor_celda × 1000`. Se conservan `source_value` (texto original) y `source_column` (encabezado).

### 3.3 Reglas de validación nuevas o ajustadas (complementan el Doc. 01 §6.5)

| Código | Regla | Severidad |
|---|---|---|
| `F009` | El título (fila 2) no declara "CIFRAS EN MILES DE PESOS" o la unidad no coincide con el multiplicador configurado | ADVERTENCIA |
| `F010` | Mediana de los valores del lote × multiplicador fuera de [$1.000.000 – $500.000.000]. Detecta un multiplicador equivocado sin generar miles de advertencias por fila | ERROR |
| `F011` | Encabezado de dos filas no reconocido o columnas fuera de posición | ERROR |
| `R009` | (ajustada) Valor fuera de un rango extremo: < $50.000 o > $10.000 millones; en la Tabla 5, < $10.000. Los avalúos bajos de modelos antiguos (p. ej. 90 = $90.000) son reales y no se marcan | ADVERTENCIA |
| `R014` | Dos o más filas con los mismos atributos de identificación. Con valores distintos es ADVERTENCIA (homologación ambigua); con valores idénticos es INFO | ADVERTENCIA / INFO |
| `R015` | ID del Ministerio vacío o repetido | INFO |
| `R016` | Fila genérica "no incluidos": solo tiene valor en "2001 y Anteriores" y se marca `is_generic_brand_row = true` | INFO |
| `R017` | Potencia en kW dentro de una tabla de combustión (Tablas 1–3 y 6–9) | ADVERTENCIA |
| `R018` | Texto con minúsculas, tildes o espacios extra, cilindraje numérico guardado como texto o potencia en formato mixto: se normaliza sin bloquear | INFO |

> Con la regla R009 original (mínimo $1.000.000) las tablas 2026 habrían generado 1.241 advertencias falsas por avalúos bajos legítimos de modelos antiguos. Por eso el rango se volvió extremo y la detección del multiplicador pasó a la regla de lote F010.

### 3.4 Situaciones de datos con regla de negocio propia

| Situación | Tratamiento |
|---|---|
| **No hay columna de año modelo 2026** (las tablas llegan hasta 2025) | Un modelo 2026 que entra en circulación por primera vez en 2026 se liquida con la factura sin IVA (Ley 633/2000 art. 90). Un modelo 2026 matriculado en 2025 que llega a la vigencia 2026 como usado se trata como vehículo no incluido: similar o inclusión en SIBGA (art. 10). **Por confirmar con jurídica.** |
| Fila genérica de marca | Solo se usa para modelos ≤ 2001 cuya línea o cilindraje no aparezca (art. 6 par.). Nunca se elige para modelos ≥ 2002 |
| Eléctricos | La Tabla 4 se busca por tipo, clase, marca y línea (sin cilindraje, art. 3‑D). En la Tabla 5 los eléctricos se ubican por potencia en W/kW (art. 3‑E) |
| Tabla 6 (pasajeros) y Tabla 7 (carga) | El número de pasajeros (Tabla 6) y el tonelaje (Tabla 7) son atributos obligatorios de búsqueda (art. 3‑F y 3‑G) |
| Clases en las tablas 4 y 9 | La categoría de tarifa sale de la **tecnología** (tabla 4 = eléctrico) y no de la clase |

---

## 4. Reglas de la Resolución 2026 llevadas al sistema

| Artículo | Regla | Implementación |
|---|---|---|
| 2 | La base gravable es el valor de la tabla según marca, línea, cilindraje, capacidad y año modelo | Catálogo publicado (Módulo 1) |
| 3 A–I | Atributos de búsqueda por tabla | `config.base_gravable.catalogo_ministerio.tablas[].atributos` define qué atributos usa la homologación en cada tabla |
| 3 par. 2 | Si la licencia de tránsito no trae los datos, se pide una certificación al organismo de tránsito, la factura, la declaración de importación o una certificación del importador | Homologación individual: adjunto obligatorio y causal `DATOS_INCOMPLETOS_LICENCIA` |
| 3 par. 3 | Si la línea existe pero el cilindraje no, se aproxima a la centena: cifra final < 50 baja a la centena inferior; ≥ 50 sube a la superior | **Nuevo nivel de homologación `CILINDRAJE_APROXIMADO`.** Ej.: 1.548 cc → 1.500; 1.596 cc → 1.600 |
| 3 par. 4 | El servicio público de carga y pasajeros solo se grava donde la ley lo establezca | `config.sujecion.servicio_publico` |
| 4 | Antiguos y clásicos: 50 % del valor del año modelo 2001 | Ajuste `ANTIGUO_CLASICO` sobre `VALOR_ANIO_BASE` |
| 5 | Blindados: base +10 % | Ajuste `BLINDADO` |
| 6 | Modelos ≤ 2001: valor de la columna "2001 y Anteriores"; si no hay línea, se usa la fila genérica de la marca | Nivel de homologación `GENERICA_MARCA_ANIO_BASE` |
| 7 | Internación temporal: 50 % | Ajuste `INTERNACION_TEMPORAL` |
| 8 | San Andrés, Providencia y Santa Catalina: 45 % | Ajuste `SAN_ANDRES`, solo si la jurisdicción es DANE 88 |
| 9 | La base de vigencias anteriores no se modifica; si un vehículo no estaba incluido, se usa uno similar de esa vigencia | Catálogos publicados inmutables; similar por vigencia |
| 10 | Vehículos no incluidos: uno similar o solicitud de inclusión al Ministerio | Menú 2.6.4 y registro para el reporte SIBGA |
| 11 | Las secretarías reportan cada mes al Ministerio los vehículos registrados, asimilados o ajustados | **Nueva opción 1.6.7, "Reporte mensual SIBGA"** (§6) |
| 12 | El contribuyente puede autoliquidar voluntariamente con una base mayor | Liquidación individual: `base_source_type = VOLUNTARY_HIGHER`, solo si es mayor que la de tabla |
| 14 | La resolución aplica exclusivamente a 2026 | `catalog.fiscal_year = 2026`; la liquidación de otras vigencias usa su propio catálogo |

**Cascada de homologación actualizada** (reemplaza la del Doc. 02 §A.3):

| Nivel | Método | Puntaje | Resultado |
|---|---|---|---|
| 1 | `MINISTRY_CODE` (CTR) | 100 | Auto |
| 2 | `CARRYOVER` | 98 | Auto |
| 3 | `EXACT_ATTRIBUTES` (atributos de la tabla según el art. 3) | 95 | Auto, si hay un solo candidato |
| 4 | `CILINDRAJE_APROXIMADO` (art. 3 par. 3) | 92 | Revisión (la norma dice "se podrá") |
| 5 | `GENERICA_MARCA_ANIO_BASE` (art. 6 par., solo modelos ≤ 2001) | 90 | Revisión |
| 6 | `FUZZY` | 70–89 | Revisión |
| 7 | `MULTIPLE` (incluye los pares R014) | — | Revisión |
| 8 | `NO_MATCH` | 0 | Similar (art. 10) |

---

## 5. Archivo de configuración por jurisdicción

### 5.1 Propósito

Un archivo por **jurisdicción + vigencia** (`config_jurisdiccion_<DANE>_<AÑO>.yaml`) reúne todas las reglas que cambian entre departamentos, distritos o municipios y entre años. El motor de liquidación no tiene ninguna regla escrita en el código: todo lo lee de la configuración publicada. La plantilla para 2026 es `config_jurisdiccion_plantilla_2026.yaml`.

### 5.2 Secciones

| Sección | Contenido | Dónde se usa, o qué tabla la llena después (v0.6) |
|---|---|---|
| `jurisdiccion` | Tipo (departamento, distrito capital, distrito o municipio), código DANE, administración, NIT, departamento padre, zona de frontera | Se valida contra la entidad territorial de la administración (`core.territorial_entity` y `core.tax_administration`): el DANE y el tipo deben coincidir (CJ17). Si los demás datos (NIT, departamento padre, zona de frontera) llenan después `core`, y qué fuente prevalece, es el pendiente 12 (§8) |
| `competencia` | Modalidades activas (qué vehículos liquida o controla la administración), con su universo y distribución (§9.5) | Filtro de universo en homologación y liquidación; `ledger.revenue_distribution` |
| `vigencia` | Año, fechas, versión | No se materializa: se valida contra la vigencia de la administración (`tax.administration_fiscal_year` y las fechas de `tax.fiscal_year`; CJ17) |
| `normas` | Resolución, decreto de rangos, leyes, estatuto territorial | `documents.legal_instrument` |
| `base_gravable` | Multiplicador 1000, llave CTR, atributos por tabla, factura sin IVA, aproximación de cilindraje, fila genérica, similar, ajustes (blindado, antiguo, internación, San Andrés) y su orden | Parámetros de importación y homologación, `tax.base_adjustment_rule` |
| `sujecion` | Vehículos no gravados, servicio público, criterio para motos eléctricas | Reglas de `core.vehicle_tax_status` |
| `categorias` | Reglas ordenadas de clasificación de tarifa | `tax.vehicle_category_map` |
| `tarifas` | Rangos (inferior exclusivo, superior inclusivo) por categoría | `tax.tax_rate` |
| `conservacion_tarifa` | Mantener la tarifa del año anterior si el vehículo sube de rango por la nueva tabla | Parámetro `RATE_CARRYOVER` |
| `causacion` | Fecha general, vehículos nuevos, proporcionalidad, fracción de mes | Motor de liquidación |
| `calendario` | Grupos (p. ej. último dígito de placa), inicio de pago, límite de descuento, **límite sin multas ni intereses**, descuento por pronto pago y plazos de vehículos nuevos | `tax.tax_calendar`; `ledger.tax_obligation.due_date` |
| `beneficios` | Descuentos y exenciones con orden, tope y años | `tax.tax_benefit` |
| `redondeo` | Momento, método y múltiplo | Motor de liquidación |
| `distribucion_recaudo` | Se deriva de las modalidades activas de `competencia` (80/20 de la Ley 488 art. 150; 100 % UEDF para internados) | `ledger.revenue_distribution` |
| `recaudo` | Canales (`canales`), bancos con convenio y su `cuenta_recaudo_ref` (referencia al gestor de secretos, nunca el número de cuenta; `docs/arquitectura/02` §6), recibo de pago, formato del archivo bancario (`formato_preferido`, `formato_alterno` y `formato_por_banco`), imputación, descuento en pagos parciales, saldo a favor, distribución y reporte del 20 % (`reporte_participacion_20`). Detalle en el Doc. 04 §12.5 | Parámetros del Módulo 4 (`ledger.payment_receipt`, `ledger.bank_file`, `ledger.payment_allocation`, `ledger.credit_balance`, `ledger.revenue_distribution`, `ledger.participation_report`) |
| `reportes` | SIBGA mensual | Opción 1.6.7 |
| `cartera` | `intereses_mora` (tasa de referencia, puntos a restar, fórmula, base y redondeo de la causación), `sanciones` (`sistema_determinacion`, `uvt`, `sancion_minima_uvt` en **UVT** y no en pesos, `requiere_acto_en_firme`, `reglas` y `estatuto_territorial`), `prescripcion` (años, inicio del término, eventos, semáforo y `competente`), `cartera_historica` y `antiguedad`. Las tasas de usura no van aquí: se cargan como datos. Detalle en el Doc. 05 | Parámetros del Módulo 5; `sanciones` → `tax.penalty_rule`, que llena desde lo publicado la feature que la cree (Doc. 05 §5.1) |
| `parametros_sistema` | Umbrales de homologación, rangos de importación, tamaño de bloque | Menú 1.8 |

Cada regla lleva `estado` (`VIGENTE`, `POR_CONFIRMAR` o `PENDIENTE`) y una referencia a su norma.

**Qué hace la publicación (v0.6; decisión 1 de la feature 008).** Publicar guarda solo la **copia inmutable** de la configuración completa: el archivo original y su contenido (§5.6). Las tablas que la tercera columna marca para llenar desde lo publicado no se llenan al publicar: cada feature que cree una de ellas (1.3, 1.5.5 a 1.5.8, Módulo 4) agrega el paso que la llena desde lo publicado, también desde las versiones ya publicadas, una vez, de forma idempotente, sin tocar la copia y con auditoría. Las de `tax` y `ledger` se llenan escuchando el evento de la publicación (§5.3), después de ella y no en su misma transacción. `documents.legal_instrument` es la excepción: `documents` no puede leer `jurisdiction` sin cerrar un ciclo, así que la propuesta es que `jurisdiction` escuche su propio evento de la publicación y, fuera de su transacción, entregue las normas por la fachada de `documents`, con el mismo llenado idempotente de las versiones ya publicadas; lo confirma la feature de la opción 1.3 con su ADR. Si se llenan por versión (con la clave `jurisdiction_config_id`) o solo con la *Publicada* de cada vigencia lo decide la primera feature que cree una tabla (§8, punto 11); la recomendación es por versión, porque cada liquidación guarda su `jurisdiction_config_id`.

**Precedencia (v0.6):** cada configuración es completa y no se combina con otra (§5.5).

### 5.3 Ciclo de vida (opción 1.5.9, "Configuración de jurisdicción")

```mermaid
stateDiagram-v2
    [*] --> CARGADA : Subir YAML + SHA-256
    CARGADA --> VALIDADA : Validación sin errores
    CARGADA --> CON_ERRORES : Validación con errores
    VALIDADA --> APROBADA : Aprobador distinto del cargador
    VALIDADA --> RECHAZADA : Aprobador, con motivo
    VALIDADA --> ANULADA : El cargador, con motivo
    APROBADA --> PUBLICADA : Guarda la copia inmutable
    APROBADA --> RECHAZADA : Aprobador, con motivo
    PUBLICADA --> REEMPLAZADA : Nueva versión publicada
```

Reglas del ciclo de vida (v0.6; decisiones 2, 7, 8 y 9 de la feature 008). Son propuestas pendientes de revisión jurídica:

- **Una carga por archivo.** Cada carga es una versión con su número: el de la última versión publicada de la vigencia más uno, o 1. Se carga y se valida en la misma operación, así que *Cargada* es solo de paso y no se guarda: si la validación no termina, no queda nada. Un archivo que el cargador seguro rechaza antes de interpretarlo no se guarda (`CG-06`, Doc. 01 §2).
- **Quién hace cada acción** (permisos de acción del Doc. 01 §4.2): carga y anula `CARGADOR_TABLAS`; aprueban, rechazan y publican `JURIDICO` o `APROBADOR_TABLAS`, siempre distintos de quien cargó (`CG-01`); quien publica puede ser quien aprobó.
- **Rechazar** (desde *Validada* o *Aprobada*) y **anular** (solo el cargador, sobre la suya *Validada*) exigen un motivo (`CG-05`). Una versión *Aprobada* que no se puede publicar se rechaza.
- **Estados finales:** *Con errores*, *Rechazada*, *Anulada* y *Reemplazada*. Una corrección es siempre una carga nueva.
- **Una sola versión en curso** (*Validada* o *Aprobada*) y una sola *Publicada* por administración y vigencia. Una *Con errores* no bloquea.
- **La vigencia** de la administración debe estar *En preparación* (Doc. 01 §5) para cargar y para publicar. La feature de la opción 1.5.1 amplía la regla junto con la vuelta a *En preparación*.
- **Aprobar** exige marcar como revisada cada regla `POR_CONFIRMAR` y la `tarifa_maxima` de `ELECTRICO` (la lista de revisión de §5.4) y aceptar las advertencias, sobre el resultado de validación que la pantalla mostró y con la versión actual del validador.
- **Publicar** es atómico: la versión pasa a *Publicada*, la publicada anterior de la vigencia pasa a *Reemplazada* y apunta a la nueva, y se emite el evento de la publicación (administración, vigencia, versión y versión reemplazada), que escuchan la auditoría y las features que llenen sus tablas (§5.2). Dentro de su transacción comprueba que el archivo, el resultado y la versión del validador son los aprobados, que la versión publicada contra la que se comparó (CJ11) sigue siendo la publicada, que la vigencia sigue *En preparación* y que validar de nuevo da los mismos hallazgos. Si algo falla, no cambia nada y la versión sigue *Aprobada*.
- Una acción que el diagrama no permite desde el estado actual se rechaza con el estado actual y no cambia nada (`CG-02`).

**Códigos de rechazo de la opción 1.5.9** (v0.6; H2‑4 de la feature 008). Se suman a los del motor de ingesta (`CG-01` a `CG-06`, Doc. 01 §2) y a V‑04 (Doc. 01 §5). Una vigencia que no existe en la administración se responde como cualquier recurso ajeno o inexistente (404), sin decir si existe en otra.

| Código | Cuándo | HTTP |
|---|---|---|
| `CJC-01` | Al cargar, la vigencia existe pero no está *En preparación* (*Planeada*, *Lista* o *Habilitada*). Una *Cerrada* da V‑04. Al publicar, una vigencia que ya no está *En preparación* da `CJC-04` | 409 |
| `CJC-02` | Al aprobar, faltan marcas de la lista de revisión o la aceptación de las advertencias, o el resultado que vio el aprobador no es el de la versión. Dice cuántas marcas faltan | 422 |
| `CJC-03` | Al aprobar, el resultado de validación es de otra versión del validador (por ejemplo, después de un despliegue): la versión se rechaza y se carga de nuevo | 409 |
| `CJC-04` | Al publicar, falló una de las comprobaciones de la publicación, con su motivo: el archivo (`FILE_CHANGED`), el resultado (`RESULT_CHANGED`), la versión del validador (`VALIDATOR_CHANGED`), la versión publicada (`PUBLISHED_CHANGED`), el estado de la vigencia (`FISCAL_YEAR_NOT_IN_PREPARATION`) o la nueva validación (`REVALIDATION_DIFFERS`) | 409 |

### 5.4 Validaciones del archivo

**Cómo se informa el resultado (v0.6; decisiones 5, 13, 14 y 17 de la feature 008):**

- **Todas las reglas, todos los hallazgos.** La validación evalúa todas las reglas y da todos sus hallazgos, no solo el primero. Si CJ01 da errores, las demás reglas no se evalúan y el resultado lo dice. Con algún error, la carga queda *Con errores*; sin errores, *Validada*.
- **Tres clases de hallazgo.** Cada hallazgo tiene su clase, el código de la regla, la ruta del campo y su motivo:
  - **error:** impide aprobar;
  - **advertencia:** no impide aprobar; el aprobador la acepta;
  - **no evaluable:** la regla no se puede comprobar todavía; informa y no se acepta ni bloquea.
- **Una advertencia por ruta.** Un valor `PENDIENTE` se informa en su ruta; una regla, en la ruta del objeto que tiene su `estado` (también cuando el `PENDIENTE` es su `estado`). Si varias reglas señalan la misma ruta, es una sola advertencia con todos sus códigos. Una ruta con un error no da advertencia.
- **Lista de revisión.** Cada regla `POR_CONFIRMAR` y la `tarifa_maxima` de `ELECTRICO` (CJ05) entran en la lista que el aprobador marca como revisada (§5.3), con su ruta y su norma. La lista y las advertencias se informan también cuando hay errores, salvo cuando CJ01 da errores.
- **Sin valores tributarios en el validador.** El validador compara contra lo que dice el propio archivo. Los únicos datos fijos son constantes que no son tributarias y que están en el texto de las reglas, como el DANE 88 de CJ08, los valores de las enumeraciones o un booleano exigido; nunca tarifas, porcentajes, fechas ni montos.
- **Versión del validador.** El conjunto de reglas CJ tiene una versión `MAYOR.MENOR.PARCHE` que empieza en `1.0.0`: sube el menor con una regla nueva o más estricta, y el parche con una corrección que no cambia ningún resultado de las pruebas *golden* (§9.2); cuándo sube el mayor no está decidido (§8, punto 11). Cada validación y cada publicación guardan esa versión y la del esquema (`schema_version`; §8, punto 9). Hoy no hay acción de volver a validar: la traerá la feature que publique la segunda versión del validador.
- **Modalidades que liquidan:** las que el archivo declara con `activa: true` y `liquida: true`; no hay una lista en el código.

| Código | Regla |
|---|---|
| `CJ01` | El YAML es válido contra el esquema de la versión que declara en `esquema_version` (hoy `1.0` o `1.1`), nunca contra otro. Una versión que no existe, o que falta, es un error. Si CJ01 da errores, las demás reglas no se evalúan |
| `CJ02` | Sin `PENDIENTE` en reglas obligatorias: jurisdicción, tarifas de las categorías usadas, redondeo y calendario, y las que el archivo marque `obligatoria: true`; y, solo si alguna modalidad activa liquida, `cartera.intereses_mora` y `cartera.prescripcion`, aunque traigan `obligatoria: true` (decisión 11 de la feature 008). Las demás obligatorias lo son aunque ninguna modalidad liquide, y CJ02 solo mira las reglas presentes: un municipio que solo recibe el 20 % y no trae `calendario` ni `redondeo` pasa, y si los trae en `PENDIENTE` es un error (H2‑6). `cartera.prescripcion.competente` no cuenta: solo hace falta para firmar el acto y CJ16 lo reporta como advertencia. Además, si un campo numérico de `cartera` (fracción o año; las demás clases numéricas no admiten `PENDIENTE` y las rechaza CJ01) está en `PENDIENTE`, la regla que lo contiene (el objeto más cercano con `estado`) también debe estar en `estado: PENDIENTE`; con `VIGENTE` o `POR_CONFIRMAR` es un error. Los `POR_CONFIRMAR` exigen que el aprobador marque la revisión. Cada otro valor `PENDIENTE` y cada otra regla en `PENDIENTE` son advertencias |
| `CJ03` | Cada `norma` citada en cualquier parte del archivo existe en la sección `normas`; si no, es un error en la ruta de la cita. No se exige que la norma esté registrada en la opción 1.3 (decisión 22 de la feature 008) |
| `CJ04` | Los rangos de tarifa de cada categoría **usada** son continuos, sin huecos ni solapamientos (el inferior es exclusivo y el superior inclusivo), el primero empieza en 0 y el último es abierto (`hasta_inclusivo: null`); una categoría usada sin rangos es un error. Una categoría se usa si alguna regla de `categorias` la asigna y, para `PUBLICO`, solo si además `sujecion.servicio_publico.gravado` es `true`. Una categoría que no se usa y no tiene rangos es una advertencia de su regla (decisión 12 de la feature 008) |
| `CJ05` | Si `tarifas` trae la categoría `ELECTRICO`, su `tarifa_maxima` es obligatoria (si falta, es un error) y cada una de sus tarifas es ≤ esa `tarifa_maxima`. La `tarifa_maxima` declara el límite legal (1 % por la Ley 1964/2019 art. 3) y el aprobador la marca como revisada contra la norma: el validador no tiene el 1 % escrito (decisión 14 de la feature 008) |
| `CJ06` | La distribución del recaudo de cada modalidad que liquida, activa o no, suma exactamente 1 (100 %). La modalidad `PARTICIPACION_20`, que no liquida, no se suma: su 20 % es la participación que recibe (decisión 12 de la feature 008) |
| `CJ07` | Reemplazada por CJ13 |
| `CJ08` | El ajuste `SAN_ANDRES` solo existe si el DANE es 88. Con otro DANE es un error (motivo `SAN_ANDRES_OUTSIDE_88`). Si `jurisdiccion.codigo_dane` está en `PENDIENTE`, CJ08 es *no evaluable* (motivo `DANE_PENDING`): no se puede comparar, y CJ17 ya da el error de ese DANE (enmienda 1 de la feature 008, H2‑5) |
| `CJ09` | El `multiplicador_tablas` coincide con la unidad declarada en el título de las tablas cargadas (F009). Mientras la vigencia no tenga catálogo de avalúos publicado, es *no evaluable* (motivo `NO_PUBLISHED_CATALOG`) y no bloquea; la comprueba la feature del catálogo contra la configuración publicada (decisión 5 de la feature 008) |
| `CJ10` | La vigencia de la configuración coincide con la del catálogo publicado. Sin catálogo publicado, es *no evaluable*, como CJ09 |
| `CJ11` | Comparación con la versión publicada de la vigencia: cada valor que cambió, se agregó o se quitó, con su ruta, el valor anterior y el nuevo, agrupado por sección, para que el aprobador lo revise. Sin versión publicada, dice «Primera versión: no hay nada que comparar». Nunca da errores |
| `CJ12` | Competencia: al menos una modalidad activa (motivo `NO_ACTIVE`); `CONVENIO_DEPTO` y `PARTICIPACION_20` son excluyentes (`EXCLUSIVE`); `UEDF_INTERNACION` exige zona de frontera (`REQUIRES_BORDER_ZONE`); `CONVENIO_DEPTO` exige número, fecha de inicio y fecha de fin del convenio (`AGREEMENT_INCOMPLETE`), y la de fin no puede ser anterior a la de inicio (v0.6, motivo `AGREEMENT_DATES_INVERTED`; H2‑20 de la feature 008); `ADMINISTRACION_DIRECTA` solo para una jurisdicción `DEPARTAMENTO` o `DISTRITO_CAPITAL` (motivo `DIRECT_ADMINISTRATION_TYPE`) y excluyente con `CONVENIO_DEPTO` y `PARTICIPACION_20` (`EXCLUSIVE`); con `UEDF_INTERNACION` es válida |
| `CJ13` | Calendario: `inicio_pago ≤ limite_descuento ≤ limite_sin_intereses`; un límite posterior al 31‑dic de la vigencia genera advertencia. Las fechas son obligatorias solo si alguna modalidad activa liquida |
| `CJ14` | Vehículos nuevos: un plazo por días exige el número de días; una fecha fija exige la fecha; los días de descuento no pueden superar los días del plazo sin intereses |
| `CJ15` | Intereses de mora. Se aplica a **toda publicación nueva**, sin importar la `esquema_version` que declare, para que nadie se salte las reglas de mora declarando `"1.0"`. Excepción: volver a validar una configuración 1.0 ya publicada se hace con las reglas de cuando se publicó; al publicar se guardan la versión del validador y la del esquema (§8, punto 9). Si alguna modalidad activa liquida (`liquida: true`: A, B o `ADMINISTRACION_DIRECTA`), la falta de `cartera.intereses_mora` es un error; su `base` incluye `TAX` y no incluye `INTEREST` (sin anatocismo, MO‑01 y MO‑03); `sobre_sanciones` es coherente con `base` (con `true`, `base` incluye `PENALTY`; con `false`, no la incluye); `bloquear_si_falta_tasa` es `true`; con cualquier método de `redondeo_causacion` salvo `SIN_REDONDEO`, el `multiplo` es mayor que 0; y `inicio` coincide con `calendario.inicio_mora` |
| `CJ16` | Sanciones, prescripción y formato bancario. Se aplica a las mismas publicaciones que CJ15 (con la misma excepción). Si alguna modalidad activa liquida, la falta de `cartera.sanciones` o de `cartera.prescripcion` es un error. Cada sanción con `activo: true` tiene `norma` y al menos una clave `tarifa_*` (si no, es un error); `sistema_determinacion` en `PENDIENTE` es un **error** (no se lee como «no declara»); una regla con `aplica_si: SISTEMA_DECLARACION` no puede estar activa si `sistema_determinacion` no es `DECLARACION` (CA‑5.08); `sancion_minima_uvt > 0` exige `uvt.valor`; `requiere_acto_en_firme` es `true`; `prescripcion.declaracion` es `SOLO_POR_ACTO_ADMINISTRATIVO` (PS‑01); `anios > 0`; `semaforo_dias.rojo < semaforo_dias.amarillo`; `antiguedad.rangos_dias` crece sin repetirse. Si `recaudo.canales` incluye `BANCO_CONVENIO`, `recaudo.archivo_banco` tiene la clave `formato_preferido` o `formato`. Los `codigo` de `recaudo.bancos[]` son únicos y cada `banco` de `formato_por_banco` coincide con un `codigo` de `recaudo.bancos[]`. Solo dos casos dan **advertencia**, no error: (a) `prescripcion.competente` en `PENDIENTE` (solo hace falta para firmar el acto, opción 5.4.4 del Doc. 05; no cuenta para CJ02), que es la misma advertencia de ese valor `PENDIENTE` y lleva los códigos CJ02 y CJ16; (b) una configuración con `recaudo.archivo_banco.formato` y también `formato_preferido` (vale `formato_preferido`; Doc. 04 §12.2) |
| `CJ17` | **Nueva (v0.6).** Identidad con la administración y la vigencia: `jurisdiccion.codigo_dane` y `jurisdiccion.tipo` coinciden con la entidad territorial de la administración del usuario; `vigencia.anio` es el año de la vigencia elegida; `vigencia.inicio` y `vigencia.fin` son las fechas de esa vigencia; y `vigencia.version_config` es el número de la versión que le toca (§5.3). Cada valor que no coincide es un error en su ruta. Así, una configuración con el DANE de una administración no se puede cargar en otra |
| `CJ18` | **Nueva (v0.6).** Fechas reales, solo en los campos que el esquema de la versión declarada define como fecha. Una fecha `AAAA-MM-DD` con la forma correcta que no existe en el calendario (por ejemplo, `2026-02-30`) es un error (motivo `INVALID_DATE`). Una fecha anual `MM-DD` (por ejemplo, `causacion.general: "01-01"`) debe existir en algún año: `04-31` o `02-30` son un error (motivo `INVALID_DATE`), y `02-29` se acepta con una advertencia (motivo `LEAP_DAY`), porque solo existe en los años bisiestos (H2‑19 de la feature 008) |

### 5.5 Precedencia y multijurisdicción

- **Cada configuración es completa** (v0.6; decisión 21 de la feature 008): la versión publicada de una jurisdicción y vigencia no se combina con otra ni con la plantilla, y el motor lee solo esa. Hasta la v0.5 este punto decía que las reglas se resolvían por «jurisdicción → nacional»; si alguna vez hace falta combinar reglas, es una pregunta abierta (§8, punto 10).
- Un municipio que solo recibe la participación del 20 % no liquida; su configuración se limita a `distribucion_recaudo` y a los datos de identificación, con las secciones mínimas del esquema, y puede quedar *Validada* sin las secciones de liquidación (CJ02).
- El checklist de preparación de vigencia (Doc. 01 §6.1) agrega el ítem **"Configuración de jurisdicción publicada"**, que es obligatorio para habilitar la liquidación: se cumple cuando la vigencia tiene una versión *Publicada*.

### 5.6 Modelo de datos

Tabla `jurisdiction.jurisdiction_config`, en el esquema propio `jurisdiction` (v0.6; ERD 2.5, donde está el detalle). Reemplaza a `core.jurisdiction_config` de la v0.5, que nunca se migró: conserva el nombre y cambia de esquema. Una fila por carga («versión»):

- **Identidad:** `id`, `administration_id`, `fiscal_year` (con FK a la vigencia de la administración) y `version_number`.
- **El archivo:** `file_sha256`, calculado al recibirlo; `original_file`, los bytes tal como llegaron, de hasta 1 MiB y solo texto UTF‑8 que el cargador seguro aceptó (excepción temporal del ADR 0036, de la feature 008, que reemplaza a `source_storage_key` hasta la feature de la opción 1.3 o antes de producción, lo que llegue primero); y `content` (JSONB), el contenido leído, con los decimales exactos.
- **La validación:** `schema_version`, `validator_version`, `validation_result` (hallazgos, lista de revisión y comparación CJ11), `validation_digest` (identifica el resultado) y `compared_with_id` (la versión publicada contra la que se comparó).
- **El ciclo de vida:** `status` (§5.3) y quién y cuándo cargó, aprobó (con sus marcas y el resultado que revisó), rechazó o anuló (con su motivo), publicó y la reemplazó (`superseded_by`).

Restricciones: una sola versión *Publicada* y una sola en curso por administración y vigencia (índices únicos parciales); el número de versión, único entre las *Publicadas* y *Reemplazadas*; quien aprueba, rechaza o publica es distinto de quien cargó, y solo quien cargó anula (`CHECK`); RLS por administración; y, desde que se guarda, el archivo, su contenido, su resultado y sus datos de carga no cambian.

Cada liquidación guarda `jurisdiction_config_id` en su traza de cálculo, de modo que pueda reproducirse con la versión exacta de la configuración.

---

## 6. Nueva opción 1.6.7 — Reporte mensual SIBGA (art. 11)

| Aspecto | Definición |
|---|---|
| Universo | Vehículos del mes con homologación `SIMILAR`, base por factura o declaración (`INVOICE` / `IMPORT_DECLARATION`), `CILINDRAJE_APROXIMADO`, `GENERICA_MARCA_ANIO_BASE` o con algún ajuste de base |
| Filtros | Mes/año, método, tabla, clase, marca, estado del envío |
| Columnas | Placa, tipo, clase, marca, línea, cilindraje/kW, capacidad, año modelo, base asignada, método, CTR similar usado, soportes adjuntos |
| Salida | Excel con el estándar del Doc. 01 §7.1 y un paquete ZIP con los soportes (licencia, factura, comprobante de pago) |
| Control | Estado del envío (`GENERADO`, `ENVIADO`, `CONFIRMADO`), fecha y usuario; alerta si el mes vence sin envío |

---

## 7. Cambios aplicados a otros documentos

| Documento | Sección | Cambio |
|---|---|---|
| 01 | §3 Menú | Se agregan 1.5.9 Configuración de jurisdicción y 1.6.7 Reporte mensual SIBGA |
| 01 | §6.1 Checklist | Nuevo ítem obligatorio: configuración de jurisdicción publicada |
| 01 | §6.3 Asistente de carga | Acepta XLSX de forma nativa; el multiplicador sale de la configuración (1000); llave CTR; el layout real se remite a este documento |
| 01 | §6.5 Validaciones | Remite a las reglas F009–F011 y R014–R018 y al ajuste de R009 de este documento |
| 02 | §A.3 Homologación | Remite a la cascada de 8 niveles de este documento (§4) |
| 02 | §B.6 Base gravable | Se agregan antiguos/clásicos (50 % del valor 2001), San Andrés (45 %) y autoliquidación voluntaria superior |
| 02 | §0 y §12 | Los parámetros se leen del archivo de configuración; pendientes actualizados |

**Versión 0.5** (feature 005, que lleva al repositorio el recaudo con bancos y la cartera):

| Documento | Sección | Cambio |
|---|---|---|
| 04 | Encabezado, §4.1, §4.2, §5.1, §5.2, §6.2, §8.2, §11, §12 (nuevo), §13, §14 y §15 | Versión 0.2: bancos con convenio, archivo bancario (Asobancaria 2001 y CSV canónico v1), reporte del 20 % (CSV de participación v1), imputación «más antigua primero» aprobada por el equipo, CA‑4.18, notas de PSE, §11 alineado con el ERD 2.2 (`ledger.movement_type` y vista normal de saldos), clave de pago duplicado (§4.2), `cuenta_recaudo` enmascarado y Asobancaria por verificar, pendientes con su estado y remisión al Doc. 05 |
| Anexos | `Formatos_Intercambio_Recaudo.xlsx` (nuevo) | Layouts del CSV canónico v1 y del CSV de participación v1 que cita el Doc. 04 §12.2 y §12.4 |
| 05 | §14 | Registra los cambios que la feature 005 aplica a otros documentos, entre ellos los de este documento |

**Versión 0.6** (feature 008, que lleva al repositorio la opción 1.5.9):

| Documento | Sección | Cambio |
|---|---|---|
| 01 | Encabezado (versión 0.7), §2, §3, §4, §6.1, §6.7, §8, §11 y §13 | Códigos `CG-01` a `CG-06` del motor de ingesta y cómo se cumplen en la 1.5.9 los principios 2, 4 y 8; la 1.5.9 en `jurisdiction.jurisdiction_config`; sus filas en la matriz de acciones y sus permisos de acción (§4.2); el punto 9 de la lista de preparación lee la versión *Publicada*; las opciones 1.5.5 a 1.5.8 solo muestran lo publicado, TR‑03 depende de las normas que registre la 1.3 y TR‑04 («Copiar desde vigencia anterior») deja de aplicar; los eventos de auditoría de la 1.5.9; el pendiente 8 para la 1.5.9 |
| 05 | Encabezado (versión 0.3), §5.1, §10 y §14 | Las sanciones se leen de la configuración publicada, la opción 1.5.8 solo las muestra y `tax.penalty_rule` la llena la feature que la cree; el encabezado cita el ERD 2.5 |
| ERD | Encabezado, esquema `jurisdiction`, relaciones de `ledger`, notas de `tax`, `documents` y `ledger`, esquemas técnicos (las matrices de permisos del Doc. 01) y checklist previo a Flyway (versión 2.5) | Esquema `jurisdiction` con `jurisdiction.jurisdiction_config`, que reemplaza a `core.jurisdiction_config`; FK de `ledger.tax_obligation`; las tablas que se llenarán desde lo publicado; autorización de migrar la tabla con el checklist abierto (H2‑1); 81 tablas en 10 esquemas funcionales |
| `AGENTS.md` | §3.1, §5.2 y §5.3 | ERD 2.5 con 81 tablas en 10 esquemas funcionales, Doc. 05 v0.3 y el registro del §7 de este documento; `ADMINISTRACION_DIRECTA` solo para departamentos y distritos capitales; la ruta `base_gravable.catalogo_ministerio.multiplicador_tablas`; el resumen del validador, CJ01 a CJ18, con CJ05 contra la `tarifa_maxima`; los prefijos `CG` y `CJC` |

No cambian los anexos YAML: su comentario del ciclo de vida (`CARGADO` → `CARGADA`…) y la referencia al «administrador del sistema» se corrigen en su propio proceso, con la feature del validador de los anexos, porque cambian su SHA‑256 y el resultado de §9.2. Tampoco cambia el Doc. 04. El Doc. 02 no cambia de regla: su LQ‑E03 («Revisar 1.5.5») sigue valiendo para consultar la tarifa publicada, pero la corrección de una tarifa es una versión nueva de la configuración en la 1.5.9; su redacción se ajusta en la próxima versión del Doc. 02. La constitución (`spec/constitution/tech-stack.md` y `roadmap.md`) cita todavía el validador CJ01–CJ16: la ajusta el orquestador de la feature 008.

---

## 8. Pendientes por confirmar

1. ~~Jurisdicción concreta~~ **Definida: Ipiales (§9)**, con la competencia parametrizable (§9.5).
2. Tratamiento de los **modelos 2026 usados** que no tienen columna en las tablas (§3.4).
3. Las 6 parejas de referencias duplicadas (R014): ¿se consulta al Ministerio/SIBGA o se dejan para revisión caso a caso?
4. **Orden de acumulación de ajustes** (p. ej. blindado + internación temporal).
5. Criterio de sujeción de las **motos eléctricas** sin cilindraje (la exclusión por 125 cc no aplica directamente).
6. Redacción vigente del art. 141 (motocarros, maquinaria) y del tratamiento de los vehículos **oficiales**.
7. Fecha exacta y texto del **Decreto 1457 de 2025** para registrar la norma de rangos con su soporte PDF.
8. Pendientes del recaudo con bancos (Doc. 04 §14) y de la cartera (Doc. 05 §11).
9. ~~Versión del validador que se guarda al publicar una configuración~~ **Resuelto en la v0.6** (feature 008, decisión 17): versión `MAYOR.MENOR.PARCHE` del conjunto de reglas CJ, guardada en cada validación y en cada publicación junto con `schema_version` (§5.4 y §5.6). La acción de volver a validar con las reglas de cuando se publicó la trae la feature que publique la segunda versión del validador.
10. **Precedencia entre configuraciones** (v0.6; decisión 21 de la feature 008): hoy cada configuración es completa y no se combina con otra (§5.5). ¿Hace falta que una jurisdicción herede reglas de otra (por ejemplo, un municipio de su departamento, o una regla nacional), y con qué orden?
11. **Llenado de las tablas desde lo publicado y versión mayor del validador** (v0.6; feature 008): si las tablas que se llenan desde la configuración publicada (§5.2) se llenan por versión, con la clave `jurisdiction_config_id` (también las *Reemplazadas* que alguna liquidación use), o solo con la *Publicada* de cada vigencia, lo decide la primera feature que cree una de esas tablas; la recomendación es por versión. Y cuándo sube el número mayor de la versión del validador (§5.4) lo decide la feature que publique la segunda versión del validador.
12. **Datos de la sección `jurisdiccion` y las tablas de `core`** (v0.6; feature 008): el DANE y el tipo se validan contra la entidad territorial de la administración (CJ17). Los demás datos de la sección (NIT, departamento padre, zona de frontera) también existen, o existirán, en `core.territorial_entity` y `core.tax_administration`. ¿Llena la configuración publicada esos datos en `core`, o `core` es la fuente y CJ17 debe compararlos también? Mientras se decide, CJ12 usa la `zona_frontera` del archivo.

---

## 9. Primera configuración real: Municipio de Ipiales (Nariño) — vigencia 2026

**Archivo:** `config_jurisdiccion_52356_2026.yaml` (generado a partir de la plantilla).

### 9.1 Parámetros definidos por el equipo

| Parámetro | Valor | Sección del archivo |
|---|---|---|
| Jurisdicción | Municipio de Ipiales, Nariño | `jurisdiccion` (tipo `MUNICIPIO`, departamento padre DANE 52) |
| Código DANE | 52356 (municipio) · 52356000 (cabecera, código de 8 dígitos) | `jurisdiccion.codigo_dane`, `codigo_divipola_8` |
| Calendario de pago | Inicio 1‑ene‑2026; límite sin multas ni intereses 30‑abr‑2026 (parametrizable, §9.6); mora desde el día siguiente | `calendario.grupos[TODOS]` |
| Descuento por pronto pago | 10 % del impuesto neto ya redondeado, por pagos hasta el 30‑abr | `calendario.descuento_pronto_pago` |
| Redondeo | Al múltiplo de $1.000 más cercano, sobre el impuesto neto y sobre el valor con descuento; un $500 exacto sube | `redondeo` |
| Ajuste San Andrés | Retirado (solo aplica a DANE 88) | `base_gravable.ajustes` |

### 9.2 Resultado del validador (CJ01–CJ18)

Evaluado **a mano**, regla por regla, mientras no exista el validador (opción 1.5.9, que lo confirmará con código). La v0.6 agrega CJ17 y CJ18, CJ09 y CJ10 *no evaluables* y la marca de la `tarifa_maxima` (§5.4), sin cambiar los anexos ni sus SHA‑256. Se evaluó sobre los dos anexos tal como los aprobó la persona que dirige el trabajo en la feature 005 (2026-11-09), que son los que están en `docs/funcional/anexos/`. El resultado vale solo para el contenido con estos SHA‑256 (calculados sobre el contenido guardado en Git, con fin de línea LF) y se rehace si cambia:

| Archivo | SHA‑256 |
|---|---|
| `config_jurisdiccion_52356_2026.yaml` | `e038e12a30223ce8944cb2220869b6dc52914c6a8cc90a93c273ec869680c872` |
| `config_jurisdiccion_plantilla_2026.yaml` | `4a0eb524449ff45813e01fcd58574ea06572c29be827423f0ebc0cd37132662e` |

- **Errores: 0.** La configuración se puede aprobar (CA‑5.13), con CJ02 evaluada sobre el `estado` de cada regla (véanse las interpretaciones al final): leída valor por valor, `jurisdiccion.administracion.nit` en `PENDIENTE` daría un error. CJ01 la confirma la prueba de esquema del backend; las demás reglas se evaluaron a mano.
- **Advertencias (17):** son los 17 valores en `PENDIENTE` que no son el `estado` de una regla obligatoria; no bloquean la publicación, el aprobador los ve y el equipo los diligencia (CJ02 se evaluó sobre el `estado`; véanse las interpretaciones al final):
  - los 6 de antes: el NIT de la administración, el número y el estado del acto que fija el calendario, el descuento y el redondeo, el criterio de sujeción de motos eléctricas, la tarifa de servicio público (solo si se grava) y el beneficio de ejemplo inactivo;
  - 6 de `recaudo`: `cuenta_recaudo_ref` de los cuatro bancos, el estado de `archivo_banco` y el de `reporte_participacion_20`;
  - 5 de `cartera`: `sanciones.estatuto_territorial`, `prescripcion.competente` (la advertencia de CJ16), y `cartera_historica.vigencias_desde`, `fecha_corte_migracion` y su estado.
- **Reglas `POR_CONFIRMAR` (19):** el aprobador debe marcarlas como revisadas.
  - Las 10 de antes:
    - las normas `DEC_MH_RANGOS_2026`, `ESTATUTO_TERRITORIAL` y `ORDENANZA_NARINO_028_2010`;
    - `sujecion.servicio_publico`, `sujecion` y `categorias`;
    - la tarifa `MOTO`, `conservacion_tarifa`, `causacion.proporcionalidad_nuevos` y `recaudo`.
  - Las 9 nuevas:
    - las normas `ET_ART_641` y `ET_ART_644`;
    - de `cartera`: `intereses_mora`, `sanciones`, `sanciones.uvt`, las dos reglas de sanción (`EXTEMPORANEIDAD_DECLARACION` y `CORRECCION_DECLARACION`), `prescripcion` y `antiguedad`.
  - La UVT, la fórmula y las tasas de los intereses y el cómputo del término de prescripción son pendientes de jurídica o de Hacienda (Doc. 05 §11).
- **Lista de revisión (20, v0.6):** las 19 reglas `POR_CONFIRMAR` y la `tarifa_maxima` de `ELECTRICO` (CJ05), que el aprobador también marca.
- **No evaluables (2, v0.6):** CJ09 y CJ10, porque la vigencia no tiene catálogo de avalúos publicado.
- **Pruebas *golden* (v0.6):** el conjunto exacto de hallazgos de los dos anexos (clase, códigos y ruta de cada uno), contrastado con esta sección, está en «Pruebas *golden*» de `spec/features/008-configuracion-jurisdiccion/plan.md`, aprobado en la H2 de la feature 008 (H2‑7). Es la prueba *golden* del validador (CA‑5.13): la que compara el conjunto completo, no solo los conteos, con las copias de los anexos en el backend para la vigencia 2026 de una administración con DANE 52356, tipo `MUNICIPIO` y sin versión publicada.

| Regla | Resultado en Ipiales | Qué se comprobó |
|---|---|---|
| `CJ01` | Lo confirma la prueba de esquema | A mano: `esquema_version` es `"1.1"` y las claves nuevas son las de §5.2. La validación contra el esquema 1.1 la hace el backend sobre copias idénticas de los anexos |
| `CJ02` | ✅ | Como A liquida, rigen todas las reglas obligatorias: `jurisdiccion`, `calendario` y `redondeo` (`VIGENTE`); las tarifas de las categorías usadas (`PARTICULAR` y `ELECTRICO` `VIGENTE`, `MOTO` `POR_CONFIRMAR`); `cartera.intereses_mora` y `cartera.prescripcion` (`POR_CONFIRMAR`). Ninguna en `PENDIENTE`. No cuentan `prescripcion.competente`, la tarifa `PUBLICO` (no se usa: `servicio_publico.gravado: false`), `cartera_historica` ni los `PENDIENTE` de `recaudo`, que no son reglas obligatorias. El único campo numérico de `cartera` en `PENDIENTE` es `cartera_historica.vigencias_desde` (regla en `PENDIENTE`) |
| `CJ03` | ✅ | Las 11 normas que se citan existen entre las 12 de `normas` |
| `CJ04` | ✅ | `PARTICULAR`: tres rangos continuos (hasta $57.349.000, hasta $129.032.000 y abierto); `MOTO` y `ELECTRICO`: un rango abierto. `PUBLICO` no tiene rangos (advertencia, no se usa) |
| `CJ05` | ✅ | `ELECTRICO`: tarifa 0.01 (1,0 %) ≤ `tarifa_maxima` 0.01. La `tarifa_maxima` entra en la lista de revisión (v0.6) |
| `CJ06` | ✅ | A (liquida): 100 %; B (inactiva): 80 % + 20 % = 100 %. C no liquida: su 20 % es la participación que recibe y no se reparte |
| `CJ07` | — | Reemplazada por CJ13 |
| `CJ08` | ✅ | Sin ajuste `SAN_ANDRES` (el DANE es 52356) |
| `CJ09` | No evaluable (v0.6) | Sin catálogo publicado. A mano, `multiplicador_tablas: 1000` coincide con las tablas 2026, que vienen en miles de pesos (§3.1); lo comprueba la feature del catálogo (F009) |
| `CJ10` | No evaluable (v0.6) | Sin catálogo publicado. A mano, `vigencia.anio: 2026` coincide con el catálogo 2026; lo comprueba la feature del catálogo |
| `CJ11` | — | Primera versión: no hay versión publicada con la que comparar |
| `CJ12` | ✅ | A + C (válida); B inactiva, así que no exige convenio; A con `zona_frontera: true`; sin `ADMINISTRACION_DIRECTA` |
| `CJ13` | ✅ | 1‑ene‑2026 ≤ 30‑abr‑2026 ≤ 30‑abr‑2026, dentro de la vigencia: sin advertencia |
| `CJ14` | ✅ | Plazo `FIN_DE_VIGENCIA` (no pide días ni fecha) y descuento `NO_APLICA` |
| `CJ15` | ✅ | A liquida, y existe `cartera.intereses_mora`; `base: [TAX]`; `sobre_sanciones: false` y `base` sin `PENALTY`; `bloquear_si_falta_tasa: true`; `redondeo_causacion` `MULTIPLO_MAS_CERCANO` con múltiplo 1.000; `inicio` es `DIA_SIGUIENTE_A_LIMITE_SIN_INTERESES`, igual a `calendario.inicio_mora` |
| `CJ16` | ✅ con una advertencia | Existen `cartera.sanciones` y `cartera.prescripcion`; `sistema_determinacion: LIQUIDACION_FACTURA`; las dos reglas de sanción están inactivas, así que ninguna exige norma y tarifa `tarifa_*` ni choca con `SISTEMA_DECLARACION`; `sancion_minima_uvt: 10` con `uvt.valor` presente; `requiere_acto_en_firme: true`; `declaracion: SOLO_POR_ACTO_ADMINISTRATIVO`; `anios: 5`; `semaforo_dias` 180 < 365; `rangos_dias` crece sin repetirse; sin `archivo_banco.formato`; `BANCO_CONVENIO` está en `canales` y hay `formato_preferido`; los cuatro códigos de `recaudo.bancos[]` son únicos y `formato_por_banco` está vacía. Advertencia: `prescripcion.competente: PENDIENTE` |
| `CJ17` | ✅ (v0.6) | Para una administración con DANE 52356 y tipo `MUNICIPIO` y su vigencia 2026 sin versión publicada: `codigo_dane: 52356`, `tipo: MUNICIPIO`, `anio: 2026`, del 1‑ene‑2026 al 31‑dic‑2026, y `version_config: 1`, la que le toca |
| `CJ18` | ✅ (v0.6) | Todas las fechas existen, también las anuales `MM-DD`, y ninguna es `02-29` |

La plantilla no se publica: cada jurisdicción la diligencia. Con los `PENDIENTE` que trae no pasa CJ02 ni CJ12, y tampoco CJ16 mientras `sistema_determinacion` siga en `PENDIENTE`, ni CJ17 (v0.6: su DANE está en `PENDIENTE` y, para la administración de prueba de tipo `MUNICIPIO`, su tipo `DEPARTAMENTO` no coincide); CJ08 es *no evaluable* por ese DANE (enmienda 1 de la feature 008). Es lo esperado.

**Interpretaciones aplicadas** al evaluar, que hasta la v0.5 el texto de las reglas no decía. La de CJ02 la confirmó la persona el 2026-11-10; las de CJ04 y CJ06, el responsable funcional en la H1 de la feature 008 (decisión 12, 2026-11-16), y desde la v0.6 están en el texto de las reglas (§5.4):

- CJ02 se evalúa sobre el `estado` de cada regla obligatoria, y no sobre cada valor que contiene (salvo la cláusula de los campos numéricos de `cartera`). Por eso `jurisdiccion.administracion.nit` y `prescripcion.competente`, que están en `PENDIENTE` dentro de una regla que no lo está, cuentan como advertencias.
- CJ04 se evalúa sobre las categorías que se usan: la tarifa `PUBLICO` no se usa y no tiene rangos.
- CJ06 se evalúa sobre cada modalidad que liquida, esté activa o no: el 20 % de la modalidad C es una participación que se recibe y no se reparte.

### 9.3 Liquidaciones de prueba con la configuración de Ipiales

Calculadas con el motor de reglas a partir del archivo de configuración. Vigencia 2026, tarifas nacionales, multiplicador 1000.

> Con las modalidades iniciales (A + C, §9.5), el municipio **liquida solo la fila del vehículo internado**. Las demás filas muestran el cálculo que aplicaría si se activa el convenio con Nariño (B).

| Caso | Base gravable | Tarifa | Meses | Impuesto bruto | Neto redondeado | Descuento efectivo¹ | A pagar hasta el 30‑abr |
|---|---:|---:|---:|---:|---:|---:|---:|
| Automóvil, valor de tabla 21.600 | $21.600.000 | 1,5 % | 12 | $324.000,00 | $324.000 | $32.000 | **$292.000** |
| Camioneta, valor de tabla 80.460 | $80.460.000 | 2,5 % | 12 | $2.011.500,00 | $2.012.000 | $201.000 | **$1.811.000** |
| Camioneta blindada, valor de tabla 120.000 (+10 %) | $132.000.000 | 3,5 % | 12 | $4.620.000,00 | $4.620.000 | $462.000 | **$4.158.000** |
| Internado temporalmente, valor de tabla 45.640 (50 %) | $22.820.000 | 1,5 % | 12 | $342.300,00 | $342.000 | $34.000 | **$308.000** |
| Moto de más de 125 cc, valor de tabla 6.590 | $6.590.000 | 1,5 % | 12 | $98.850,00 | $99.000 | $10.000 | **$89.000** |
| Eléctrico, valor de tabla 83.330 | $83.330.000 | 1,0 % | 12 | $833.300,00 | $833.000 | $83.000 | **$750.000** |
| Nuevo, factura sin IVA de $100.000.000, causación 15‑ago | $100.000.000 | 2,5 % | 5 | $1.041.666,67 | $1.042.000 | — (sin descuento, §9.7) | $1.042.000 hasta el 31‑dic‑2026 |

¹ Se calcula el 10 % del neto, se redondea el valor a pagar al $1.000 más cercano, y el descuento efectivo es la diferencia (p. ej. $342.000 − $308.000 = $34.000). Así queda registrado en la cuenta corriente (Doc. 04 §4.3).

### 9.4 Puntos resueltos y pendientes

| Punto | Estado |
|---|---|
| Qué vehículos liquida el municipio | **Resuelto:** parametrizable en la configuración de jurisdicción, con control de exclusión (§9.5). Desde la v0.6, las modalidades las declara el archivo que carga `CARGADOR_TABLAS` y las revisa quien aprueba; el administrador del sistema no las activa por fuera de la opción 1.5.9 |
| Fecha máxima de pago sin multas ni intereses | **Resuelto:** parámetro propio, separado del límite del descuento (§9.6) |
| Plazo de los vehículos nuevos | **Resuelto:** la ley no fija plazo; queda como parámetro administrativo, con valor inicial al fin de la vigencia (§9.7) |
| Acto administrativo que soporta el calendario, el descuento y el redondeo, y NIT | Pendiente |

### 9.5 Competencia parametrizable (`competencia.modalidades`)

La configuración de jurisdicción activa una o varias modalidades con `activa: true/false`. Desde la v0.6 (decisión 2 de la feature 008), las modalidades solo cambian con una versión nueva de la configuración, por el flujo de la opción 1.5.9 (§5.3): las declara el archivo que carga `CARGADOR_TABLAS` y las revisa quien lo aprueba (`JURIDICO` o `APROBADOR_TABLAS`). El administrador del sistema no las activa por fuera de ese flujo. El sistema **deriva** de lo activado en la versión publicada el universo de vehículos que entra a homologación y liquidación, y la distribución del recaudo.

| Modalidad | Qué hace el municipio | Universo | ¿Liquida? | Distribución |
|---|---|---|:-:|---|
| **A** `UEDF_INTERNACION` | Liquida solo los vehículos internados temporalmente | Internados temporalmente (base 50 %, Res. 2026 art. 7) | Sí | 100 % municipio (Ley 633/2000 art. 85) |
| **B** `CONVENIO_DEPTO` | Liquida también los matriculados, por convenio con Nariño | Matriculados en Ipiales | Sí | 80 % giro a Nariño · 20 % al municipio de la **dirección declarada** (Ipiales lo retiene; si es otro municipio, se le gira) |
| **C** `PARTICIPACION_20` | No liquida; solo controla su 20 % | Declaraciones con **dirección en Ipiales**, sin importar dónde esté matriculado el vehículo (DUR 1625/2016 art. 2.2.4.5) | No | 20 % recibido; se concilia contra los reportes de recaudo |

**Control de exclusión (CJ12):**

| Combinación | Resultado | Motivo |
|---|---|---|
| A · B · C (solas) | ✅ Válidas | — |
| A + B | ✅ Válida | Liquida internados y matriculados (B exige número y fechas del convenio) |
| A + C | ✅ Válida — **valor inicial de Ipiales** | Liquida internados y controla el 20 % de las declaraciones con dirección en Ipiales |
| B + C | ❌ Bloqueada | Excluyentes: con convenio el municipio ya recauda y retiene su 20 %; sin convenio solo lo controla |
| A + B + C | ❌ Bloqueada | Contiene B + C |
| Ninguna | ❌ Bloqueada | La administración no tendría función |

Otros controles: A exige `zona_frontera: true`. B exige número, fecha de inicio y fecha de fin del convenio, con la de fin no anterior a la de inicio (v0.6), y la liquidación de matriculados se bloquea fuera de esas fechas. La plantilla incluye una cuarta modalidad, `ADMINISTRACION_DIRECTA`, solo para una jurisdicción `DEPARTAMENTO` o `DISTRITO_CAPITAL` (v0.6; decisión 15 de la feature 008): no aplica a municipios ni a los demás distritos, y excluye B y C.

Se probaron las 15 variantes (combinaciones válidas e inválidas, convenio incompleto, sin zona de frontera, fechas invertidas, plazos incompletos), y el validador respondió como se esperaba en todas. Las «fechas invertidas» del convenio (la de fin anterior a la de inicio) son un error de CJ12 desde la v0.6 (H2‑20 de la feature 008); las del calendario las cubre CJ13.

**Efecto en el menú:** con C activa se habilita una opción nueva en el módulo de cuenta corriente, **"Control de participación 20 %"**: carga del reporte periódico del departamento, cálculo del 20 % esperado, cruce contra los giros recibidos y reporte de diferencias. Con B activa, el módulo de distribución genera el giro mensual del 80 % a Nariño.

### 9.6 Fecha máxima de pago sin multas ni intereses

`calendario.grupos[].fecha_limite_pago_sin_intereses` es un parámetro independiente del límite del descuento:

| Fecha | Valor inicial Ipiales 2026 | Efecto |
|---|---|---|
| `fecha_inicio_pago` | 1‑ene‑2026 | Desde cuándo se reciben pagos |
| `fecha_limite_descuento` | 30‑abr‑2026 | Último día con descuento del 10 % |
| `fecha_limite_pago_sin_intereses` | 30‑abr‑2026 (se puede mover, p. ej. al 30‑dic, con una versión nueva de la configuración; §5.3) | Se registra como `due_date` de la obligación; la mora y las sanciones corren desde el día siguiente |

Regla CJ13: inicio ≤ descuento ≤ sin intereses. Si el límite sin intereses pasa del 31‑dic de la vigencia, el validador da una advertencia (no un error), para que el aprobador lo confirme.

### 9.7 Vehículos nuevos (`calendario.vehiculos_nuevos`)

La ley no fija un plazo de pago para el vehículo que se matricula durante el año, así que queda como parámetro administrativo:

| Parámetro | Opciones | Valor inicial |
|---|---|---|
| `causacion_hasta_limite_general` | Si la causación es anterior o igual al límite sin intereses general, aplican las fechas generales | `USAR_FECHAS_GENERALES` |
| `plazo_pago_sin_intereses.modo` | `FIN_DE_VIGENCIA` · `DIAS_DESDE_CAUSACION` (con `dias`) · `FECHA_FIJA` (con `fecha`) | `FIN_DE_VIGENCIA` (31‑dic) |
| `descuento.modo` | `NO_APLICA` · `DIAS_DESDE_CAUSACION` (con `dias`) | `NO_APLICA` |

Resultado con los valores iniciales:

| Fecha de causación (solicitud de matrícula) | Descuento hasta | Sin intereses hasta | Mora desde |
|---|---|---|---|
| 10‑mar‑2026 | 30‑abr‑2026 | 30‑abr‑2026 | 1‑may‑2026 |
| 15‑ago‑2026 | No aplica | 31‑dic‑2026 | 1‑ene‑2027 |
| 20‑dic‑2026 | No aplica | 31‑dic‑2026 | 1‑ene‑2027 |

> El valor inicial `FIN_DE_VIGENCIA` evita que un vehículo matriculado después del 30‑abr nazca en mora. Si la administración prefiere un plazo como "30 días desde la matrícula", basta con cambiar el modo y los días.

---

**Fuentes:**
- Resolución MinTransporte 20253040048935 del 26‑nov‑2025 y tablas 1 a 9 (archivos entregados por el equipo)
- [Rangos 2026 — Decreto 1457 de 2025 (Actualícese)](https://actualicese.com/impuesto-de-vehiculos-automotores-para-2026/)
- [Ley 1964 de 2019, art. 3 (SISJUR Bogotá)](https://www.alcaldiabogota.gov.co/sisjur/normas/Norma1.jsp?i=85510)
- [Ley 1964 de 2019 (MinAmbiente, PDF)](https://www.minambiente.gov.co/wp-content/uploads/2021/06/ley-1964-2019.pdf)
- [Concepto sobre distribución art. 150 Ley 488 (Actualícese)](https://cdn.actualicese.com/normatividad/2017/Conceptos/C001368-17.pdf)
- [Motos ≤125 cc no gravadas — concepto MinTransporte (El Carro Colombiano)](https://www.elcarrocolombiano.com/dos-ruedas/motos-de-bajo-cilindraje-exentas-de-impuesto-vehicular-esto-dice-el-ministerio-de-transporte/)
- [Vehículos oficiales no gravados — Consejo de Estado](https://www.consejodeestado.gov.co/documentos/boletines/218/05001-23-33-000-2013-01147-01.pdf)
- [Ley 633/2000 art. 85 — impuesto de internados a favor de la UEDF (concepto, Ámbito Jurídico)](https://www.ambitojuridico.com/sites/default/files/BancoMedios/Archivos/cpto-26897-17.pdf)
- [Decreto 2229 de 2017 — internación temporal en UEDF (Función Pública)](https://www.funcionpublica.gov.co/eva/gestornormativo/norma_pdf.php?i=85053)
- [Procedimiento de liquidación de internación de vehículos — Gobernación de Nariño](https://mipg.narino.gov.co/wp-content/uploads/2024/05/GFRA-P-152-PROCEDIMIENTO-DE-LIQUIDACION-PARA-LA-INTERNACION-DE-VEHICULOS-EN-EL-DEPARTAMENTO-DE-NARINO.pdf)
- [Calendario 2025 de Nariño: descuento hasta 30‑abr (Diario del Sur)](https://www.diariodelsur.com.co/?p=311118)
- [Acuerdo 028 de 2024 — modifica Estatuto de Rentas de Ipiales (CETA)](https://www.ceta.org.co/html/archivos/CETAEnlaces/Ipiales-Narino/ACUERDO%20028%20DE%202024.pdf)
