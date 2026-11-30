# Módulo 1 — Menú del sistema y cargue anual de tablas base de liquidación

> **Proyecto:** Liquidación del impuesto anual de vehículos automotores
> **Documento base:** `ERD_impuesto_vehicular_definitivo_v2_CSV_cartera.md` (81 tablas desde su versión 2.5, esquemas `core`, `documents`, `valuation`, `tax`, `ledger`, `portfolio`, `collection`, `enforcement`, `jurisdiction`, `audit`)
> **Alcance de esta entrega:** (1) lógica de negocio general y mapa de menú, (2) detalle de **Administración → Cargue de tablas base por vigencia**, (3) consultas con filtros y exportación a Excel del proceso de cargue.
> **Versión:** 0.7 — fija las reglas de la opción **1.5.9 Configuración de jurisdicción** (feature 008; H1 del 2026-11-16 y H2 del 2026-11-17): los códigos de rechazo `CG-01` a `CG-06` del motor de ingesta y cómo se cumplen en la 1.5.9 los principios 2, 4 y 8 (§2); la tabla `jurisdiction.jurisdiction_config` (§3 y §6.1); las filas de la 1.5.9 en la matriz de acciones y sus permisos de acción (§4 y §4.2); el punto 9 de la lista de preparación sobre la versión publicada, y los puntos 4 a 7 sobre lo que llene cada feature (§6.1); las opciones 1.5.5 a 1.5.8 solo muestran lo publicado, TR‑03 depende de las normas que registre la 1.3 y TR‑04 deja de aplicar (§6.7); los eventos de auditoría de la 1.5.9 (§8); y el pendiente 8 para la 1.5.9 (§11). Se agrega la versión 0.7 al §13. Son propuestas pendientes de revisión jurídica. La versión 0.6 — una administración puede crear vigencias de **2002 al año siguiente al año en curso, en cualquier orden** (feature 007, enmienda 4; H1 y H2 del 2026-11-16): para liquidar años pasados en LIV, no solo para la cartera histórica. Cambian §5 (V‑02 deja de rechazar y V‑05 pasa a ser un rango, con el orden de evaluación) y §11 (el pendiente 5 queda resuelto para la creación y se agrega el pendiente 9), y se agrega la versión 0.6 al §13. Son propuestas pendientes de revisión jurídica. La versión 0.5 — la vigencia fiscal pasa a ser **por administración** (feature 007, opción 1.4; decisión 3 de su H1 y enmiendas 1 a 3 de su H2): el año sigue nacional en `tax.fiscal_year` y el estado y `assessments_enabled` pasan a `tax.administration_fiscal_year`. Cambian el encabezado (80 tablas del ERD 2.3), §1, §3, §5 (modelo, reglas V‑01, V‑02 y V‑04, reglas nuevas V‑05 y V‑06, orden de evaluación al crear y permisos de acción), §6.1, §8 y §11, y se agrega el §13 con los cambios que esto aplica a otros documentos. La versión 0.4 hizo que el menú 5 (§3) remitiera al Doc. 05 con su opción 5.6, y que el documento base pasara a las 79 tablas del ERD 2.2 (feature 005). La versión 0.3 agregó la matriz de permisos de consulta del menú (§4.1), aprobada en H2 de la feature 001 (2026-11-01). La versión 0.2 la ajustó con la estructura real de las tablas 2026 y la configuración por jurisdicción (Doc. 03)

---

## 1. Objetivo

Disponer de un proceso controlado, auditable e idempotente para incorporar **año por año** las tablas oficiales con las que se liquida el impuesto:

| Tabla base | Fuente | Destino en el modelo |
|---|---|---|
| Base gravable / avalúos comerciales por marca, línea, clase, cilindraje y año modelo | Resolución anual del Ministerio de Transporte (anexo CSV/Excel + PDF) | `valuation.valuation_catalog` → `valuation.valuation_catalog_entry` → `valuation.vehicle_valuation` |
| Rangos de avalúo y tarifas | Norma vigente para la vigencia (a confirmar fuente exacta por año) | `tax.tax_rate` |
| Calendario de vencimientos y descuentos | Acto de la administración territorial | `tax.tax_calendar` |
| Beneficios / descuentos autorizados | Acto de la administración territorial | `tax.tax_benefit` |

La liquidación (`tax.tax_assessment`) **solo puede ejecutarse** sobre una vigencia cuyas tablas base estén **publicadas** y que, en la administración que liquida, tenga `assessments_enabled = true` y estado `HABILITADA` en `tax.administration_fiscal_year` (§5; LQ‑P01, Doc. 02 §B.3). La habilitación es de cada administración: habilitarla en una no la habilita en otra.

---

## 2. Principios de negocio transversales

1. **Inmutabilidad de lo publicado:** un catálogo `PUBLISHED` nunca se modifica. Cualquier corrección genera una nueva versión (`version_number + 1`) y la anterior pasa a `SUPERSEDED`. Las liquidaciones ya emitidas conservan el `valuation_id` con el que se calcularon.
2. **Staging obligatorio:** ningún archivo escribe directamente en tablas productivas; pasa por `valuation_import_batch` / `valuation_import_row` / `valuation_import_error`.
3. **Segregación de funciones:** quien carga (`uploaded_by`) no puede aprobar (`approved_by`) el mismo lote.
4. **Trazabilidad completa:** archivo original en almacenamiento documental con SHA‑256, fila física de origen, columna/encabezado de origen de cada avalúo, unidad monetaria y norma de soporte.
5. **Idempotencia:** un mismo archivo (mismo `file_sha256`) no puede publicarse dos veces en el mismo catálogo y versión.
6. **Coherencia de vigencia:** `vehicle_reference_match.fiscal_year` debe coincidir con `valuation_catalog.fiscal_year` del avalúo seleccionado.
7. **Aislamiento territorial:** toda operación se filtra por la `administration_id` del usuario (RLS).
8. **Soporte normativo:** el CSV no sustituye la resolución; publicar exige `legal_instrument_id` registrado con su PDF.
9. **Auditoría:** toda acción (carga, validación, aprobación, rechazo, publicación, exportación) se registra en `audit.audit_event`.

En la opción 1.5.9 (v0.7; feature 008) los principios se cumplen así: el archivo original se guarda en la base de datos con su SHA‑256, por la excepción temporal del ADR 0036 (feature 008) hasta la feature de la opción 1.3 o antes de producción, lo que llegue primero (principio 4); la publicación no exige normas registradas en la opción 1.3: basta con que cada norma citada exista en la sección `normas` del archivo (CJ03, Doc. 03 §5.4; principio 8); y no hay *staging* por filas: el archivo se guarda entero y se valida en la misma operación (principio 2).

**Códigos de rechazo del motor de ingesta** (v0.7; H2‑4 de la feature 008). Son los rechazos comunes de toda carga que pase por el motor de ingesta (`docs/arquitectura/01` §6), empezando por la opción 1.5.9. Cada opción agrega los suyos (por ejemplo, `CJC-01` a `CJC-04` del Doc. 03 §5.3). `F001` a `F003` (§6.5) siguen siendo las reglas de los archivos CSV de catálogos; la feature de la opción 1.5.2 decide si `F003` pasa a ser `CG-03`.

| Código | Cuándo | HTTP |
|---|---|---|
| `CG-01` | Segregación de funciones: quien cargó no aprueba, no rechaza ni publica, y solo quien cargó anula (principio 3). El intento queda en la auditoría | 422 |
| `CG-02` | La acción no está permitida desde el estado actual, también cuando otra persona cambió el estado un instante antes. Dice el estado actual | 409 |
| `CG-03` | Archivo duplicado: tiene el mismo SHA‑256 que la versión publicada o que la versión en curso de la misma vigencia y administración. Dice con qué versión coincide (principio 5) | 409 |
| `CG-04` | Ya hay una carga en curso para la vigencia | 409 |
| `CG-05` | Falta el motivo de un rechazo o de una anulación | 422 |
| `CG-06` | El archivo se rechaza antes de interpretarlo, con el motivo del cargador seguro (`TAMANO`, `CODIFICACION`, `CLAVE_REPETIDA`, `ALIAS`, `ETIQUETA`, `ESCALAR_AMBIGUO`…). No se guarda nada y el intento queda en la auditoría con su SHA‑256, salvo un cuerpo por encima del tope duro, que queda solo en el registro técnico | 422; **413 con el motivo `TAMANO`** |

