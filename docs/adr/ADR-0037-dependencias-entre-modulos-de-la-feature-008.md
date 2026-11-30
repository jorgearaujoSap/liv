# ADR-0037 · Dependencias entre módulos de la feature 008: `tax → jurisdiction`, `jurisdiction → core`, `jurisdiction → platform`, `jurisdiction → shared` y `audit → jurisdiction`

- **Estado:** Propuesto
- **Fecha:** 2026-11-30
- **Decisores:** responsable del proyecto, que aprobó la decisión en la H1 de la feature 008 (decisión 16, 2026-11-16) y, en su H2 (2026-11-17), la flecha `jurisdiction → core` entre los documentos que el plan cambia de más (plan, «H2» y «Documentos que cambian») y la redacción de este ADR (H2‑11); la acepta en la H3 del PR que agrega este ADR (equipo de una persona, `AGENTS.md` §4.3)
- **Documentos relacionados:** `spec/features/008-configuracion-jurisdiccion/spec.md` (decisiones 1, 16 y 23; criterios 008-26, 008-38, 008-42, 008-43 y 008-46); `spec/features/008-configuracion-jurisdiccion/plan.md` («Enfoque», H2‑11, H2‑24, C4, C5a, C7 y C8); `docs/arquitectura/01` §3.1 y §3.2; `docs/funcional/01` §6.1 (punto 9); ADR 0002, 0003, 0008, 0025, 0035 y, propuesto en la misma rebanada, 0038

## Contexto

La feature 008 (opción 1.5.9) trae el primer código del módulo `jurisdiction`, que es hexagonal completo (`docs/arquitectura/01` §3.1 y §4.1), con los impulsores D2 (ninguna regla tributaria en el código), D7 (segregación), D8 (aislamiento territorial) y D10 (auditoría total) del doc. 00 §2. La regla del `docs/arquitectura/01` §3.2 dice que una dependencia nueva entre módulos exige un ADR, y que solo valen las flechas que aprobó un ADR y que comprueba `ModularityTest`. La feature necesita:

- **La seguridad y el motor de ingesta.** `jurisdiction` usa `@RequiresPermission`, `CurrentUser`, el contexto de la administración y las piezas comunes del motor de ingesta (ADR 0038), que son de `platform`.
- **Los errores de negocio.** El dominio de `jurisdiction` rechaza con su código (`CG-01`, `CG-02`, `CJC-01`…) y con «no existe», con `shared.RuleViolation` y `shared.NotFound` (ADR 0035).
- **La vigencia.** La carga y la publicación necesitan la vigencia de la administración (si existe, su estado y sus fechas; 008-06 y 008-39, CJ17). La vigencia es de `tax`, y `tax` ya depende de `jurisdiction` en la figura (punto 9 de la lista de preparación): si `jurisdiction` leyera a `tax`, se cerraría un ciclo.
- **La entidad territorial.** CJ17 compara el DANE y el tipo del archivo con la entidad territorial de la administración (008-26), que es de `core`. La flecha `jurisdiction → core` ya está en la figura del §3.2, pero la decisión 16 no la nombraba y `ModularityTest` no la admite.
- **El punto 9.** La lista de preparación de `tax` debe saber si la vigencia tiene una versión publicada (008-43; Doc. 01 §6.1).
- **La auditoría.** Debe ser automática (`docs/arquitectura/02` §9), con el patrón del ADR 0025: el módulo publica eventos en su paquete raíz y `audit` los escucha.

## Opciones consideradas

**La vigencia**

1. **`jurisdiction` llama a `tax`.** Con `tax → jurisdiction` (punto 9) forma un ciclo, prohibido por el §3.2.
2. **`jurisdiction` lee las tablas de `tax`.** Rompe «un módulo, un esquema» (ADR 0003) y la regla de usar otro módulo solo por su paquete raíz.
3. **`jurisdiction` define un puerto en su paquete raíz y `tax` lo implementa** (decisión 16). Solo existe `tax → jurisdiction`, que la figura ya tiene: el sentido de la dependencia se invierte sin ciclo.

**El punto 9**

4. **`jurisdiction` implementa el puerto `PreparationItemCheck` de `tax`.** Crea `jurisdiction → tax`, otro ciclo.
5. **`tax` implementa el punto 9 en su `infrastructure`, con una fachada del paquete raíz de `jurisdiction`** (ADR 0035, opción 13). Usa la misma flecha `tax → jurisdiction`.