---

## 3. Mapa general del menú

```
SISTEMA DE LIQUIDACIÓN DE IMPUESTO VEHICULAR
│
├── 1. ADMINISTRACIÓN                                  ← (detallado en este documento)
│   ├── 1.1 Entidades y administraciones tributarias   core.territorial_entity / core.tax_administration
│   ├── 1.2 Usuarios, roles y permisos                 core.admin_user
│   ├── 1.3 Normas y soportes                          documents.legal_instrument / documents.document
│   ├── 1.4 Vigencias fiscales                         tax.fiscal_year / tax.administration_fiscal_year
│   ├── 1.5 Cargue de tablas base por vigencia  ★
│   │   ├── 1.5.1 Asistente de preparación de vigencia (checklist)
│   │   ├── 1.5.2 Catálogos de avalúos (versiones)
│   │   ├── 1.5.3 Cargar archivo de avalúos (CSV)
│   │   ├── 1.5.4 Bandeja de lotes (validar / aprobar / publicar / rechazar)
│   │   ├── 1.5.5 Tarifas por rango                    tax.tax_rate
│   │   ├── 1.5.6 Calendario tributario                tax.tax_calendar
│   │   ├── 1.5.7 Beneficios y descuentos              tax.tax_benefit
│   │   ├── 1.5.8 Reglas de sanción                    tax.penalty_rule
│   │   └── 1.5.9 Configuración de jurisdicción (YAML) jurisdiction.jurisdiction_config — incluye competencia, calendario y plazos (Doc. 03 §5 y §9)
│   ├── 1.6 Consultas y exportación de tablas base ★
│   │   ├── 1.6.1 Consulta de lotes de importación
│   │   ├── 1.6.2 Consulta de filas en staging
│   │   ├── 1.6.3 Consulta de errores y advertencias
│   │   ├── 1.6.4 Consulta de catálogo publicado (avalúos)
│   │   ├── 1.6.5 Comparativo entre vigencias / versiones
│   │   ├── 1.6.6 Consulta de tarifas y calendario
│   │   └── 1.6.7 Reporte mensual SIBGA (art. 11 Res. 2026)   (ver Doc. 03 §6)
│   ├── 1.7 Referencias vehiculares normalizadas       valuation.vehicle_reference
│   └── 1.8 Parámetros generales (redondeo, multiplicadores, separadores por defecto)
│
├── 2. REGISTRO AUTOMOTOR Y CONTRIBUYENTES
│   ├── 2.1 Vehículos · 2.2 Matrículas/traslados · 2.3 Contribuyentes
│   ├── 2.4 Propietarios/poseedores · 2.5 Estado tributario del vehículo
│   └── 2.6 Homologación vehículo ↔ avalúo (vehicle_reference_match)
│
├── 3. LIQUIDACIÓN
│   ├── 3.1 Liquidación individual · 3.2 Liquidación masiva por vigencia
│   ├── 3.3 Simulador · 3.4 Declaraciones privadas · 3.5 Determinación oficial
│
├── 4. CUENTA CORRIENTE Y RECAUDO                    (detalle en Doc. 04)
│   ├── 4.1 Obligaciones · 4.2 Recibos y pagos · 4.3 Imputación · 4.4 Saldos a favor · 4.5 Distribución
│   ├── 4.6 Control de participación 20 % (solo si la modalidad PARTICIPACION_20 está activa)
│   └── 4.7 Consultas, estado de cuenta, paz y salvo y exportación a Excel
│
├── 5. CARTERA                                       (detalle en Doc. 05)
│   ├── 5.1 Apertura de cartera histórica (lote independiente)
│   ├── 5.2 Intereses de mora · 5.3 Sanciones · 5.4 Prescripción · 5.5 Cortes de cartera
│   └── 5.6 Consultas y exportación a Excel
│
├── 6. COBRO (persuasivo / coactivo) · 7. MEDIDAS CAUTELARES
│
├── 8. DOCUMENTOS Y NOTIFICACIONES
│
└── 9. AUDITORÍA E INTEGRACIONES
    ├── 9.1 Bitácora de eventos · 9.2 Integraciones externas (RUNT, bancos)
```

> Los módulos 2 a 9 se detallarán en entregas posteriores. Aquí solo se fija su ubicación para que el diseño del módulo 1 sea consistente.

---

## 4. Roles y permisos del módulo

| Rol | Descripción | Permisos clave |
|---|---|---|
| `ADMIN_SISTEMA` | Configura entidades, usuarios, parámetros | Todo lo de configuración, salvo la configuración de jurisdicción (1.5.9), que solo consulta (v0.7); **no** aprueba lotes por defecto |
| `CARGADOR_TABLAS` | Funcionario que recibe y carga los archivos | Crear catálogo borrador, cargar CSV, ejecutar validación, corregir parámetros de formato, anular lote propio no aprobado |
| `APROBADOR_TABLAS` | Responsable técnico‑jurídico | Revisar, aprobar, rechazar, publicar; **no puede** aprobar lotes que él mismo cargó |
| `CONSULTA` | Usuarios de liquidación, cartera, control interno | Consultas y exportación a Excel (solo datos de su administración) |
| `AUDITOR` | Control interno / auditoría | Consultas, exportación, bitácora completa, descarga del archivo original |

**Matriz de acciones**

| Acción | ADMIN | CARGADOR | APROBADOR | CONSULTA | AUDITOR |
|---|:-:|:-:|:-:|:-:|:-:|
| Crear / abrir vigencia fiscal | ✔ | | | | |
| Registrar norma y adjuntar PDF | ✔ | ✔ | ✔ | | |
| Crear catálogo (versión borrador) | | ✔ | | | |
| Cargar CSV | | ✔ | | | |
| Validar lote | | ✔ | ✔ | | |
| Aprobar / rechazar lote | | | ✔ (≠ cargador) | | |
| Publicar catálogo | | | ✔ | | |
| Habilitar liquidación de la vigencia | ✔ + APROBADOR (doble firma) | | | | |
| Consultar y exportar | ✔ | ✔ | ✔ | ✔ | ✔ |
| Descargar archivo original | | ✔ | ✔ | | ✔ |
| Consultar configuraciones de jurisdicción (1.5.9) | ✔ | ✔ | ✔¹ | | ✔ |
| Cargar configuración de jurisdicción (1.5.9) | | ✔ | | | |
| Anular configuración de jurisdicción propia *Validada* (1.5.9) | | ✔ (solo quien la cargó) | | | |
| Aprobar / rechazar configuración de jurisdicción (1.5.9) | | | ✔¹ (≠ cargador) | | |
| Publicar configuración de jurisdicción (1.5.9) | | | ✔¹ (≠ cargador) | | |
| Descargar original de la configuración de jurisdicción (1.5.9) | | ✔ | ✔¹ | | ✔ |

¹ Y también `JURIDICO`, que no tiene columna en esta matriz (v0.7; decisión 2 de la feature 008). Los permisos de acción de la 1.5.9 están en §4.2.

### 4.1 Permisos de consulta del menú (feature 001)

Qué opciones del menú ve cada rol. La aprobó el responsable en H2 de la feature 001 (2026-11-01), como pide `docs/arquitectura/02` §4.4. Vive en `platform.role_permission`. Una prueba la compara con una tabla esperada escrita en las pruebas, que debe mantenerse igual a esta: si cambia una, cambia la otra. Las acciones de cada opción (cargar, aprobar, publicar…) las definen sus features. «Origen» dice de dónde sale cada fila: de un documento funcional, de una propuesta o es provisional hasta su módulo.

| Opción | Permiso | Roles | Origen |
|---|---|---|---|
| 1.1 Entidades y administraciones | `core.administration.read` | ADMIN_SISTEMA, AUDITOR | Propuesta |
| 1.2 Usuarios, roles y permisos | `core.user.read` | ADMIN_SISTEMA, AUDITOR | Propuesta |
| 1.3 Normas y soportes | `documents.legal-instrument.read` | ADMIN_SISTEMA, CARGADOR_TABLAS, APROBADOR_TABLAS, CONSULTA, AUDITOR | Derivado de §4 («Consultar y exportar») |
| 1.4 Vigencias fiscales | `tax.fiscal-year.read` | ADMIN_SISTEMA, CARGADOR_TABLAS, APROBADOR_TABLAS, CONSULTA, AUDITOR | Derivado de §4 («Consultar y exportar») |
| 1.5 Cargue de tablas base (1.5.1–1.5.8) | `valuation.batch.read` · `tax.rate.read` | ADMIN_SISTEMA, CARGADOR_TABLAS, APROBADOR_TABLAS, CONSULTA, AUDITOR | Derivado de §4 («Consultar y exportar») |
| 1.5.9 Configuración de jurisdicción | `jurisdiction.config.read` | ADMIN_SISTEMA, CARGADOR_TABLAS, APROBADOR_TABLAS, JURIDICO, AUDITOR | Derivado de §4 + propuesta (JURIDICO por Doc. 03 §5.3) |
| 1.6 Consultas y exportación | `valuation.catalog.read` | ADMIN_SISTEMA, CARGADOR_TABLAS, APROBADOR_TABLAS, CONSULTA, AUDITOR | Derivado de §4 («Consultar y exportar») |
| 1.7 Referencias vehiculares | `valuation.vehicle-reference.read` | ADMIN_SISTEMA, CARGADOR_TABLAS, APROBADOR_TABLAS, CONSULTA, AUDITOR | Derivado de §4 («Consultar y exportar») |
| 1.8 Parámetros generales | `core.parameter.read` | ADMIN_SISTEMA, AUDITOR | Propuesta |
| 2. Registro automotor y contribuyentes | `core.vehicle.read` | LIQUIDADOR, APROBADOR_LIQUIDACION, RECAUDO, CONSULTA, AUDITOR | Propuesta |
| 3. Liquidación | `tax.assessment.read` | LIQUIDADOR, APROBADOR_LIQUIDACION, CONSULTA, AUDITOR | Propuesta |
| 4. Cuenta corriente y recaudo | `ledger.obligation.read` | RECAUDO, TESORERIA, APROBADOR_RECAUDO, CONSULTA, AUDITOR | Doc. 04 §10 + propuesta (AUDITOR por `docs/arquitectura/02` §4.2) |
| 5. Cartera | `portfolio.balance.read` | RECAUDO, TESORERIA, APROBADOR_RECAUDO, JURIDICO, CONSULTA, AUDITOR | Provisional |
| 6. Cobro · 7. Medidas cautelares | `collection.case.read` · `enforcement.measure.read` | JURIDICO, AUDITOR | Provisional |
| 8. Documentos y notificaciones | `documents.document.read` | Todos los roles | Provisional |
| 9. Auditoría e integraciones | `audit.event.read` | AUDITOR, ADMIN_SISTEMA | `docs/arquitectura/02` §9 (AUDITOR) + propuesta (ADMIN_SISTEMA) |

- Un módulo se muestra si el rol puede ver al menos una de sus opciones. «Inicio» no exige permiso.
- Una opción que aún no está construida se muestra deshabilitada; abierta por URL, dice «Próximamente».
- Una opción sin permiso, abierta por URL o por su API, responde «Sin permiso» (403), aunque esté oculta en el menú.

### 4.2 Permisos de acción de la opción 1.5.9 (feature 008)

Aprobados en la H1 de la feature 008 (decisiones 2 y 6, 2026-11-16) y en su H2 (H2‑3, 2026-11-17). Como los de §4.1 y §5, viven en `platform.role_permission`, y la prueba que compara esa tabla con la esperada los incluye (migración de la feature 008): documento y prueba deben mantenerse iguales.

| Permiso | Roles | Acción |
|---|---|---|
| `jurisdiction.config.read` | ADMIN_SISTEMA, CARGADOR_TABLAS, APROBADOR_TABLAS, JURIDICO, AUDITOR | Consultar las versiones y sus resultados (ya está en §4.1) |
| `jurisdiction.config.upload` | CARGADOR_TABLAS | Cargar una versión y anular la propia *Validada* |
| `jurisdiction.config.approve` | JURIDICO, APROBADOR_TABLAS | Aprobar y rechazar, siempre distinto de quien cargó (`CG-01`) |
| `jurisdiction.config.publish` | JURIDICO, APROBADOR_TABLAS | Publicar una versión aprobada, siempre distinto de quien cargó (`CG-01`); puede ser quien aprobó |
| `jurisdiction.config.download` | CARGADOR_TABLAS, APROBADOR_TABLAS, JURIDICO, AUDITOR | Descargar el archivo original |

Se acepta el riesgo de una persona con dos cuentas, una que carga y otra que aprueba. El control que lo compensa (auditar y alertar las asignaciones de rol que crucen cargar y aprobar) queda para la feature de la opción 1.2 (decisión 2 de la feature 008).

---

## 5. Opción 1.4 — Vigencias fiscales (prerrequisito)

**Modelo** (feature 007; ERD 2.3): el año es nacional y la vigencia es de cada administración.

- `tax.fiscal_year (year PK, starts_on, ends_on)`: el año fiscal y sus fechas, un dato nacional de referencia que carga la migración. La administración no lo escribe.
- `tax.administration_fiscal_year (id PK, administration_id, fiscal_year, status, assessments_enabled, created_by, created_at, updated_by, updated_at)`: la **vigencia de la administración**, una fila por administración y año. Su estado y su `assessments_enabled` son los que dicen si esa administración puede liquidar el año (LQ‑P01, Doc. 02 §B.3) y los que lee el checklist 1.5.1 (§6.1). Toda consulta y toda operación de la opción 1.4 se filtran por la administración del usuario (principio 7).

**Estados de la vigencia de la administración**

```mermaid
stateDiagram-v2
    [*] --> PLANEADA
    PLANEADA --> EN_PREPARACION : Abrir preparación
    EN_PREPARACION --> LISTA : Checklist completo
    LISTA --> HABILITADA : Habilitar liquidación (doble firma)
    HABILITADA --> CERRADA : Cierre de vigencia
    LISTA --> EN_PREPARACION : Nueva versión de tabla
    HABILITADA --> HABILITADA : Nueva versión publicada (no afecta liquidaciones emitidas)
```

**Reglas**