**La entidad territorial**

6. **El DANE y el tipo en el contexto de la sesión.** Mezcla datos de negocio con la seguridad de `platform` y no los tiene una prueba del dominio.
7. **Una fachada de `core` en su paquete raíz**, que `jurisdiction` consulta. La flecha ya está en la figura.

**La auditoría**

8. **`jurisdiction` llama a `audit`.** Crea `jurisdiction → audit` y obliga a cada caso de uso a acordarse de auditar (ADR 0025, opción 3).
9. **`jurisdiction` publica eventos y `audit` los escucha.** Cuesta la flecha `audit → jurisdiction`, y nadie depende de `audit`.

## Decisión

Opciones 3, 5, 7 y 9.

**Flechas.**

| Flecha | Motivo | En la figura | En `ModularityTest` |
|---|---|---|---|
| `jurisdiction → platform` | `@RequiresPermission`, `CurrentUser`, el contexto de la administración y las piezas comunes del motor de ingesta, por la interfaz con nombre que fija el ADR 0038 | **Nueva** | **Nueva** |
| `jurisdiction → shared` | `RuleViolation` y `NotFound` (ADR 0035) | **Nueva** | **Nueva** |
| `jurisdiction → core` | La fachada `AdministrationTerritory` del paquete raíz de `core`: el DANE y el tipo de la entidad territorial de la administración, para CJ17 (H2‑11) | Ya estaba | **Nueva** |
| `tax → jurisdiction` | `tax` implementa el puerto `FiscalYearDirectory` y usa la fachada `PublishedJurisdictionConfigs` en el punto 9 | Ya estaba | **Nueva** |
| `audit → jurisdiction` | `audit` escucha los eventos de la configuración, publicados en el paquete raíz de `jurisdiction`, como `audit → tax` (ADR 0035) | **Nueva** | **Nueva** |

- **`FiscalYearDirectory`:** un puerto del paquete raíz de `jurisdiction` con las vigencias de la administración (si existen, su estado y sus fechas). Lo implementa `tax/infrastructure` con su repositorio de vigencias, bajo el RLS de la administración.
- **`PublishedJurisdictionConfigs`:** una fachada del paquete raíz de `jurisdiction` que devuelve el identificador de la versión publicada por administración y vigencia (008-42), bajo el RLS de la administración. La usa `tax/infrastructure` para implementar el punto 9 (`PreparationItemCheck`; 008-43), y la usarán después la liquidación y la obligación (el `jurisdiction_config_id`).
- **`AdministrationTerritory`:** una fachada nueva del paquete raíz de `core`, de solo lectura, con tipos del JDK (el DANE y el tipo como texto, y «no existe» como vacío, no con `shared.NotFound`), para que `core` no dependa de `shared`.
- **La administración sale siempre del contexto de la administración** (`docs/arquitectura/02` §5.1; 008-44): la de la sesión en la API y la del trabajo en un proceso en segundo plano. Las tres leen la de ese contexto, o comprueban que la que reciben es esa. Así CJ17 no puede comparar el archivo con la entidad de otra administración, y las pruebas de cada una cubren el caso de otra administración.
- **Eventos:** `jurisdiction` publica en su paquete raíz los eventos de la carga, la validación, la aprobación, el rechazo, la anulación, la publicación, el reemplazo y la descarga del original (008-46), por el registro persistente de eventos (ADR 0008). Llevan solo tipos del JDK, como los de `tax` (ADR 0035), así que `audit` no necesita una flecha hacia `shared`. El intento rechazado lo publica `platform` (`IngestionAttemptRejected`, ADR 0038), y `audit` ya depende de `platform` (ADR 0025).
- **Lo que no se permite:**
  - nadie depende de `audit`;
  - `jurisdiction` no depende de `tax`;
  - **el dominio de `jurisdiction` solo depende de sí mismo, de `shared` y del JDK**: ni de `platform`, ni de `core`, ni del paquete raíz de su propio módulo, ni de bibliotecas como Jackson. Lo comprueba una regla de ArchUnit como lista blanca exacta: `..liv.jurisdiction.domain..`, `..liv.shared..` y `java..` (plan, B1). Los tipos del paquete raíz (los de `FiscalYearDirectory`, los eventos) los traduce la capa `application` a tipos del dominio. El validador CJ02 a CJ18 y el agregado de la versión son dominio puro; el cargador y CJ01 son adaptadores en `infrastructure` (plan, «Enfoque»);
  - las interfaces del motor que define `platform` las implementa `jurisdiction` en su `application` o su `infrastructure`, nunca en `domain`.