- V‑01: una administración tiene una sola vigencia por año (`UNIQUE (administration_id, fiscal_year)`; si dos personas crean el mismo año a la vez, se crea una sola y la otra se rechaza con V‑01). La vigencia se crea en `PLANEADA`, con `assessments_enabled = false`, y sus fechas son el 1 de enero y el 31 de diciembre del año (`starts_on` y `ends_on` del año nacional, fijadas por `CHECK`; no se escriben a mano). Si una norma exigiera otras fechas, se cambia con una migración y una versión de este documento; hoy no se conoce ninguna.
- V‑02 (v0.6): el **orden de creación es libre**. Dentro del rango de V‑05, una administración puede crear cualquier año que no tenga: antes de su vigencia más antigua, después de la más reciente o entre dos, y se admiten huecos. V‑02 ya no rechaza nada y conserva su número para poder rastrear la regla. Un año pasado se crea en `PLANEADA` y sigue el mismo ciclo que cualquier otro (preparación, habilitación y liquidación); crearlo no carga sus tablas ni habilita su liquidación. Lo crea el `ADMIN_SISTEMA` (`tax.fiscal-year.create`), sin otra firma, y queda en la auditoría: el control que compensa es la doble firma de la habilitación de la feature de la opción 1.5.1 (V‑03), de modo que ningún año se liquida sin dos personas.
- V‑03: `assessments_enabled = true` solo si el checklist 1.5.1 está completo.
- V‑04: una vigencia `CERRADA` no admite nuevos catálogos; correcciones posteriores requieren reapertura justificada y auditada. Quién cierra, cuándo y a qué estado vuelve una reapertura está pendiente (§11, pendiente 7).
- V‑05 (v0.5; cambiada en la v0.6): límites del año que se puede crear. Es un **rango**, igual para la primera vigencia de una administración y para las demás: de **2002 al año siguiente al año en curso**.
  - Un año anterior a 2002 se rechaza con el motivo `PAST_LIMIT` y dice cuál es el primer año que se puede crear.
  - Un año posterior al **siguiente al año en curso** se rechaza con el motivo `FUTURE_LIMIT` y dice cuál es el último año que se puede crear. El límite existe porque una vigencia no se borra: sin él se encadenarían años futuros sin forma de corregirlos.
  - **2002 es un límite operativo del producto**, decidido por el responsable funcional el 2026-11-16 (feature 007, enmienda 4, decisión E4‑1): es la primera vigencia que admite LIV. No es un valor tributario ni el año modelo de las tablas del Ministerio (Doc. 03 §3), no fija plazos, tarifas ni vencimientos, y por eso no va en la configuración de jurisdicción ni requiere un ADR sobre la constitución. Se aprobó además como **excepción explícita** a la prohibición de escribir valores tributarios en el código (`AGENTS.md` §4.5), por si se entendiera como una fecha tributaria. Es igual para todas las jurisdicciones: si una necesitara años anteriores, se cambia con una versión de este documento y otra del backend.
  - Es una regla de este documento y no de la configuración de jurisdicción, porque no cambia entre jurisdicciones.
  - El año en curso es el de la hora oficial de Colombia (zona `America/Bogota`, que la aplicación toma de su configuración): cerca del 31 de diciembre, el reloj de otra zona daría otro año.
  - Que un año se pueda crear no quiere decir que se pueda liquidar: la prescripción, la firmeza y la competencia de la administración ese año siguen abiertas (Doc. 02 §12, pendiente 7).
- V‑06 (nueva, v0.5): una transición que el diagrama no permite desde el estado actual se rechaza con V‑06 y el estado actual, sin cambiar nada. La opción 1.4 implementa una sola transición, `PLANEADA` → `EN_PREPARACION`, la de «Abrir preparación»; esa acción desde cualquier otro estado da V‑06 (la flecha `LISTA` → `EN_PREPARACION` es de «Nueva versión de tabla», no de esa acción), también cuando otra persona la abrió un instante antes. La reapertura de V‑04 no está en el diagrama: la define la feature de la opción 1.5.1 (pendiente 7).
- **Orden de evaluación al crear**, de modo que cada caso da un solo motivo: el primero que falla es el que se responde.
  1. V‑01 (el año ya existe).
  2. V‑05 `PAST_LIMIT`.
  3. V‑05 `FUTURE_LIMIT`.

  Por ejemplo, con el año en curso 2026 y la vigencia 2026 ya creada: 2001 da `PAST_LIMIT`; 2026 da V‑01; y 2028 da `FUTURE_LIMIT`.

**Permisos de acción de la opción 1.4** (aprobados en H2 de la feature 007, decisión H2‑3). Como los de §4.1, viven en `platform.role_permission`, y la prueba que compara esa tabla con la esperada los incluirá (migración de la feature 007): documento y prueba deben mantenerse iguales.

| Permiso | Roles | Acción |
|---|---|---|
| `tax.fiscal-year.read` | ADMIN_SISTEMA, CARGADOR_TABLAS, APROBADOR_TABLAS, CONSULTA, AUDITOR | Consultar las vigencias y su preparación (ya está en §4.1) |
| `tax.fiscal-year.create` | ADMIN_SISTEMA | Crear una vigencia |
| `tax.fiscal-year.prepare` | ADMIN_SISTEMA | Abrir la preparación de una vigencia (`PLANEADA` → `EN_PREPARACION`) |

Es la fila «Crear / abrir vigencia fiscal» de la matriz de acciones de §4. La opción 1.4 llega hasta *En preparación*, con la lista de preparación de solo lectura y «Habilitar liquidación» inhabilitado con los puntos que faltan (V‑03, CA‑14). **Habilitar la liquidación con doble firma, el estado `LISTA` y el cierre de la vigencia van en la feature de la opción 1.5.1**, que se hará cuando existan los puntos 2 a 9 de §6.1; hasta entonces `assessments_enabled` no puede ser verdadero.

---

## 6. Opción 1.5 — Cargue de tablas base por vigencia

### 6.1 Asistente de preparación de vigencia (1.5.1)

Pantalla tipo checklist por `fiscal_year` + `administration_id`. Cada ítem muestra estado (✔ / pendiente / con observación) y enlace a la opción correspondiente.

| # | Requisito | Verificación automática |
|---|---|---|
| 1 | Vigencia creada en estado `EN_PREPARACION` | `tax.administration_fiscal_year.status` |
| 2 | Resolución de avalúos registrada con PDF | `documents.legal_instrument` + `documents.document` con SHA‑256 |
| 3 | Catálogo de avalúos **publicado** para la vigencia | Existe `valuation_catalog` con `import_status = PUBLISHED` y `fiscal_year = N` |
| 4 | Tarifas por rango registradas y sin solapamientos | `tax.tax_rate` cubre de 0 a ∞ sin huecos ni traslapes por `vehicle_category` |
| 5 | Calendario tributario registrado | `tax.tax_calendar` con `payment_deadline` |
| 6 | Beneficios configurados (opcional) | `tax.tax_benefit` |
| 7 | Reglas de sanción (opcional para liquidación inicial) | `tax.penalty_rule` |
| 8 | Prueba de liquidación de muestra sin errores | Simulación sobre N vehículos aleatorios |
| 9 | Configuración de jurisdicción publicada (obligatorio) | `jurisdiction.jurisdiction_config` con `status = PUBLICADA` para la administración y la vigencia (Doc. 03 §5; v0.7). Si no la hay, el punto está pendiente con el motivo `JURISDICTION_CONFIG_NOT_PUBLISHED` |

Al completar 1–5, 8 y 9, el botón **“Habilitar liquidación”** queda activo (requiere ADMIN + APROBADOR).

Los puntos 4 a 7 (v0.7; decisión 1 de la feature 008) verificarán lo que llene en cada tabla la feature que la cree, desde la configuración de jurisdicción publicada (Doc. 03 §5.2): la publicación de la 1.5.9 no llena esas tablas.

### 6.2 Catálogos de avalúos — versiones (1.5.2)

**Tabla:** `valuation.valuation_catalog`

Campos que captura el usuario al crear la versión:

| Campo | Obligatorio | Regla |
|---|:-:|---|
| `fiscal_year` | ✔ | Vigencia existente, no cerrada |
| `legal_instrument_id` | ✔ | Resolución del Ministerio registrada en 1.3 |
| `catalog_name` | ✔ | Sugerido: `AVALUOS_{AÑO}_v{N}` |
| `source_url` | | URL oficial de publicación |
| `version_number` | auto | `max(version_number)+1` para la vigencia |
| `import_status` | auto | Inicia en `DRAFT` |

**Estados del catálogo:** `DRAFT` → `PUBLISHED` → `SUPERSEDED`  (o `DRAFT` → `DISCARDED`).

- C‑01: solo puede haber **un** catálogo `PUBLISHED` vigente por `fiscal_year` (y administración, si aplica tabla territorial).
- C‑02: al publicar la versión N, la versión N‑1 pasa a `SUPERSEDED` en la misma transacción.
- C‑03: una versión `SUPERSEDED` sigue consultable y referenciada por liquidaciones antiguas.

### 6.3 Cargar archivo de avalúos (1.5.3)

> **Actualización (Doc. 03 §3):** las tablas oficiales llegan en **XLSX** (9 archivos, hoja `Bases Gravables`, encabezado en filas 4–5, datos desde la fila 6), y el importador las acepta de forma nativa. El **multiplicador monetario es 1000** y se toma de la configuración de jurisdicción. La **llave de la referencia es el CTR**. El layout real de columnas reemplaza la tabla supuesta de esta sección.

**Asistente en 5 pasos**

| Paso | Pantalla | Acción del sistema |
|---|---|---|
| 1. Seleccionar catálogo | Lista de catálogos `DRAFT` de la vigencia | Valida que no tenga otro lote en curso |
| 2. Subir archivo | Arrastrar/seleccionar `.csv` (y opcional `.xlsx` que se convierte a CSV) | Calcula SHA‑256, guarda en almacenamiento documental (`source_storage_key`), crea `valuation_import_batch` en `UPLOADED` |
| 3. Parámetros de formato | Codificación (UTF‑8 por defecto, detecta BOM), delimitador (`;` / `,`), separador decimal, **multiplicador monetario** (1 = pesos, 1000 = miles de pesos), fila de encabezado | Autodetección con posibilidad de corrección manual |
| 4. Mapeo de columnas | Columnas detectadas ↔ campos del modelo; detección de columnas **año modelo** (encabezados numéricos de 4 dígitos, p. ej. `2010 … 2027`) | Guarda plantilla de mapeo reutilizable por año |
| 5. Vista previa | Primeras 50 filas originales y normalizadas, conteo de años modelo detectados | Botón **“Ejecutar validación”** |

**Estructura esperada del archivo (layout lógico — a confirmar con el anexo real)**

| Campo origen | Campo destino | Tipo | Obligatorio |
|---|---|---|:-:|
| Código Ministerio | `catalog_entry.ministry_reference_code` | VARCHAR(50) | ✔ |
| Clase | `original_vehicle_class` | VARCHAR(60) | ✔ |
| Marca | `original_brand` | VARCHAR(100) | ✔ |
| Línea | `original_line` | VARCHAR(150) | ✔ |
| Cilindraje | `original_engine_cc` | INTEGER | ✔ (salvo eléctricos/remolques) |
| Carrocería | `vehicle_reference.body_type` | VARCHAR(50) | |
| Combustible | `vehicle_reference.fuel_type` | VARCHAR(30) | |
| Servicio | `vehicle_reference.service_type` | VARCHAR(30) | |
| Columnas `AAAA` (una por año modelo) | `vehicle_valuation.model_year` + `commercial_value` (× multiplicador) + `source_column` + `source_value` | NUMERIC(18,2) | Al menos una con valor |

**Normalización:** cada fila del CSV genera 1 `valuation_import_row` y, en `normalized_data` (JSONB), un arreglo con un elemento por año modelo con valor:

```json
{
  "ministry_reference_code": "01234567",
  "brand": "MARCA X", "line": "LINEA Y", "vehicle_class": "AUTOMOVIL", "engine_cc": 1600,
  "valuations": [
    {"model_year": 2024, "source_column": "2024", "source_value": "58.300", "commercial_value": 58300000.00},
    {"model_year": 2023, "source_column": "2023", "source_value": "54.100", "commercial_value": 54100000.00}
  ]
}
```

### 6.4 Flujo de estados del lote de importación

```mermaid
stateDiagram-v2
    [*] --> UPLOADED : Archivo recibido + SHA-256
    UPLOADED --> VALIDATING : Ejecutar validación
    VALIDATING --> VALIDATED : Sin errores críticos
    VALIDATING --> FAILED : Error técnico (archivo ilegible, codificación)
    VALIDATED --> VALIDATING : Revalidar tras ajustar parámetros
    VALIDATED --> APPROVED : Aprobador ≠ cargador
    VALIDATED --> REJECTED : Aprobador rechaza (motivo obligatorio)
    APPROVED --> PUBLISHED : Publicación transaccional
    APPROVED --> FAILED : Falla en publicación (rollback total)
    REJECTED --> [*]
    FAILED --> [*]
    PUBLISHED --> [*]
```

- L‑01: un lote con **≥ 1 error de severidad `ERROR`** no puede pasar a `VALIDATED` (queda en `VALIDATED_WITH_ERRORS` para consulta, sin opción de aprobar).
- L‑02: las **advertencias** (`WARNING`) permiten aprobar solo si el aprobador marca *“Revisé las advertencias”* y registra observación.
- L‑03: `REJECTED` y `FAILED` son terminales; para reintentar se crea un lote nuevo (el archivo puede ser el mismo).
- L‑04: no puede haber dos lotes activos (`UPLOADED`…`APPROVED`) sobre el mismo catálogo.

### 6.5 Reglas de validación (motor de validación)

> **Actualización (Doc. 03 §3.3):** se agregan F009, F010 (control del multiplicador por mediana del lote), F011 y R014–R018, y R009 se ajusta a un rango extremo. Aplicadas a las tablas 2026: 0 errores, 13 advertencias.

Cada hallazgo se graba en `valuation_import_error (error_code, field_name, description, severity)`.

**A. Validaciones de archivo**

| Código | Regla | Severidad |
|---|---|---|
| `F001` | Archivo vacío o sin filas de datos | ERROR (lote → FAILED) |
| `F002` | Codificación no decodificable con la declarada | ERROR (FAILED) |
| `F003` | SHA‑256 ya publicado en otro catálogo de la misma vigencia | ERROR |
| `F004` | SHA‑256 ya publicado en vigencia distinta | WARNING (posible archivo equivocado) |
| `F005` | Falta columna obligatoria (código, marca, línea, clase) | ERROR |
| `F006` | No se detectó ninguna columna de año modelo | ERROR |
| `F007` | Año modelo de encabezado > vigencia + 1 o < vigencia − 40 | WARNING |
| `F008` | Número de columnas inconsistente entre filas | ERROR en la fila afectada |

**B. Validaciones por fila**

| Código | Regla | Severidad |
|---|---|---|
| `R001` | Código Ministerio vacío | ERROR |
| `R002` | Código Ministerio duplicado dentro del archivo | ERROR |
| `R003` | Marca / línea / clase vacías | ERROR |
| `R004` | Cilindraje no numérico o negativo | ERROR |
| `R005` | Cilindraje = 0 en clase que no lo admite | WARNING |
| `R006` | Fila sin ningún valor de año modelo | ERROR |
| `R007` | Valor no numérico tras aplicar separadores | ERROR |
| `R008` | Valor ≤ 0 | ERROR |
| `R009` | Valor fuera de rango esperado (p. ej. < $1.000.000 o > $5.000.000.000 tras multiplicador) | WARNING (indica multiplicador errado) |
| `R010` | Para un mismo código, avalúo de año modelo más antiguo **mayor** que el más reciente | WARNING |
| `R011` | Clase no existe en el catálogo de clases homologadas | WARNING (se crea homologación pendiente) |
| `R012` | Variación vs. vigencia anterior del mismo código > ±30 % | WARNING |
| `R013` | Código existía en la vigencia anterior y no aparece en la actual | Informativo (reporte de bajas) |

**C. Validaciones de conjunto (totales)**

| Código | Regla | Severidad |
|---|---|---|
| `T001` | `total_rows` ≠ `valid_rows + error_rows` | ERROR técnico |
| `T002` | Total de avalúos normalizados ≠ suma de celdas con valor | ERROR técnico |
| `T003` | Unicidad `(catalog_id, ministry_reference_code, model_year)` | ERROR |

Al terminar la validación se actualizan en el lote: `total_rows`, `valid_rows`, `error_rows`, `warning_rows`, y se presenta un **resumen** con: filas leídas, referencias únicas, avalúos generados, rango de años modelo, mínimo/máximo/promedio por clase, conteo de errores por código.

### 6.6 Bandeja de lotes: aprobación y publicación (1.5.4)

**Pantalla de aprobación** (solo `APROBADOR_TABLAS`, distinto del cargador):

- Resumen del lote y del catálogo destino.
- Enlace a la resolución (PDF) para contraste.
- Muestra aleatoria de 20 referencias con su valor normalizado para cotejo visual contra el PDF.
- Comparativo con la vigencia anterior (altas, bajas, variaciones > umbral).
- Lista de advertencias con check de revisión.
- Botones: **Aprobar** / **Rechazar** (motivo obligatorio) / **Exportar resumen a Excel**.