- **`jurisdiction → documents`**, que la figura ya tiene, **no** se usa en esta feature: la publicación no llena `documents.legal_instrument` (decisión 1). La propuesta es que la feature de la opción 1.3 lo haga con la fachada de `documents`; lo confirma esa feature con su ADR.
- **Claves foráneas entre esquemas.** El modelo aprobado (H2‑2; ERD 2.5) tiene la FK (`administration_id`, `fiscal_year`) de `jurisdiction.jurisdiction_config` a `tax.administration_fiscal_year`, y la obligación (`ledger.tax_obligation`, Módulo 4) tendrá una FK hacia `jurisdiction.jurisdiction_config`. A diferencia del ADR 0025, donde la FK de `audit` hacia `core` acompañaba una dependencia de código, aquí la FK **no es una flecha de módulo**: ninguna clase de `jurisdiction` usa a `tax`, y `ModularityTest` mide el código. La integridad entre esquemas la pide el aislamiento (D8: FK que no mezclan administraciones). La condición es que la migración que crea una FK tenga una versión posterior a la de la tabla a la que apunta. Hoy no hay un ciclo de FK entre `tax` y `jurisdiction`; si una feature lo creara, tampoco sería una flecha de módulo, y lo declara en su modelo. **Es una regla de arquitectura nueva** (`docs/arquitectura/01` §3.2) y la aprueba la persona al aceptar este ADR.

**Cómo se verifica.** `ModularityTest` admite cada flecha junto con el código que la crea, en la implementación de la feature 008 (`tasks.md` fija el PR de cada una). Al terminar:

- `jurisdiction` depende de `core`, `platform` y `shared`;
- `tax` depende de `jurisdiction`, `platform` y `shared`;
- `audit` depende de `core`, `platform`, `tax` y `jurisdiction`;
- nadie depende de `audit`;
- los que dependen de `shared` son exactamente `platform`, `tax` y `jurisdiction`.

## Consecuencias

- **Positivas:**
  - el grafo sigue acíclico: `tax` lee la configuración publicada y `jurisdiction` lee la vigencia sin que ninguno de los dos dependa del otro en los dos sentidos;
  - el dominio de `jurisdiction` es Java puro, así que el validador se prueba con árboles escritos a mano;
  - la auditoría de la 1.5.9 es automática, con el mismo patrón de `core` y `tax`.
- **Negativas o costos:**
  - tres flechas nuevas en la figura y cinco en `ModularityTest`;
  - el puerto `FiscalYearDirectory` vive en `jurisdiction` pero lo implementa `tax`: un cambio de la vigencia (por ejemplo, la feature 1.5.1) puede tocar los dos módulos;
  - `core` gana una fachada pública que antes no tenía;
  - **la feature de la opción 1.5.1 hereda una obligación:** la publicación comprueba que la vigencia sigue *En preparación* sin bloquear su fila (008-39), porque hoy ninguna transición sale de ese estado. Cuando la 1.5.1 agregue esas transiciones, debe coordinarlas con la ingesta: tomar el mismo bloqueo de la vigencia que la carga y las transiciones de la configuración (ADR 0038), o que el puerto ofrezca una lectura con bloqueo;
  - el ADR 0038 fija la interfaz con nombre del motor que usa la flecha `jurisdiction → platform`: si no se aceptara, esa flecha cubre solo la seguridad y el contexto.
- **Qué cambia en el repositorio:**
  - la tabla del doc. 00 §6, con la fila 0037;
  - el `docs/arquitectura/01`: la figura del §3.2 con las flechas nuevas y su nota, la nota 1 del §3.1 (el esquema `jurisdiction` deja de ser una propuesta) y su versión; el glosario del §15 lo actualiza el orquestador de la feature;
  - en el *backend* (feature 008): `FiscalYearDirectory`, `PublishedJurisdictionConfigs` y `AdministrationTerritory`, la regla de ArchUnit del dominio de `jurisdiction` y las comprobaciones de `ModularityTest`;
  - las reglas de trabajo, la constitución y los ADR 0025 y 0035 no cambian.