**Publicación transaccional (una sola transacción):**

1. Bloquear catálogo (`SELECT … FOR UPDATE`) y verificar `import_status = DRAFT` y lote `APPROVED`.
2. Verificar idempotencia: no existe publicación con mismo `file_sha256` + `catalog_id` + `version_number`.
3. Por cada fila válida:
   - Buscar o crear `vehicle_reference` (normalizando marca, línea, clase, cilindraje, carrocería, combustible, servicio).
   - Insertar `valuation_catalog_entry` con datos originales, `source_sheet`, `source_row_number`, `row_checksum`.
   - Insertar un `vehicle_valuation` por año modelo (`status = ACTIVE`, `valuation_method = OFFICIAL_TABLE`, `source_column`, `source_value`).
4. Verificar totales (entradas = filas válidas; avalúos = celdas válidas).
5. Marcar versión anterior `SUPERSEDED`, catálogo actual `PUBLISHED` con `approved_by`, `approved_at`, `imported_at`, `file_sha256`.
6. Lote → `PUBLISHED`. Registrar `audit_event`.
7. Si cualquier paso falla → **ROLLBACK total**, lote → `FAILED` con detalle.

### 6.7 Tarifas, calendario, beneficios y sanciones (1.5.5 – 1.5.8)

**Solo muestran lo publicado** (v0.7; decisión 1 de la feature 008). Tarifas, calendario, beneficios y sanciones se declaran en la configuración de jurisdicción de la vigencia (opción 1.5.9; Doc. 03 §5.2). Las opciones 1.5.5 a 1.5.8 no tienen formulario ni carga propios y no registran valores: muestran lo que la feature de cada tabla llena desde la versión publicada. Hasta la v0.6 decía que se registraban por formulario o carga simple; así no hay dos fuentes de la misma regla. Las reglas de abajo son las de las tablas que se llenan:

**Tarifas (`tax.tax_rate`)**

| Regla | Descripción |
|---|---|
| TR‑01 | Por `fiscal_year` + `administration_id` + `vehicle_category`, los rangos `[base_min, base_max]` no se solapan ni dejan huecos; el último rango puede tener `base_max` nulo (∞). |
| TR‑02 | `rate` expresado como fracción (0,015 = 1,5 %), con 6 decimales. |
| TR‑03 | `legal_instrument_id` obligatorio. Al llenarse desde la configuración publicada, depende de que la feature de la opción 1.3 haya registrado las normas (Doc. 03 §5.2). |
| TR‑04 | ~~Opción **“Copiar desde vigencia anterior”**~~ Deja de aplicar en la v0.7: la vigencia nueva se prepara cargando una configuración nueva en la opción 1.5.9; quien la prepara puede partir del archivo de la vigencia anterior, fuera del sistema. |

**Calendario (`tax.tax_calendar`):** `discount_deadline ≤ payment_deadline`; ambas dentro o después de la vigencia; un registro por `taxpayer_group` (p. ej. último dígito de placa) si aplica.

**Beneficios (`tax.tax_benefit`) y sanciones (`tax.penalty_rule`):** soporte normativo obligatorio; intervalos `valid_from/valid_to` sin solapamientos por tipo.

---

## 7. Opción 1.6 — Consultas con filtros y exportación a Excel

### 7.1 Comportamiento común a todas las consultas

- **Filtros** combinables (AND), con chips visibles y botón “Limpiar”.
- **Paginación** del lado servidor (25 / 50 / 100 / 500 filas), ordenamiento por cualquier columna.
- **Búsqueda rápida** de texto libre sobre campos marcados como buscables.
- **Seguridad:** RLS por `administration_id`; el auditor puede ver todas las de su entidad territorial.
- **Exportar a Excel (.xlsx)** de **todo el resultado filtrado** (no solo la página visible):
  - Hoja 1 **“Parámetros”**: nombre de la consulta, filtros aplicados, usuario, fecha/hora, número de registros, hash del catálogo/lote consultado.
  - Hoja 2 **“Datos”**: encabezados en español, fila congelada, autofiltro, columnas monetarias como **número** con formato `#,##0.00`, fechas como fecha real, códigos como texto (para no perder ceros iniciales).
  - Si el resultado supera 1.000.000 filas → se divide en hojas `Datos_1`, `Datos_2`…
  - Hasta 50.000 filas: descarga inmediata. Más de 50.000: **exportación en segundo plano** con notificación y enlace de descarga (vigencia 7 días).
  - Nombre del archivo: `{consulta}_{vigencia}_{aaaammdd_hhmm}.xlsx`.
  - Cada exportación genera `audit_event` con `operation = EXPORT` y los filtros en `new_values`.
- Opción secundaria de exportar a **CSV** (UTF‑8 con BOM, `;`) para volúmenes muy grandes.

### 7.2 1.6.1 Consulta de lotes de importación

**Fuente:** `valuation_import_batch` ⋈ `valuation_catalog` ⋈ `admin_user`

| Filtro | Tipo |
|---|---|
| Vigencia (`fiscal_year`) | Selector múltiple |
| Catálogo / versión | Selector |
| Estado del lote | Múltiple (`UPLOADED`, `VALIDATING`, `VALIDATED`, `APPROVED`, `PUBLISHED`, `REJECTED`, `FAILED`) |
| Rango de fecha de carga / aprobación | Fecha desde–hasta |
| Cargado por / aprobado por | Usuario |
| Nombre de archivo | Texto (contiene) |
| SHA‑256 | Texto exacto |
| Con errores / con advertencias | Sí / No |

**Columnas:** vigencia, catálogo, versión, archivo, SHA‑256 (abreviado), estado, filas totales, válidas, con error, con advertencia, multiplicador, delimitador, codificación, cargado por, fecha carga, aprobado por, fecha aprobación.
**Acciones por fila:** ver detalle, ver filas, ver errores, descargar original (según rol), exportar resumen.

### 7.3 1.6.2 Consulta de filas en staging

**Fuente:** `valuation_import_row`

| Filtro | Tipo |
|---|---|
| Lote | Obligatorio |
| Estado de validación (`VALID`, `WARNING`, `ERROR`) | Múltiple |
| Número de fila desde–hasta | Numérico |
| Código Ministerio, marca, línea, clase | Texto (sobre `normalized_data`) |
| Cilindraje desde–hasta | Numérico |

**Columnas:** fila origen, estado, código, marca, línea, clase, cilindraje, n.º años modelo, rango de años, valor mínimo/máximo, n.º errores, n.º advertencias.
**Detalle:** vista lado a lado `original_data` vs `normalized_data`.
**Excel:** opción “Formato ancho” (una columna por año modelo, como el archivo original) o “Formato largo” (una fila por referencia × año modelo).

### 7.4 1.6.3 Consulta de errores y advertencias

**Fuente:** `valuation_import_error` ⋈ `valuation_import_row`

| Filtro | Tipo |
|---|---|
| Lote | Obligatorio |
| Severidad | `ERROR` / `WARNING` / `INFO` |
| Código de error | Múltiple (catálogo de §6.5) |
| Campo | Selector |

**Columnas:** fila origen, código, severidad, campo, descripción, valor original del campo, código Ministerio, marca, línea.
**Vista agregada:** conteo por código de error y severidad (gráfico de barras + tabla).
**Excel:** hoja “Resumen por código” + hoja “Detalle”. Pensado para devolver al proveedor de datos o corregir el archivo.

### 7.5 1.6.4 Consulta de catálogo publicado (avalúos)

**Fuente:** `vehicle_valuation` ⋈ `valuation_catalog_entry` ⋈ `valuation_catalog` ⋈ `vehicle_reference`

| Filtro | Tipo |
|---|---|
| Vigencia | Obligatorio (por defecto la actual) |
| Versión | Por defecto la `PUBLISHED`; permite `SUPERSEDED` |
| Clase de vehículo | Múltiple |
| Marca | Autocompletar, múltiple |
| Línea | Autocompletar (dependiente de marca) |
| Cilindraje desde–hasta | Numérico |
| Año modelo desde–hasta | Numérico |
| Avalúo desde–hasta | Monetario |
| Combustible, servicio, carrocería | Múltiple |
| Código Ministerio | Texto exacto o lista pegada |
| Estado del avalúo | `ACTIVE` / otros |

**Columnas:** vigencia, versión, código Ministerio, clase, marca, línea, cilindraje, carrocería, combustible, servicio, año modelo, avalúo comercial, valor fuente, columna fuente, fila fuente, resolución (número y fecha).
**Excel:** formato largo (por defecto) o ancho (pivot por año modelo).

### 7.6 1.6.5 Comparativo entre vigencias / versiones

**Entradas:** vigencia/versión A, vigencia/versión B, mismos filtros de §7.5, umbral de variación (%).
**Resultado por (código Ministerio, año modelo):** avalúo A, avalúo B, diferencia, variación %, estado (`ALTA`, `BAJA`, `SIN_CAMBIO`, `VARIACION > umbral`).
**Excel:** hojas “Altas”, “Bajas”, “Variaciones”, “Resumen por clase”.
Uso típico: soporte de la aprobación (§6.6) y control de calidad.

### 7.7 1.6.6 Consulta de tarifas y calendario

Filtros: vigencia, administración, categoría de vehículo, grupo de contribuyente. Columnas: rango mínimo/máximo, tarifa %, norma, vigencia desde/hasta; fechas de descuento y vencimiento. Exportación con el mismo patrón.

---

## 8. Auditoría del módulo

| Evento | `entity_name` | Datos registrados |
|---|---|---|
| Crear vigencia / cambiar estado | `tax.administration_fiscal_year` (`entity_id`: el `id` de su fila) | año, estado anterior/nuevo |
| Crear catálogo | `valuation.valuation_catalog` | vigencia, versión, norma |
| Cargar archivo | `valuation.valuation_import_batch` | nombre, SHA‑256, parámetros |
| Validar | idem | totales, errores por código |
| Aprobar / rechazar | idem | usuario, motivo, advertencias aceptadas |
| Publicar | `valuation.valuation_catalog` | n.º entradas, n.º avalúos, versión reemplazada |
| Exportar | consulta | filtros, n.º filas, formato |
| Descargar original | `documents.document` | usuario, fecha |

**Eventos de la opción 1.5.9** (v0.7; criterios 008-46 y 008-47 de la feature 008). Todos con `entity_name` = `jurisdiction.jurisdiction_config` y `entity_id` = el `id` de la versión, y con la vigencia, la versión, el usuario, la administración, el estado anterior y el nuevo, el instante y el `correlation_id`. El intento rechazado es la excepción: no cambia ningún estado, y si no hay versión (por ejemplo, un archivo que el cargador rechaza) su `entity_id` es nulo. Los datos van acotados: totales y referencias, no listas completas, ni el original, ni los hallazgos.

| Evento | Datos registrados además |
|---|---|
| Cargar | — (estado *Cargada*) |
| Validar | totales de hallazgos por clase y por código |
| Aprobar | número de marcas y la referencia al resultado aprobado |
| Rechazar / anular | motivo |
| Publicar | versión reemplazada, si la hay |
| Reemplazar | la versión que la reemplaza |
| Descargar original | — |
| Intento rechazado (`CG-01`, o `CG-06` dentro del tope duro) | código, motivo y SHA‑256 del archivo, si lo hay; la operación no cambia nada |

Todos con `correlation_id` común por operación para reconstruir la secuencia.

---

## 9. Criterios de aceptación (casos de prueba mínimos)

| # | Caso | Resultado esperado |
|---|---|---|
| CA‑01 | Cargar CSV UTF‑8 con BOM y `;` | Se detecta BOM y delimitador; vista previa correcta |
| CA‑02 | Cargar CSV con valores en miles y multiplicador 1000 | Avalúos normalizados × 1000; sin advertencias `R009` |
| CA‑03 | Mismo archivo con multiplicador 1 por error | Advertencias `R009` masivas; aprobador puede rechazar |
| CA‑04 | Archivo con código duplicado | `R002`, lote no aprobable |
| CA‑05 | Cargador intenta aprobar su propio lote | Acción bloqueada y auditada |
| CA‑06 | Publicar lote aprobado | Entradas y avalúos creados; versión anterior `SUPERSEDED` |
| CA‑07 | Forzar fallo a mitad de publicación | Rollback total, ningún registro parcial, lote `FAILED` |
| CA‑08 | Volver a publicar el mismo SHA‑256 en la misma vigencia | Bloqueado (`F003`) |
| CA‑09 | Publicar versión 2 con liquidaciones ya emitidas en v1 | Liquidaciones conservan su `valuation_id` de v1 |
| CA‑10 | Consulta de catálogo con filtros marca + año modelo y exportar | Excel con hoja Parámetros y Datos; montos numéricos; códigos como texto |
| CA‑11 | Exportación > 50.000 filas | Proceso en segundo plano y notificación |
| CA‑12 | Usuario de otra administración consulta lotes | No ve registros ajenos (RLS) |
| CA‑13 | Tarifas con rangos solapados | Rechazo con `TR‑01` |
| CA‑14 | Habilitar liquidación con checklist incompleto | Botón inhabilitado, lista de faltantes |

---

## 10. Ajustes sugeridos al modelo de datos

Detectados al diseñar este módulo (no rompen el ERD, lo complementan):

1. `valuation_import_batch`: agregar `header_row_number SMALLINT`, `column_mapping JSONB` (plantilla de mapeo), `rejection_reason TEXT`, `warnings_acknowledged BOOLEAN`, `correlation_id VARCHAR(80)`.
2. `valuation_catalog`: agregar `administration_id UUID NULL` (si alguna administración maneja tablas propias), `superseded_by UUID FK`, `published_at TIMESTAMPTZ`; definir catálogo de estados (`DRAFT`, `PUBLISHED`, `SUPERSEDED`, `DISCARDED`).
3. Índices únicos:
   - `UNIQUE (fiscal_year) WHERE import_status = 'PUBLISHED'` en `valuation_catalog` (más `administration_id` si aplica).
   - `UNIQUE (catalog_id, ministry_reference_code)` en `valuation_catalog_entry`.
   - `UNIQUE (catalog_entry_id, model_year)` en `vehicle_valuation`.
   - `UNIQUE (import_batch_id, source_row_number)` en `valuation_import_row`.
4. Nueva tabla de apoyo `valuation.export_job` (id, usuario, consulta, filtros JSONB, estado, filas, `storage_key`, `expires_at`) para exportaciones en segundo plano.
5. Tabla de catálogos de dominio (`ref.domain_value`) para estados, clases, combustibles, servicios y códigos de error, evitando textos libres.
6. `tax.tax_rate`: restricción de exclusión (`EXCLUDE USING gist`) sobre `numrange(base_min, base_max)` por vigencia/administración/categoría.

---

## 11. Pendientes por confirmar con el equipo

1. ~~Layout real del anexo del Ministerio~~ **Resuelto en el Doc. 03 §3** (XLSX, miles de pesos, llave CTR, columnas 2001‑2025).
2. Fuente normativa y forma de carga de **rangos y tarifas** por vigencia en la jurisdicción (nacional vs. departamental/distrital).
3. Tratamiento de **vehículos sin referencia en la tabla** (homologación por similar, `similar_valuation_id`): se diseñará en el módulo 2.6.
4. Umbrales de las advertencias `R009`, `R012` (valores por defecto propuestos; parametrizables en 1.8).
5. **Vigencias de años anteriores.**
   - **Resuelto para la creación (feature 007, enmienda 4, v0.6):** se admiten vigencias de 2002 al año siguiente al año en curso, para liquidarlas en LIV, y las crea el `ADMIN_SISTEMA` como cualquier otra (V‑02 y V‑05, §5). El control que compensa es la doble firma de la habilitación (V‑03). Es una propuesta pendiente de revisión jurídica.
   - **Sigue abierto para la cartera:** desde qué vigencia se migran saldos y cómo se relaciona con las vigencias de LIV (si un año tiene saldos migrados y vigencia en LIV, cuál origen prevalece: pendiente 28 del Doc. 05). Lo decide la feature de la opción 5.1 (apertura de cartera histórica, Fase 5) antes de cargarlos; la primera vigencia de cartera, `cartera_historica.vigencias_desde`, está en `PENDIENTE` en la configuración de Ipiales.
6. Tecnología de exportación (generación servidor con librería xlsx en streaming) y política de retención de los archivos exportados.
7. **Cierre y reapertura de la vigencia (V‑04):** quién cierra una vigencia y cuándo, a qué estado vuelve una reapertura y quién la autoriza. Se le pregunta al responsable funcional y lo necesita la feature de la opción 1.5.1, que implementa el cierre.
8. **Estado de la vigencia y catálogos nacionales:** con el estado por administración, lo decide la feature de cada opción 1.5.x:
   - qué estados admiten cargar cada tabla (V‑04, §6.2);
   - cómo se lee «vigencia no cerrada» para un catálogo o una tabla nacional (`administration_id` nulo);
   - si publicar una versión nacional devuelve a *En preparación* la vigencia *Lista* de cada administración.

   **Para la 1.5.9 (v0.7; decisión 9 de la feature 008):** la configuración es de cada administración, así que la pregunta nacional no aplica. Solo se carga y se publica con la vigencia *En preparación*. Al cargar, una *Planeada*, *Lista* o *Habilitada* da `CJC-01` (Doc. 03 §5.3) y una *Cerrada*, V‑04; al publicar, una vigencia que ya no está *En preparación* da `CJC-04` con el motivo `FISCAL_YEAR_NOT_IN_PREPARATION`. Cargar y publicar con la vigencia *Lista* o *Habilitada*, y si publicar una versión nueva devuelve la vigencia a *En preparación*, lo decide la feature de la opción 1.5.1, junto con esa transición.
9. **Retiro de una vigencia que no se puede liquidar (v0.6, E4‑7):** una vigencia no se borra y el diagrama de §5 no tiene anulación; con años de 2002 en adelante, una vigencia puede resultar no liquidable (por ejemplo, si jurídica descarta un rango por la prescripción, la firmeza o la competencia; Doc. 02 §12, pendiente 7) y quedaría para siempre en *Planeada* o *En preparación*. Se aceptan esas vigencias permanentes por ahora. Cómo se retira una, sin borrarla, lo decide la feature de la opción 1.5.1, junto con el cierre y la reapertura (pendiente 7).

---

## 12. Siguiente entrega propuesta

- Módulo 2.6 — Homologación vehículo ↔ avalúo por vigencia.
- Módulo 3 — Reglas de cálculo de la liquidación (base gravable, tarifa, proporcionalidad de meses, descuentos, redondeo) y liquidación masiva.

---

## 13. Cambios aplicados a otros documentos

**Versión 0.7** (feature 008, que lleva al repositorio la opción 1.5.9):

| Documento | Sección | Cambio |
|---|---|---|
| ERD | Encabezado, esquema `jurisdiction`, relaciones de `ledger`, notas de `tax`, `documents` y `ledger`, esquemas técnicos (las matrices de permisos de este documento) y checklist previo a Flyway (versión 2.5) | Esquema funcional nuevo `jurisdiction` con `jurisdiction.jurisdiction_config` (reemplaza a `core.jurisdiction_config`); la FK de `ledger.tax_obligation`; las tablas que se llenarán desde lo publicado; autorización de migrar la tabla con el checklist abierto (H2‑1); de 80 a 81 tablas |
| 03 | Encabezado (versión 0.6), §5.2 a §5.6, §7, §8 y §9 | Ciclo de vida con *Rechazada* y *Anulada* y los códigos `CJC-01` a `CJC-04`; CJ17 y CJ18 y el alcance de las demás reglas; la publicación guarda la copia inmutable; cada configuración es completa; la tabla nueva; las modalidades solo cambian por la 1.5.9 |
| 05 | Encabezado (versión 0.3), §5.1, §10 y §14 | Las sanciones se leen de la configuración publicada; la opción 1.5.8 solo las muestra y `tax.penalty_rule` la llena la feature que la cree; el encabezado cita el ERD 2.5 |
| `AGENTS.md` | §3.1, §5.2 y §5.3 | ERD 2.5 con 81 tablas en 10 esquemas funcionales, Doc. 05 v0.3 y el registro del Doc. 03 §7; `ADMINISTRACION_DIRECTA`; la ruta del multiplicador; el resumen del validador, CJ01 a CJ18; los prefijos `CG` y `CJC` |

No cambian el Doc. 04, los YAML de `anexos/` ni el glosario. El Doc. 02 no cambia de regla (su LQ‑E03 se ajusta en su próxima versión; Doc. 03 §7). La constitución (`spec/constitution/`) cita todavía el validador CJ01–CJ16: la ajusta el orquestador de la feature 008.

**Versión 0.6** (feature 007, enmienda 4: vigencias de 2002 al año siguiente al año en curso, en cualquier orden):

| Documento | Sección | Cambio |
|---|---|---|
| ERD | Encabezado y descripción de `tax.fiscal_year` (versión 2.4) | El modelo no cambia (80 tablas): la descripción dice que V‑05 fija el límite inferior del año que se puede crear, y una nota dice que el comentario de la migración `V202611131000` quedó desactualizado y no se edita porque está aplicada |
| 02 | Encabezado (versión 0.4) y §12, pendiente 7 | No hay prerrequisito nuevo (`LQ‑P01` a `LQ‑P04` y §B.3 no cambian). El responsable funcional decidió el 2026-11-16 que se liquidan vigencias anteriores sin exigir un concepto jurídico previo (la pregunta de origen del pendiente 7), como propuesta pendiente de revisión jurídica. El pendiente no se reduce: la prescripción, la firmeza y la competencia, los intereses y las sanciones, las tasas de usura, el año con una obligación migrada y la imputación a la más antigua primero siguen abiertos, sin bloquear nada en la feature 007 |
| 05 | Encabezado (versión 0.2) y §11, pendiente 28 | Pendiente nuevo: un año con saldos migrados en la 5.1 y vigencia en LIV, cuál origen prevalece (CH‑02 y OB‑01 ya impiden la obligación doble) |
| `AGENTS.md` | §3.1 | ERD, versión 2.4; Doc. 05, borrador (v0.2) |

No cambian el Doc. 03, el Doc. 04 (su efecto, la imputación a la más antigua primero, va como pendiente del Doc. 02), los YAML de `anexos/`, el glosario ni la constitución.

**Versión 0.5** (feature 007, que lleva al repositorio las vigencias fiscales por administración):

| Documento | Sección | Cambio |
|---|---|---|
| ERD | Encabezado, esquema `tax` y checklist previo a Flyway (versión 2.3) | `tax.fiscal_year` queda con `year`, `starts_on` y `ends_on` (con `CHECK` y un rango técnico de años, 1999 a 2100) y pierde `status` y `assessments_enabled`; nueva `tax.administration_fiscal_year` con su RLS y sus permisos de `liv_app`; excepción H2‑2 a CC‑01 (fechas y rango de años en la base de datos); nota de las FK futuras hacia el año y hacia la vigencia; autorización de migrar las dos tablas con el checklist abierto (H2‑1); de 79 a 80 tablas |
| 02 | Encabezado (versión 0.3), LQ‑P01 y diagrama de §B.2 | La liquidación exige la vigencia de la **administración** (`tax.administration_fiscal_year`: `assessments_enabled` y estado `HABILITADA`), no la del año nacional |
| `AGENTS.md` | §3.1 | ERD con 80 tablas, versión 2.3 |

No cambian el Doc. 03 (el ajuste de su §5.2, la sección `vigencia` de la configuración de jurisdicción, es de la feature de la opción 1.5.9), el Doc. 05 (la feature de su opción 5.1 hereda el pendiente 5 de §11 de este documento) ni la matriz de consulta de §4.1: los permisos nuevos de la opción 1.4 están en §5.
