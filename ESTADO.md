# Estado del proyecto

> **Última actualización:** 2026-11-27
> **Regla:** este archivo se actualiza al arrancar o cerrar una feature, con las decisiones del equipo, el estado de Figma y los próximos pasos, y con una línea de la bitácora por cada ajuste de la raíz (`AGENTS.md` §7). El avance de las rebanadas lo lleva el *Project* de GitHub, y sus PR no tocan este archivo (ADR 0040).
> **Estados usados:** ✅ Hecho · 🔄 En curso · ⏳ Pendiente · ⛔ Bloqueado

---

## 1. Resumen

| Tema | Estado |
|---|---|
| Fase actual | **Fase 0 — Fundaciones: cerrada el 2026-11-12** (ADR 0031). En curso la **Fase 1 — Tablas base y configuración**: la feature 007 · Vigencias fiscales (1.4) se cerró el 2026-11-16. La **002 · Publicación automática de `liv-components`** se cerró el 2026-11-20, la primera feature con el método nuevo (`liv-components` 0.5.1 la publicó el *workflow*); la 008 · Configuración de jurisdicción (1.5.9) se retoma |
| Método de trabajo | ✅ **SDD por rebanadas verticales** desde el 2026-11-18 (ADR 0040 y 0041): spec corta por feature con una sola aprobación (H1), backlog de rebanadas en GitHub Issues y en el *Project* `liv-project`, que mantiene el agente; revisión adversarial solo en las zonas rojas, las reglas con código y los documentos funcionales, y prueba primero solo en el código de las reglas con código y los casos *golden* (`AGENTS.md` §4) |
| Código | ✅ Fase 0 cerrada (ADR 0031). Pruebas *golden* de la liquidación y de la cuenta corriente escritas en rojo (feature 006). La feature 001 está hecha de punta a punta: API y BFF con inicio de sesión, permisos, sesión y auditoría; frontend con el inicio de sesión, el menú y las pantallas; `liv-components` 0.5.0 publicada en npm, y pruebas de navegador en local. Primera funcionalidad de negocio: la opción 1.4 (vigencias fiscales, feature 007), con su esquema `tax`, su API, su auditoría y sus pantallas |
| Documentación funcional (01–05, ERD) | ✅ Existente (insumo del proyecto). El Doc. 05 (Módulo 5, cartera) entró con la feature 005 (2026-11-11) |
| Arquitectura (00–05) | ✅ **Aprobada** el 2026-11-01: ADR 0001–0020 aceptados sin ajustes (Java 21 LTS en lugar de 25); ADR 0021 (backend con Maven y la base del equipo) y ADR 0022 (librería como proyecto `ui/` publicado en npm) aceptados el mismo día |
| Diseño en Figma | 🔄 Estilos, hoja de fundamentos, variables de espaciado y radios, 40 iconos (`plus` y `circle` con la feature 007) y logotipo hechos; 20 componentes y 15 pantallas de la feature 001 (versión 2, rediseñada) aprobados por el responsable funcional (2026-11-01) |
| Decisiones del equipo | ✅ 8 de 10 decididas; P6 espera a la entidad y P7 es provisional (§5) |

### Trabajo en curso

El avance de cada rebanada está en el *Project* [`liv-project`](https://github.com/users/jorgearaujoSap/projects/1), que mantiene el agente (ADR 0041). Aquí solo va qué feature está en construcción y qué arranque se prepara.

| Feature | Estado | Siguiente paso |
|---|---|---|
| **002 · Publicación automática de `liv-components`** | ✅ Hecha el 2026-11-20 (H1 del 2026-11-19, PR #228; construida en los PR #234, #235, #237, #238, #240, #241, #242 y #243). `liv-components` 0.5.1 la publicó el *workflow* con la aprobación de una persona, procedencia y la etiqueta `ui-v0.5.1`; ADR 0042 aceptado, sin publicación a mano | Nada de la feature. El ADR 0043 (aprobar desde el chat, #244) se integró en los PR #245 y #246. Quedan dos puntos sin decidir, en §6: la *release* `ui-v0.5.1` marcada «Latest» y el modo local de `release:check` |
| **008 · Configuración de jurisdicción (1.5.9)** | 🔄 **En construcción por rebanadas** desde el 2026-11-27. Spec (H1), diseño en Figma y decisiones H2‑1 a H2‑24 aprobados con el método anterior; sus 78 tareas se reagruparon en 10 rebanadas (R0, R1, R2a a R2c, R3 a R6 y el cierre), con sus *issues* #251 a #260 y la tabla «Rebanadas» de `spec.md` | Preparar con el nivel alto el detalle de R0 y R1 y, con el visto bueno de la persona, moverlas a «Lista». Agregar los *issues* al *Project* `liv-project` si no entraron solos |

#### Plan anterior de la 008 (ADR 0033, referencia)

Esta tabla describe la 008 con oleadas y tareas. Se conserva como referencia para convertirla en rebanadas y ya no se actualiza. La guía de abajo sí está al día con el método nuevo.

| Tarea | Proyecto | Sesión / rama | Depende de | Estado | Espera de la persona |
|---|---|---|---|---|---|
| Spec (H1) | raíz | `f008-spec`, PR #217 | — | ✅ Aprobada el 2026-11-16; 48 criterios; enmiendas 1 y 2 en la H2 | — |
| Diseño en Figma | Figma | `f008-figma` | Spec (H1) | ✅ Aprobado el 2026-11-16: 4 pantallas y el historial, 28 marcos, `Checkbox`, `TextArea`, `FileField`, `Tab` y 4 iconos | — |
| Plan (H2) | raíz | `f008-plan`, PR #218 | Spec (H1) y diseño | ✅ Aprobado el 2026-11-17: 37 PR en seis oleadas (el plan habla de 38; véase `tasks.md`, «Puntos del plan…», punto 6), H2‑1 a H2‑24 | — |
| Tareas | raíz | `f008-tareas`, PR #220 | Plan (H2) | ✅ Integradas el 2026-11-17: T1 a T78 en 37 PR y seis oleadas | Confirmar los «Puntos del plan que estas tareas interpretan» de `tasks.md`, sobre todo el 1 (orden de C10) |
| Oleada 1 · R1, R2a y R2b (documentos y ADR 0036 a 0039) | raíz | — | Tareas | ⏳ Siguiente paso | Aprobar R1 como responsable funcional y aceptar los cuatro ADR en la H3 |
| Oleada 2 · B1, C2a y C2b; U1 y U2 | `backend/`, `ui/` | — | R1 y R2b | ⏳ Pendiente | Integrar C2a y esperar la *release* `contract-jurisdiction-v1.0.0` antes de C2b |
| Oleada 3 · B2 a B8; U3 y U4; F0 y F1 | `backend/`, `ui/`, `frontend/` | — | Ola 2 | ⏳ Pendiente | Publicar `liv-components` 0.6.0 en npm después de U4; F0 no empieza antes |
| Oleada 4 · C1a, C1b, C3, C9 y C4; F2 y F4a | `backend/`, `frontend/` | — | Ola 3 | ⏳ Pendiente | — |
| Oleada 5 · C5a a C8; F3, F4b y F5; E1 en rojo | `backend/`, `frontend/`, `e2e/` | — | Ola 4 | ⏳ Pendiente | — |
| Oleada 6 · C10, validación en local (T74) y corrida de E1 | `backend/`, `e2e/` | — | Ola 5 | ⏳ Pendiente | Acompañar T74 y aprobar las capturas de `e2e/` |

### Cómo continuar la feature 008 (guía de traspaso)

Esta guía es para quien retome la 008 sin el historial de las sesiones anteriores, sea una persona o un agente. Todo lo necesario está en el repositorio y en el *Project* [`liv-project`](https://github.com/users/jorgearaujoSap/projects/1). Está al día el 2026-11-20.

**Dónde está la 008 hoy:**
- la spec (H1), el diseño en Figma y el plan, con las decisiones H2‑1 a H2‑24, están aprobados con el método anterior (ADR 0033);
- todavía no tiene código, ni *issues* `feature:008`, ni tabla de rebanadas en `spec.md`.

Desde el ADR 0040 se construye por **rebanadas verticales**. La spec, el diseño y las decisiones se conservan tal cual. Las 78 tareas de `tasks.md`, con su mapa de 37 PR en seis oleadas, son la materia prima para armar las rebanadas, no un plan que se sigue al pie de la letra.

**Vocabulario mínimo:**
- **H1 y H3:** las aprobaciones de la persona. La H1 aprueba la spec y la H3 revisa e integra cada PR. Entre las dos, la persona da en el chat el visto bueno que pasa cada rebanada a «Lista» (`AGENTS.md` §4.2). La H2 del método anterior ya no existe, pero sus decisiones H2‑1 a H2‑24 siguen vigentes.
- **Rebanada:** una pieza que atraviesa datos, API y pantalla y se ve funcionando en local. La primera es el **esqueleto**: el camino más delgado de punta a punta de la 1.5.9.
- **T1 a T78:** las tareas de `tasks.md`.
- **R1, R2a, B1, C2a, U1, F0, E1 y los demás:** los PR del plan anterior. R es la raíz; B y C, `backend/`; U, `ui/`; F, `frontend/`; E, `e2e/`. La «R1» del plan anterior es un PR de documentos, no la primera rebanada.
- **C10:** el cambio que abre la opción 1.5.9 en el menú. Hasta entonces sus pantallas muestran «Próximamente».
- ***Worktree*:** la copia aislada del repositorio donde trabaja cada sesión.
- **Reglas comunes a todas las tareas:** al inicio de `tasks.md`.

**Dónde está cada cosa**

| Qué | Dónde |
|---|---|
| Método | `AGENTS.md` §4 y §10, `CLAUDE.md` y las *skills* `liv-sdd-feature` (arranque, backlog, rebanadas y cierre), `liv-backlog` (*issues* y tablero) y `liv-orquestador` (varias rebanadas a la vez) |
| Spec (H1, 48 criterios, enmiendas 1 y 2) | `spec/features/008-configuracion-jurisdiccion/spec.md` |
| Plan (decisiones H2‑1 a H2‑24, revisión y verificación acotada) | `spec/features/008-configuracion-jurisdiccion/plan.md` |
| Tareas (T1 a T78 en 37 PR, orden de integración, olas, recursos, lo que hace la persona, puntos interpretados) | `spec/features/008-configuracion-jurisdiccion/tasks.md` |
| Backlog | *Issues* con la etiqueta `feature:008` en el *Project* `liv-project` (por crear) |
| Diseño aprobado | LIV‑Diseño, `03 Pantallas` › «1.5.9 · Configuración de jurisdicción» (`92:4179`); componentes nuevos en `02 Componentes` (`88:506`, `88:524`, `88:578`, `89:611`, `90:565`). La lista de nodos por pantalla está en `plan.md`, «Diseño de interfaz» |
| Modelo a seguir | La feature 007 (`spec/features/007-vigencias-fiscales/`), una opción del menú de punta a punta, con sus «Ajustes de la H3» en `plan.md`. La 002 (`spec/features/002-publicacion-automatica-ui/`) es la primera feature con el método nuevo |

**Siguiente paso, en orden**

1. **Leer** este archivo, `AGENTS.md` §4, la spec, el plan y `tasks.md` de la 008, y la *skill* `liv-sdd-feature`.
2. **Confirmar con la persona los «Puntos del plan que estas tareas interpretan»** de `tasks.md`. El más importante es el punto 1, el orden de C10. La recomendación es la de la 007: el frontend se integra con la opción en «Próximamente», todo se valida en local con C10 aplicado (T74) y C10 se integra al final.
3. **Proponer las rebanadas**, agrupando T1 a T78. Cada rebanada dice:
   - qué tareas cubre;
   - qué proyectos toca y si toca una zona roja;
   - sus nodos de Figma o «sin pantalla»;
   - su parte del contrato;
   - los criterios de `spec.md` que cumple.

   Los documentos y los ADR 0036 a 0039 de la oleada 1 van primero, porque fijan las reglas que usan las rebanadas.
4. **Con el visto bueno de la persona en el chat,** crear los *issues* `feature:008` (*skill* `liv-backlog`) y agregar la tabla de rebanadas a `spec.md` en un PR pequeño de la raíz.
5. **Preparar con el nivel alto el detalle de cada rebanada con zona roja.** La 008 toca `backend/**/liv/jurisdiction/**`, `backend/contracts/**`, las migraciones y `docs/funcional/anexos/**`. Después se construye cada rebanada.
6. **Respetar el orden de integración** que fijen las rebanadas. En la 007 se integraron PR antes de tiempo: B10 antes que B7 y F9b, y el contrato 4B1 antes que 4B2. No hubo daño porque no hay producción, pero hay que evitarlo.

**Cómo se trabaja** (ADR 0040 y 0041; `AGENTS.md` §4 y §10; `CLAUDE.md`)

- **Una sesión por rebanada**, o por PR si la rebanada se reparte, cada una en su *worktree*:
  - se construye con el nivel estándar;
  - el nivel alto prepara las rebanadas con zona roja, hace la revisión adversarial y coordina;
  - para avanzar varias rebanadas a la vez, una sesión coordinadora usa `liv-orquestador`. Esa sesión no implementa.
- **El encargo de cada sesión cita:**
  - el *issue* de la rebanada y sus tareas de `tasks.md`;
  - los nodos de Figma;
  - las decisiones que aplican;
  - qué pruebas van primero;
  - la revisión que lleva;
  - lo que no toca.

  La sesión abre el PR con el CI en verde y reporta.
- **Revisión adversarial** (dos `liv-revisor-critico` ciegos, con un máximo de dos rondas) solo en los PR que tocan una zona roja, una regla con código o un documento funcional. Las cuatro lentes del método anterior ya no se usan.
- **Prueba primero** solo en el código de las reglas con código (en la 008, las `CJxx`) y en los casos *golden*. Lo demás entra con sus pruebas en el mismo PR.
- **El tablero lo mantiene el agente.** Mover una rebanada a «Lista» y crear *issues* nuevos los hace con la autorización de la persona en el chat.
- **Quién escribe qué:**
  - los PR de las rebanadas no tocan `ESTADO.md`, `spec.md` ni el glosario;
  - esos archivos cambian en el PR de la tabla de rebanadas, en PR pequeños de la raíz cuando cambia un criterio o el diseño técnico, y en el PR de cierre.
- **Límites:**
  - como máximo tres rebanadas en curso, una por proyecto;
  - el entorno local, exclusivo: lo usa una sesión a la vez.
- **Ningún agente integra a `main`, acepta un ADR ni publica con un comando.**
  - `liv-components` 0.6.0, con `Checkbox`, `TextArea`, `FileField` y `Tab`, la publica `ui-release.yml` al integrar el PR que sube la versión, con la aprobación de una persona en el entorno `npm` o confirmada en el chat (ADR 0042 y 0043; `ui/README.md` › «Publicar una versión»).
  - Las tareas de `tasks.md` que dicen que la persona publica a mano o corre `npm run release:check` en `main` quedaron viejas.
- **Al cerrar** (*skill* `liv-sdd-feature`, «Cierre»):
  - los criterios de `spec.md` se marcan con su prueba;
  - las pruebas de navegador de los caminos principales quedan en verde;
  - se revisa la deuda y se abre la opción en el menú;
  - se registran los cambios en la sección «Cambios» de `spec.md`;
  - se ponen al día el glosario, el *roadmap* y este archivo.

**Lecciones de la 007 que conviene repetir**

- **ADR:** se aceptan en la H3 de su PR, antes de integrarlo, nunca en «Propuesto».
- **Contratos:** una *release* publicada es inmutable (ADR 0027). Si un PR posterior necesita cambiar el contrato, va en una versión nueva.
- **Ramas:** los PR se integran con *squash*, así que las ramas remotas desaparecen y los commits locales de los *worktrees* aparecen «sin subir». Eso no es trabajo perdido.
- **Cambios de autorización, permisos, reglas de *lint* o de arquitectura:** necesitan la aprobación explícita de la persona (§4.5) y quedan anotados en «Ajustes de la H3».
- **`dev.admin.sistema` es del desarrollador:** ninguna sesión le reinicia el segundo factor. Las validaciones usan los usuarios `e2e.*`, que se crean con un TOTP conocido, o uno propio que se borra al terminar.
- **Procesos al terminar:** las sesiones de `ui/` deben detener Storybook o los servidores que levanten. En la 007 quedaron procesos que bloquearon el borrado de los *worktrees*.

**Particularidades de este equipo**

- **Puertos:** Contravencional usa 4200, 8080 y 5433. LIV corre en API 8090, BFF 8081 y frontend 4300, PostgreSQL 5434 y Keycloak 8180, con `LIV_BFF_BASE_URL=http://localhost:4300` y `POSTGRES_PORT=5434` en `backend/dev/.env`, que no se versiona.
- **Levantar LIV a mano:** `tools/dev/iniciar.sh` y `detener.sh` asumen 4200 y 8080. Se levanta así:
  - los contenedores, desde `backend/`: `docker compose -f dev/compose.yaml --env-file dev/.env up -d`;
  - la API con `SERVER_PORT=8090`;
  - el BFF con `LIV_API_URL=http://localhost:8090`;
  - el frontend con `ng serve --port 4300` y `NG_CLI_ANALYTICS=false`.
- **Docker Desktop:** si no arranca por *sockets* viejos, se renombran `%LOCALAPPDATA%\Docker\run` y `%LOCALAPPDATA%\docker-secrets-engine` (bitácora del 2026-11-14).
- **`ESTADO.md`:** se guarda con fin de línea CRLF. Se agrega con `git -c core.autocrlf=false add ESTADO.md` y se comprueba con `git diff --cached --numstat` que solo cambian las líneas editadas.
- **Publicar `liv-components`:** nunca a mano (ADR 0042).
  - El PR de `ui/` sube la versión y su sección del `CHANGELOG.md`.
  - Al integrarlo, `ui-release.yml` espera la aprobación en el entorno `npm`, cuyos revisores son `jorgearaujoSap` y `sapenlinea`. Después publica, etiqueta `ui-vX.Y.Z` y crea la *release*.
  - npm puede tardar unos minutos en mostrar la versión nueva.
- **Caché de Maven del CI (#239):**
  - la llena solo `maven-cache-main.yml`, en `main`, al cambiar un `pom.xml` o el *wrapper* y todos los días;
  - si un `verify` de PR falla con un «no encontrado» de Maven Central en un PR que no cambia el `pom.xml`, se anota en #239. La medición corre hasta el 2026-12-04.

---

## 2. Documentación

| Documento | Estado | Versión |
|---|---|---|
| `docs/funcional/`: `01_Menu_y_Cargue_Tablas_Base_Liquidacion.md` · `02_…` · `03_…` · `04_…` · `05_…` · `ERD_…` | ✅ Existente | Doc. 01 0.6, Doc. 02 0.4, Doc. 05 0.2 y ERD 2.4 (80 tablas), por la feature 007 (2026-11-16); Doc. 03 0.5 (feature 005) y Doc. 04 0.3 (2026-11-12, pendientes 8 y 9 de la feature 006) |
| `docs/funcional/anexos/`: `config_jurisdiccion_plantilla_2026.yaml` · `config_jurisdiccion_52356_2026.yaml` · `Prevalidacion_Tablas_Base_Gravable_2026.xlsx` · `Formatos_Intercambio_Recaudo.xlsx` | ✅ Existente | Esquema 1.1 desde la feature 005 |
| `README.md` | ✅ Creado: mapa del repositorio | — |
| `docs/arquitectura/00_Decisiones_y_Hoja_de_Ruta.md` | ✅ Aprobado | 1.3 (2026-11-20, §6 con el ADR 0043) |
| `docs/arquitectura/01_Arquitectura_de_Software.md` | ✅ Aprobado | 1.6 (2026-11-19, §11.1 con la publicación automática de `liv-components`) |
| `docs/arquitectura/02_Seguridad.md` | ✅ Aprobado | 1.3 (2026-11-20, §11 con el riesgo de envenenar la caché de `main`, #239) |
| `docs/arquitectura/03_Escalabilidad_y_Operacion.md` | ✅ Aprobado | 1.1 (2026-11-11) |
| `docs/arquitectura/04_Calidad_Testing_y_CI.md` | ✅ Aprobado | 1.4 (2026-11-20, §9 con `maven-cache-main.yml`, #239) |
| `docs/arquitectura/05_Gobierno_de_Agentes_IA_y_SDD.md` | ✅ Aprobado | 1.3 (2026-11-20, §4.2 con el ADR 0043) |
| `AGENTS.md` | ✅ Creado: reglas y metodología para cualquier agente de IA; fuente única de reglas | — |
| `CLAUDE.md` | ✅ Importa `AGENTS.md` y agrega solo lo específico de Claude Code | — |
| `ESTADO.md` (este archivo) | ✅ Creado | — |
| `spec/` (README, constitución y plantilla de feature) | ✅ Creado, alineado con la plantilla SDD del curso | — |
| `.claude/skills/` (7 *skills* de proceso del proyecto) | ✅ Al día con el ADR 0040: `liv-sdd-feature`, `liv-orquestador`, `liv-backlog`, `liv-revision-adversarial`, `liv-figma`, `liv-adr`, `liv-estado` (`liv-revision-4r` se retiró) | — |
| `backend/`, `frontend/` y `ui/`: `README.md`, `AGENTS.md`, `CLAUDE.md`, `CHANGELOG.md` | ✅ Creados: cada proyecto es autosuficiente para cuando tenga su propio repositorio | — |

---

## 3. Entregables de la Fase 0

Definidos en `docs/arquitectura/00_Decisiones_y_Hoja_de_Ruta.md` §8.1.

**Criterio de cierre (ADR 0031, decidido por el responsable el 2026-11-07).** La Fase 0 se cierra cuando se cumplan tres condiciones:
- el *walking skeleton* (feature 001) funciona en el entorno local, con las pruebas de navegador en verde (ya se cumple);
- el CI de cada proyecto está en verde y es obligatorio en `main` (se cumple desde el 2026-11-07, feature 003);
- están hechos F0‑02 (hecho el 2026-11-07), F0‑10 (hecho el 2026-11-08) y F0‑11.

*Staging* queda para antes de la primera entrega a usuarios, con la T24 de la feature 001. Cada pendiente que no bloquea el cierre tiene su momento en el ADR.

| # | Entregable | Estado | Detalle |
|---|---|---|---|
| F0‑01 | Monorepo y traslado de documentos a `docs/` | ✅ | Documentación en `docs/`; `backend/`, `frontend/` y `ui/` creados como proyectos autónomos, sin referencias entre ellos ni herramientas compartidas en la raíz (verificado) |
| F0‑02 | ADR 0001–0022 aceptados | ✅ | Los ADR 0001–0031 aceptados (tabla del doc. 00 §6), cada uno con su archivo en `docs/adr/`. Los de 0001 a 0022 se crearon el 2026-11-07 a partir de lo ya documentado, sin cambiar ninguna decisión (PR #135, #136 y #137) |
| F0‑03 | `AGENTS.md`/`CLAUDE.md`, *skills*, plantillas SDD, ganchos | 🔄 No bloquea el cierre | Hechos: `AGENTS.md` y `CLAUDE.md` de la raíz y de cada proyecto, `ESTADO.md`, plantillas SDD (`spec/`), *skills* de proceso (`.claude/skills/`) y de código de cada proyecto (`liv-migracion`, `liv-endpoint`, `liv-pantalla`, `liv-componente` y `liv-prueba-e2e`, PR #115–#119), servidor MCP de Angular y política de modelos con 4 subagentes por nivel (`AGENTS.md` §10, `.claude/agents/`). Plantilla de PR hecha el 2026-11-18 (`.github/pull_request_template.md`). Faltan los ganchos del agente y de Git: no bloquean el cierre (ADR 0031) |
| F0‑04 | Esqueleto de backend con reglas de arquitectura | ✅ | Maven (*wrapper* 3.10.0, un artefacto `liv-api` en la raíz de `backend/`), Java 21, Spring Boot 4.1.2, Spring Modulith 2.1.1; base del equipo mejorada (ADR 0021): módulos `shared`, `platform` y 8 de negocio como paquetes con capas `api`/`application`/`domain`/`infrastructure`. 12 pruebas: arranque, fronteras (Modulith), catálogo de módulos y capas, 6 reglas de arquitectura y tamaño de clases, comprobadas también con violaciones a propósito; Google Java Format con Spotless. Paquete `co.com.sapenlinea.liv`. Contratos OpenAPI en `contracts/openapi/` con interfaces generadas (T11, PR #40). Seguridad de `platform` con OIDC estándar: servidor de recursos, usuario resuelto en el registro de LIV, Problem Details y enmascarado de credenciales (T12 parte 1, PR #45). Esqueleto del BFF en `backend/bff/` (`liv-bff`, Spring Cloud Gateway Server MVC; T16, PR #66) con inicio y cierre de sesión OIDC, sesión en el servidor y *tokens* cifrados (T17, PR #79), reenvío a la API, CSRF, límites de sesión, `keepalive` y `bff.yaml` (T18, PR #80). Pendiente que no bloquea el cierre: Error Prone y NullAway (F0‑07, ADR 0031) |
| F0‑05 | Esqueleto de frontend | ✅ | Workspace Angular 21.2, Tailwind 4 y `liv-components` 0.3.1 instalada desde npm con versión exacta; ESLint con reglas de frontera, Prettier y Vitest. Contratos `core`, `platform` y `bff` fijados en `api-spec/` con su SHA-256 y cliente generado (T20, PR #82). Núcleo de sesión con guardas, interceptor e inactividad (T21, PR #84 y #97), pantallas, estructura general y menú de tres niveles (T22, T22a y T22b; PR #89, #90, #95 y #99) y pantallas con `OnPush` y carga diferida (PR #120) |
| F0‑05a | Sistema de diseño en Figma + librería + Storybook | ✅ Para el cierre | Estilos y fundamentos en Figma; `liv-components` 0.3.1 publicada en npm con 18 componentes, cada uno con pruebas, axe e historia de Storybook por variante; publicación con verificaciones automáticas (`npm run release:check`). Pendientes que no bloquean el cierre (ADR 0031): el *script* que regenera los *tokens* desde Figma, con el primer cambio de *tokens*, y la regresión visual, con la primera modificación de un componente existente |
| F0‑05b | Diseños de *layout*, inicio de sesión y menú | ✅ | Rediseñados en Figma (versión 2) dentro de la feature [001 · Inicio de sesión](spec/features/001-inicio-de-sesion/spec.md): acceso de Keycloak en pantalla dividida con panel de marca, estructura general con menú lateral con iconos, inicio con tarjetas de módulos, aviso de sesión, sin permiso, carga y error. Aprobados por el responsable funcional el 2026-11-01, con sus ajustes |
| F0‑06 | Docker Compose local | ✅ Para el cierre | `backend/dev/` con PostgreSQL 18.6 y Keycloak 26.8.1 con el *realm* como código y el tema `liv`, verificado con `check.sh` (T07–T09). `tools/dev/iniciar.sh` y `detener.sh` levantan y detienen todo con un comando (PR #112). Pendientes que no bloquean el cierre (ADR 0031): MinIO y ClamAV, con la primera feature que suba archivos (1.3 o 1.5.x), y la observabilidad, antes de *staging* |
| F0‑07 | GitHub Actions con compuertas de calidad | ✅ Para el cierre | CI de PR por proyecto (`backend-pr`, `bff-pr`, `frontend-pr`, `ui-pr`; Q01–Q03 y en `ui/` Q14), `sistema-pr` (título Conventional Commits, gitleaks y el arnés de los *scripts* de CI), contratos con Q08 (`backend-contracts-pr`) y su publicación (`backend-main`), y CODEOWNERS. **CI obligatorio en `main`** (feature 003, PR #124 y #125; condición 2 del ADR 0031, cumplida el 2026-11-07): los *workflows* corren en todos los PR y cada verificación solo se omite si el proyecto no cambió; el *ruleset* `main` exige el título, los secretos, los *scripts* de CI, la verificación de cada proyecto y los contratos, sin excepciones. Demostrado con los PR #126 a #133. No bloquean el cierre: cobertura, mutación, Sonar, NullAway, Stylelint y guardián SDD (conviene tenerlos antes de que empiece el desarrollador) y la publicación de imágenes (con T24) |
| F0‑08 | Roles de BD, RLS y primera migración | ✅ Para el cierre | Migraciones de la API `V202611010900`–`V202611031010` y del BFF `V202611032100`–`V202611061100`: esquemas `platform`, `core`, `audit` y `bff`, FK compuestas y RLS por `app.administration_id`, funciones `SECURITY DEFINER`, roles y permisos mínimos, auditoría de solo inserción y ShedLock; pruebas con Testcontainers como `liv_app`. Pendientes que no bloquean el cierre (ADR 0031): las tablas tributarias y la lista de verificación del ERD previa a Flyway, con la feature que cree cada tabla; las decisiones humanas de la bitácora del 2026-11-02 |
| F0‑09 | Auditoría, correlación y observabilidad | ✅ Para el cierre | Correlación con `X-Correlation-Id` en la respuesta, el MDC y cada línea de log, y credenciales enmascaradas (PR #45). Auditoría de inicios, cierres, rechazos y eventos del proveedor (T15, feature 001). Pendiente que no bloquea el cierre (ADR 0031): log estructurado en JSON con enmascarado y datos personales, antes de *staging* |
| F0‑10 | JSON Schema de la configuración de jurisdicción | ✅ | Feature [004 · Esquema de la configuración de jurisdicción](spec/features/004-esquema-configuracion-jurisdiccion/spec.md), hecha el 2026-11-08: esquema 1.0 y sus pruebas (PR #141), `jsonschema.sh check` y `publish` (PR #142) y el CI de contratos (PR #144), que juzga en cada PR que el esquema publicado no cambie y publicó la *release* `jsonschema-config-jurisdiccion-v1.0` al integrarse. Por decisión del responsable al cerrar, el validador de los anexos en la raíz y su CI (pasos 4 y 5, criterio 004‑13) pasaron a la feature 1.5.9: no se agregan más *checks* ni *rulesets* por ahora |
| F0‑11 | Pruebas *golden* en rojo | ✅ | Feature [006 · Pruebas *golden* en rojo](spec/features/006-pruebas-golden/spec.md), hecha el 2026-11-12. Hay 24 casos: L1 a L15 de liquidación y C1 a C9 de cuenta corriente, en `backend/src/test/resources/golden/`. Sus pruebas están en rojo con `@Disabled` y su *issue* (#171, motor, Fase 2; #173, cuenta corriente, Fase 4). Pruebas en verde cuidan los *fixtures* y la comparación (PR #170, #172 y #174). Doc. 04 v0.3 con CA‑4.07 y el redondeo «al peso» como pendientes (PR #169) |
| F0‑12 | Prueba Playwright de humo en CI | ✅ | Por decisión del responsable (ADR 0030), en la Fase 0 se cumple con el e2e local de T23 de la feature 001 (`e2e/`, PR #104), contra el entorno de desarrollo y sin imágenes ni CI. En CI y con imágenes, antes de producción (T24) |

---

## 4. Figma — LIV‑Diseño

Archivo: <https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o> (clave `s2r2Kdu31sQW5CmVeQNyZb`). Organización definida en `docs/arquitectura/01_Arquitectura_de_Software.md` §11.2.

| Página | ID | Contenido | Estado |
|---|---|---|---|
| `00 Guía` | `0:1` | — | ⏳ Vacía |
| `01 Fundamentos` | `2:2` | Marco `Fundamentos` (`7:2`): encabezado, muestras de color, tipografía y efectos, todas enlazadas a los estilos | ✅ |
| `02 Componentes` | `2:3` | Una sección por componente, con variantes, propiedades y descripción de uso: [Icon (38, Lucide)](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=19-210), [Logo](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=19-228), [Button](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=20-298), [IconButton](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=20-364), [Badge](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=20-384), [Avatar](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=20-392), [Spinner](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=20-8), [Skeleton](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=20-397), [TextField](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=21-182), [CodeInput](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=21-244), [Alert](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=21-277), [NavItem](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=22-147), [SideNav](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=22-157), [AppHeader](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=22-319), [PageHeader](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=22-355), [ModuleCard](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=23-219), [ResultState](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=23-317), [Dialog](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=23-325); y, solo para el tema de Keycloak, [Keycloak/BrandPanel](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=23-361) y [Keycloak/Step](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=23-355) | ✅ Aprobados (2026-11-01). En `liv-components`: los de T03 y T04 (11); faltan los 7 de T05. 2026-11-02 (T04a): icono de ayuda de `TextField` y `CodeInput` a 16 px en las 14 variantes y texto de ejemplo de `CodeInput` en `text/muted` · 2026-11-05: [NavItem](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=22-147) gana los tipos `Subgroup` y `Nested` (tercer nivel del menú, 1.5.x y 1.6.x), ✅ aprobados por el responsable funcional el mismo día · 2026-11-12 (feature 007): componentes nuevos de la 1.4 y modificaciones de `Button` (con motivo), `Dialog` (con contenido) e `Icon` (3 iconos), ✅ aprobados por la persona; en curso `RadioGroup` y la propiedad `Tone` de `Dialog` (H2‑11 y H2‑12) |
| `03 Pantallas` | `2:5` | Todas las pantallas, una sección por módulo. Hoy: [001 · Acceso (Keycloak con tema LIV)](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=24-1163) (10 pantallas, una móvil) y [001 · Aplicación (estructura general)](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=26-1717) (5 pantallas) | ✅ Aprobadas (2026-11-01); secciones marcadas "✅ Aprobado". 2026-11-03 (T08): subtítulo de "Acceso · Actualizar contraseña" (`24:737`) cambiado a "Antes de continuar, crea una contraseña nueva para tu cuenta.", por decisión del responsable (las contraseñas no vencen, D-001-7). Las 8 pantallas de acceso vigentes (las otras 2 pasaron a `99 Archivo` el 2026-11-01) ya están en el tema de Keycloak · 2026-11-05: sección [001 · Menú de tres niveles (propuesta)](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=51-1518) (1 marco), ✅ aprobada el mismo día · 2026-11-12: sección [1.4 · Vigencias fiscales](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=66-1966) (14 marcos), ✅ aprobada por la persona |
| `99 Archivo` | `2:9` | Diseños reemplazados | ⏳ Vacía |

| Estilos locales | Cantidad | Estado |
|---|---|---|
| Color (`text/`, `bg/`, `border/`, `action/`, `status/`) | 28 | ✅ Paleta inicial propuesta; pendiente de validación del responsable funcional o de colores institucionales. 2026-11-01: se agregan `text/inverse-secondary` y `bg/inverse-subtle` para el panel de marca. 2026-11-02 (T04a): `border/strong` pasa a `#64748b` (4,76:1 sobre `bg/surface`) |
| Texto (Inter, JetBrains Mono) | 13 | ✅ 2026-11-01: se agregan `heading/display` (panel de marca) y `code/lg` (códigos de verificación). Los 4 estilos nuevos ya están en `theme.css` de `liv-components` (T03, PR #30) |
| Efecto (`elevation/sm`–`xl`, `focus/ring`) | 5 | ✅ 2026-11-02 (T04a): `focus/ring` pasa a dos sombras: 2 px de separación en `bg/surface` y anillo `#2563eb` opaco hasta 4 px (5,17:1) |
| Espaciado y radios (variables) | 16 | ✅ Colección `Layout`: `spacing/0`–`spacing/16` y `radius/sm`–`radius/full`, con la sintaxis de Tailwind como código |

---

## 5. Decisiones del equipo

Revisadas el 2026-11-01. Detalle en `docs/arquitectura/00_Decisiones_y_Hoja_de_Ruta.md` §7.

| # | Decisión | Resultado | Estado |
|---|---|---|---|
| P1 | Alojamiento | Nube pública **AWS** (ADR 0020) | ✅ · región por validar con jurídica (datos personales fuera de Colombia) |
| P2 | Identidad | **Keycloak propio** en AWS | ✅ |
| P3 | Experiencia en Java / Spring | El equipo la tiene; se confirma Spring Boot | ✅ |
| P4 | Plataforma Git | **GitHub**; posible migración a Bitbucket (CI portable) | ✅ |
| P5 | Volumen | Producto multi‑inquilino para **departamentos** | ✅ |
| P6 | Disponibilidad, RPO y RTO | Los define la entidad; mientras tanto, 99,5 % / 15 min / 4 h | ⏳ Esperando a la entidad |
| P7 | Retención | No se borra nada hasta la tabla de retención de jurídica | 🔄 Provisional |
| P8 | Firma digital | Después del piloto | ✅ |
| P9 | Portal del contribuyente | Después del piloto | ✅ |
| P10 | Diseño y Figma | Sin diseñador dedicado; diseñan el equipo o los agentes; aprueba el **responsable funcional** | ✅ · plan Professional con Dev Mode, sin Code Connect: correspondencia por nombre y en Storybook |

---

## 6. Próximos pasos

1. **Método de trabajo (ADR 0040 y 0041):**
   - la feature 002 está hecha (2026-11-20) y la 008 es la siguiente: se convierte en rebanadas con la guía de traspaso (§1);
   - en el *Project*, el filtro `is:issue is:open` de *Auto-add to project*, que pone la persona.

   Ya están al día las reglas de la raíz y de cada proyecto (PR #222 y #225 a #230), sus *skills*, la plantilla de feature, la plantilla de PR y los documentos de arquitectura.
2. Publicar `liv-components` ya no necesita un permiso de npm por persona: publica el *workflow* (ADR 0042), con la aprobación de los revisores del entorno `npm` (`jorgearaujoSap` y `sapenlinea`), en la página de la ejecución o confirmada en el chat al agente (ADR 0043). Más adelante conviene una organización de npm del equipo. Quedan sin decidir de la 002: la *release* `ui-v0.5.1` marcada «Latest» y el modo local de `release:check`.
3. **CI de Maven (#239, hecho el 2026-11-20):** medir hasta el 2026-12-04 los fallos de resolución de dependencias en `bff-pr` y `backend-pr`. Si hay alguno en un PR que no cambió el `pom.xml`, se abre la rebanada del reintento.
4. Antes de entregar el proyecto al desarrollador: los ganchos del agente y de Git (F0‑03), las verificaciones que faltan en F0‑07. La guía para el desarrollador ya está en `docs/guia-del-desarrollador.md` (2026-11-08). No bloquean el cierre de la Fase 0 (ADR 0031).
5. **Fase 0 cerrada el 2026-11-12** (ADR 0031). La Fase 1 está en curso (§1, «Trabajo en curso»). Quedan de la feature 006, sin fecha:
   - los pendientes 8 y 9 del Doc. 04 §14 (CA‑4.07 y el método del redondeo «al peso»), que decide el responsable funcional;
   - propuestas de las H3: una huella de los valores esperados de las *golden* en el CI y dividir las clases de prueba de más de 400 líneas.
   La T24 de la feature 001 queda para antes de *staging*.
6. Seguimiento de la feature 005, sin fecha:
   - hecho el 2026-11-11: el comentario del *backend* (#165) y las reglas nuevas en `AGENTS.md` §5.1 y §5.2 (#166), ya integrados; y las referencias viejas de los documentos de arquitectura y la constitución (#167, a la espera de la H3 de la persona);
   - la marca «Latest» de la *release* `jsonschema-config-jurisdiccion-v1.1` en GitHub no la causan los *scripts* de `publish` (ya pasan `--latest=false`, y sus pruebas lo exigen): es el criterio por fecha de GitHub, que marca la más reciente cuando ninguna está fijada. Nada en el repositorio usa `releases/latest`. Opciones, sin aplicar y a decisión de la persona: dejarlo así, o fijar una *release* a propósito con `gh release edit <etiqueta> --latest` (p. ej. la primera `backend-vX.Y.Z`);
   - verificar contra la fuente oficial la UVT 2026, las tasas de usura y la fórmula de intereses (pendientes del Doc. 05 §11, jurídica).
7. Pendientes de las decisiones: región de AWS con jurídica (P1), disponibilidad, RPO y RTO de la entidad (P6) y tabla de retención documental (P7); validar la paleta de color con el responsable funcional.
8. `liv-components` (el frontend usa la 0.5.0):
   - decidir los tres puntos abiertos de T05 (bitácora del 2026-11-02): el estilo de texto de la etiqueta de sección, el recorte de textos y las opciones deshabilitadas del menú;
   - usar en el frontend el tercer nivel del menú (`NavItem` con `Subgroup` y `Nested`, desde la 0.3.0) cuando haya opciones 1.5.x y 1.6.x;
   - **backlog de componentes:** `Tooltip`, primero en Figma; mientras tanto, `IconButton` usa `title` nativo.
9. Identidad, decisiones pendientes del responsable:
   - un trabajo de CI que construya la imagen de Keycloak, ejecute `backend/identity/theme/check.sh`, la revise con Trivy y la publique;
   - si la imagen `node` que compila el tema queda cubierta por "Tailwind CLI" en el ADR 0023;
   - la CSP del *realm* (`browserSecurityHeaders`, doc. 02 §8);
   - que `RealKeycloak` use la imagen de LIV.
10. BFF, decisiones pendientes del responsable (`plan.md` de la feature 001, «Ajustes de T16», «Ajustes de T17» y «Ajustes de T18»):
   - **T16:** la publicación de la imagen del BFF y la etiqueta `bff-vX.Y.Z`; aceptar Spring Boot 4.1.2, adoptado cuando tenía menos de dos semanas de publicado; las dependencias de prueba del BFF;
   - **T17:** si `spring-boot-starter-session-jdbc` queda cubierto por el ADR 0023; los motivos con que se registra el cierre de una sesión (`EndSession`); el sitio común del proveedor de identidad;
   - **T18:** el prefijo `__Host-` de la cookie CSRF; los códigos de error del proveedor que terminan la sesión; la revocación con `invalid_grant`.
11. Contratos (ADR 0027), configuración pendiente del responsable:
   - activar las *releases* inmutables y un *ruleset* para las etiquetas `contract-*`;
   - fijar `distributionSha256Sum` en el *wrapper* de Maven;
   - exigir el *check* de cambios incompatibles en contratos (Q08, `docs/arquitectura/04`), si se retoma la idea de hacer obligatorios los *checks* de cada proyecto.
12. T24 de la feature 001, antes de producción (`tasks.md`):
   - imágenes publicadas de la API, el BFF con sus migraciones, el frontend y la identidad;
   - el trabajo de CI de la imagen del frontend, que necesita aprobación;
   - `infra/` solo con imágenes y TLS, y el e2e contra ellas y en CI (F0‑12);
   - la CSP con *nonce* del frontend y la prueba visual del panel de marca;
   - las variables `LIV_BFF_TRUSTED_PROXIES` y `LIV_BFF_REPLICAS` del despliegue.

13. Seguimiento de la feature 007 (vigencias), sin fecha:
   - **Arreglo del *layout* (barra exterior y espacio vacío):** hecho e integrado (#213 y su prueba de navegador #214, 2026-11-16).
   - **`dev.admin.sistema`:** es del desarrollador y su segundo factor no se reinicia. Las validaciones usan los usuarios `e2e.*` o uno propio. Falta escribirlo en `backend/dev/README.md` (flujo directo, `backend/`).
   - **ERD, regla 3:** debe decir que la RLS de `tax.administration_fiscal_year` solo admite *Planeada* → *En preparación*; la 1.5.1 impone las demás transiciones, por ejemplo con un disparador.
   - **La *skill* `liv-migracion`:** todavía muestra el `INSERT` sobre toda la tabla y debe mostrar el `INSERT` por columnas de B3b.
   - **Propuesta para `platform`:** que la autorización compruebe que el `CurrentUser` que recibe un caso de uso es el de la petición.
   - **`liv-components`:** `Panel` necesita un nombre accesible propio, aparte de su título; `ChecklistItem` dibuja su propio círculo en lugar de usar `liv-icon`; la descripción del conjunto `Icon` en Figma (40 iconos) y los ejemplos de `Table` en `02 Componentes` siguen con fecha larga.
   - **`e2e/`:** agregar Firefox y WebKit; el foco de `Table` y la trampa del `Dialog` solo se probaron en Chromium. La regresión visual Q14 sigue siendo revisión manual en Storybook.
   - **Constitución:** `spec/constitution/mission.md` y `roadmap.md` citan el «Doc. 05 v0.1»; ya es v0.2. Cambiar la constitución exige un ADR: decide la persona.
   - **Prescripción y firmeza de las vigencias pasadas:** el pendiente 7 del Doc. 02 sigue abierto, con los criterios que aportó la persona (art. 817 y 818 ET, aforo), para la Fase 2 y el Módulo 5.
   - **Entorno local en este equipo:** LIV va en API 8090, BFF 8081 y frontend 4300, PostgreSQL 5434 y Keycloak 8180, con `LIV_BFF_BASE_URL=http://localhost:4300` en `backend/dev/.env`, porque Contravencional usa 4200, 8080 y 5433. `tools/dev/iniciar.sh` y `detener.sh` siguen pensados para 4200 y 8080.

---

## 7. Bitácora

Registro cronológico de lo realizado. Lo más reciente va primero.

### 2026-11-27

- **Feature 008 pasa al método de rebanadas verticales (ADR 0040).** La persona aprobó la agrupación de las 78 tareas en 10 rebanadas:
  - **R0:** documentos y ADR;
  - **R1:** el esqueleto, para ver las configuraciones;
  - **R2a a R2c:** el validador CJ01 a CJ18 y las pruebas *golden*, sin pantalla;
  - **R3:** cargar;
  - **R4:** ver una versión;
  - **R5:** aprobar, rechazar, anular y publicar;
  - **R6:** el punto 9;
  - **el cierre.**

  Sus *issues* son el #251 al #260, y la tabla «Rebanadas» está en `spec.md`. El *token* de `gh` no tiene el permiso de proyectos: si los *issues* no entraron solos al *Project*, hay que agregarlos con ese permiso.

### 2026-11-20

- **`ESTADO.md` al día para que cualquier persona retome la 008:** la guía de traspaso de §1 pasa al método de rebanadas. Dice:
  - dónde está la 008;
  - el vocabulario;
  - los pasos para armar sus rebanadas y sus *issues*;
  - cómo se trabaja y cómo se publica `liv-components` sin publicación a mano.

  También quedan al día las versiones de los documentos de arquitectura (§2) y los próximos pasos (§6).
- **#239, la caché de Maven del CI** (rebanada suelta con zona roja, PR #248 y #249; diseño en su *issue*, versión 3, aceptada por la persona sin una tercera ronda de revisión):
  - **Causa del 404 ocasional de Maven Central en `bff · verify`:** `publicar contratos` guardaba en `main` una caché de 13 MB con la misma clave de los `verify` de PR, así que cada PR descargaba casi todo.
  - **Arreglo:** ahora la llena solo `maven-cache-main.yml`, con 148 MB para backend y 109 MB para bff. `publicar contratos` ya no usa caché. La clave incluye el *wrapper*, una prueba estructural vigila las reglas y gitleaks ya no restaura su binario de la caché.
  - **Defecto del primer PR:** la comprobación sin conexión fallaba en falso, porque `MVNW_REPOURL` cambia la carpeta donde `mvnw` busca Maven. Lo corrigió el #249.
  - **Verificación:** los criterios 239-01 a 239-05 se comprobaron en `main`. Se borró la caché de bff y el *workflow* la reconstruyó.
  - **Pendiente:** la medición de fallos hasta el 2026-12-04.
- **ADR 0043 aceptado por la persona** (*issue* #244, rebanada suelta con zona roja; reemplaza en parte al ADR 0042 y modifica en parte al ADR 0040): un agente puede aprobar o volver a ejecutar la publicación de `liv-components` (y crear la etiqueta o la *release* que falte) solo después de mostrar en el chat, completos, la ejecución, el *commit*, `nombre@versión`, el SHA‑256 del `.tgz` y sus archivos, y de que la persona confirme **esa** ejecución y esa acción en el chat, sin ir a GitHub; rechazar y cancelar, a pedido. Sigue prohibido, aunque la persona lo pida: mover o borrar etiquetas `ui-v*`, cambiar el entorno `npm`, los *rulesets*, el publicador de confianza o el paquete en npm, y publicar con un comando. Comparar con la página de la ejecución es una comprobación opcional. **Revisión:** el diseño con un dato oculto leído en la página pasó tres rondas de revisión adversarial (con altos en cada una) y la persona lo descartó; **el mecanismo simplificado que se aceptó no tuvo una nueva revisión**, por decisión de la persona. Cambian `AGENTS.md` §4.3 y §4.5, los docs. 00 §6, 02 §12 y 05 §4.2, la constitución, la guía del desarrollador, la *skill* `liv-orquestador` y, en `ui/`, `AGENTS.md`, `README.md` y la *skill* `liv-componente`. Rige desde que la persona integró el PR de la raíz (#245) y después el de `ui/` (#246), el mismo día.
- **Feature 002 cerrada.** `liv-components` 0.5.1 es la primera versión que publica el *workflow* `ui-release.yml`: `decidir` y `verificar` en verde, `publicar` en «Waiting» en el entorno `npm`, aprobada por una persona, y `etiquetar` creó `ui-v0.5.1` y su *release*. Procedencia verificada (`npm audit signatures`), sin claves de npm guardadas, *ruleset* de `ui-v*` activo y «Require two-factor authentication and disallow tokens» activado por la persona. «Re-run all jobs» no publicó dos veces (002-06). Los diez criterios de `spec.md` quedan marcados con su evidencia.
  - Se construyó en cinco PR de la R3: reglas (#238), `release-tag` y guía (#240), activación y la prueba de 002-08 (#242), la guía sin publicación a mano y sin `npm run release` (#241) y la versión 0.5.1 (#243). Cada uno pasó la revisión adversarial.
  - Quedan: la *release* marcada «Latest», el modo local de `release:check`, y el ADR 0043 para que el agente apruebe con confirmación en el chat (#244, aceptado en el PR #245). La 008 se retoma.

### 2026-11-19

- **Feature 002, H1 aprobada** (PR #228): publicación al integrar el *commit* que sube la versión, con aprobación en el entorno `npm` y publicación de confianza de npm (OIDC) con el entorno exigido; **sin publicación a mano**, ni de emergencia; sin regla `deny` en `.claude/settings.json`; ADR 0042 aceptado; sin tercera ronda de revisión. Se comprobó en la documentación de npm que el publicador de confianza tiene el campo «Environment name». La 002 va antes que la 008, que queda en pausa. Backlog: R1 (#231), R2 (#232) y R3 (#233), en el *Project* `liv-project`. El PR #113 se cerró sin integrar.

### 2026-11-18

- **Plantilla de PR** (`.github/pull_request_template.md`, parte de F0‑03): cada PR trae la lista de la definición de hecha, con la documentación, el `CHANGELOG.md`, `ESTADO.md` y el tablero. El comentario de `CODEOWNERS` dice «zonas rojas».
- **Documentación al día con el método nuevo:** en `ESTADO.md`, el resumen, el tablero y los próximos pasos; y la guía del desarrollador §1. Los `AGENTS.md` y las *skills* de `backend/`, `frontend/`, `ui/` y `e2e/` van en sus propios PR.
- **ADR 0041 aceptado:** el agente mantiene el tablero `liv-project`. Lo trivial y reversible lo hace sin preguntar; mover una rebanada a «Lista», crear *issues* nuevos, cerrarlos sin terminar o cambiar el tablero lo hace con la autorización de la persona en el chat. Cambian `AGENTS.md` §4.2 y §7, `liv-backlog`, `liv-sdd-feature`, `liv-orquestador`, `spec/README.md` y el doc. 05.
- **Tablero del backlog:** la persona creó el *Project* `liv-project` con la plantilla Kanban, y se crearon las etiquetas `rebanada`, `deuda`, `zona-roja` y `feature:008`; defectos y mejoras usan `bug` y `enhancement`. La *skill* `liv-backlog` quedó al día con el tablero: sus columnas en inglés, equivalentes a las de las reglas, y quién mueve cada una.
- **ADR 0040 aceptado** por la persona, después de integrar el PR #222. Desde hoy rige el SDD por rebanadas verticales.
- **Nuevo método de trabajo: SDD por rebanadas verticales** (ADR 0040, propuesto). Lo decidió la persona con las observaciones del desarrollador que trabajó del 2026-11-08 al 2026-11-18: la planificación en cascada consumía días antes de ver código (la 008 lleva tres días de plan sin código) y los ajustes llegaban tarde.
  - Una spec corta por feature con una sola aprobación (H1), un backlog de rebanadas en GitHub Issues y su *Project*, y cada rebanada de punta a punta.
  - Esfuerzo según lo que cuesta cambiar: revisión de nivel alto en las zonas rojas y una sola revisión por PR en el resto.
  - Tres tamaños de trabajo (ajuste, rebanada, feature) en lugar de la evaluación previa.
  - Deuda registrada en *issues* `deuda`, con tope de cinco abiertos.
  - `ESTADO.md` sin escritor único: los PR de las rebanadas no lo tocan.
  - Nada es un ajuste en una zona roja ni en el código de una regla con código. Solo la persona mueve una rebanada a «Lista». Cada caso de uso se expone completo, con su permiso y su segregación.
  - Cambian `AGENTS.md` §1 a §4.4, §6.2, §7, §9, §10 y §11; `CLAUDE.md`; los docs. 01 (1.5), 04 (1.2) y 05 (1.2); `spec/README.md`; la constitución (`tech-stack.md` y la nota del *roadmap*); la plantilla de feature, ahora con un solo `spec.md`; las *skills* de proceso; los subagentes revisores; la guía del desarrollador; el doc. 00 §6, y el estado de los ADR 0014, 0019, 0028 y 0033.
  - Revisión independiente de nivel alto (`liv-revisor-critico`): 6 hallazgos altos, 9 medios y 3 bajos, todos corregidos.
  - **Ajustes de la persona:** la prueba primero, obligatoria solo en las reglas y los cálculos tributarios; la única revisión de agentes es la adversarial (dos revisores ciegos de nivel alto), solo en las zonas rojas, las reglas con código, los documentos funcionales y el diseño técnico con zona roja. Se retiran la *skill* `liv-revision-4r` y el subagente `liv-revisor-rapido`. *Skill* nueva `liv-backlog`: registra los *issues* en GitHub y los que encuentra un agente se crean solo con la aprobación de la persona.
  - **Pendiente:** aceptar el ADR 0040 en la H3; convertir la 008 en rebanadas (piloto); las referencias de `backend/`, `frontend/`, `ui/` y `e2e/`, un PR por proyecto; las plantillas de *issue* y de PR en `.github/`, con aprobación; el *Project* de GitHub.
- **Feature 008, orquestador.** Las tareas están integradas (#220, 2026-11-17): T1 a T78 en 37 PR y seis olas.
  - Se agregó a este archivo la guía «Cómo continuar la feature 008», para que otra persona retome el trabajo: dónde está cada cosa, el siguiente paso, cómo se trabaja con el orquestador, las lecciones de la 007 y las particularidades de este equipo.
  - El tablero lista las seis olas y lo que espera la persona en cada una.
  - No hay cambios sin *commit* en el repositorio ni en los *worktrees*.
- **Pendiente de la persona antes de la ola 1:** confirmar los «Puntos del plan que estas tareas interpretan» de `tasks.md`, sobre todo el orden de C10.

### 2026-11-17

- **Feature 008 · Configuración de jurisdicción (1.5.9), orquestador.**
  - **Spec aprobada en la H1** (#217, 2026-11-16), con 48 criterios:
    - publicar guarda solo la copia inmutable;
    - carga `CARGADOR_TABLAS`; aprueban y publican `JURIDICO` o `APROBADOR_TABLAS`, siempre distintos de quien cargó;
    - el YAML se guarda en la base de datos como excepción temporal, con su ADR;
    - **el validador de los anexos en la raíz y su CI salen a una feature aparte.**
  - **Diseño en Figma aprobado** (2026-11-16): el historial de versiones como pantalla propia, la aprobación en un diálogo con una marca por regla y sin «Marcar todas», y el detalle con pestañas.
  - **Plan aprobado en la H2** (#218, 2026-11-17), con verificación acotada sin altos:
    - **H2‑5:** CJ08 es *no evaluable* con el DANE en `PENDIENTE` (enmienda 1, a 008‑18);
    - **H2‑8:** se quita el aviso del BFF. Por encima del tope responde 413 y queda solo en el registro del BFF, sin auditoría (enmienda 2, a 008‑07);
    - **H2‑19:** CJ18 revisa también las fechas `MM-DD`; el 29‑02 pasa con advertencia;
    - **H2‑20:** un convenio con las fechas invertidas es error en CJ12.
  - **Tareas en curso.**

### 2026-11-16 (tarde)

- Empieza la feature 008 · Configuración de jurisdicción (1.5.9), elegida por la persona (orquestador). La sesión `f008-spec` escribe la spec para la H1: carga, validación CJ01 a CJ16, aprobación y publicación del YAML de cada vigencia, el punto 9 de la lista de preparación y lo que la feature 004 dejó para aquí (el validador de los anexos y su CI).
- Limpieza: se archivaron 32 sesiones terminadas de las features 006 y 007 y se borraron sus carpetas de trabajo, todas con su PR integrado. Se detuvieron servidores de Storybook que habían quedado corriendo.

### 2026-11-16

- **Feature 007 · Vigencias fiscales (1.4) cerrada** (orquestador), con la enmienda 4. La enmienda 4 permite crear cualquier vigencia de 2002 al año siguiente al año en curso, en cualquier orden, para liquidarla en LIV. Pasó por:
  - la spec, con H1 (#203);
  - Figma, aprobado el 2026-11-16;
  - el plan, con H2 (#204);
  - las tareas T36 a T57 (#205);
  - siete PR: 4D (#206, Doc. 01 v0.6, Doc. 02 v0.4, Doc. 05 v0.2 y ERD 2.4), 4F0 (#207), 4U (#208, `Select` y `liv-components` 0.5.0, que publicó la persona), 4B1 (#209, contrato `tax` 1.1.0), 4B2 (#210), 4F (#212) y 4E (#211, 39 pruebas de navegador en verde en Chromium).
- **Decisiones de la persona en la enmienda 4:**
  - 2002 es un límite operativo del producto, sin ADR, aprobado como excepción de §4.5;
  - el bloqueo de creación se queda (H2‑16);
  - la persona decidió (H2‑20) que liquidar una vigencia anterior no espera un concepto jurídico. Es una decisión de producto pendiente de revisión jurídica, como todo el sistema; el pendiente 7 del Doc. 02 sigue abierto para la prescripción, la firmeza y la competencia.
- **Cierre:**
  - los 18 criterios de `spec.md`, marcados con sus pruebas; 007-13 a 007-17 pasan a la 1.5.1;
  - las 57 tareas, marcadas;
  - la sección «Ajustes de la H3» de `plan.md`;
  - el glosario de `docs/arquitectura/01` §15, versión 1.4;
  - la feature, en «Hecho» del *roadmap*.
- **Aprobaciones explícitas de la persona (§4.5) en toda la feature:**
  - los permisos por columna de `liv_app` (B3b);
  - los métodos de auditoría en `OPEN_USE_CASES` (B7);
  - la excepción de *lint* para `table[livTable]` (F9a);
  - el límite 2002 en el código (E4‑1).
- **Defecto del *layout* encontrado al probar:** la página medía más que la ventana por los avisos `sr-only` de `liv-button`. El arreglo va en #213 y su prueba en #214, en borrador.
- **El segundo factor de `dev.admin.sistema`:** una sesión de validación lo reinició y obligó a la persona a registrarlo de nuevo. Desde ahora ninguna sesión lo toca.

### 2026-11-14

- Feature 007, avance de la implementación (orquestador). Integrados D1 (#180), D2 (#179 y #181, ADR 0035 aceptado), B3 (#189), B4 (#183), B5a (#185), B5b (#184) y la serie `ui/` 8a (#187), 8b (#186), 8c (#182) y 8d (#188). Marcadas T1 a T10 y T18 a T22 en `tasks.md`.
- Decisiones de la persona en la H3 (se anotan en `plan.md` al cerrar la feature):
  - **8a (`Table`):** el nombre accesible se exige por `caption` o por `aria-label`, como dice el plan. El contorno de foco de la fila usa `:has(:focus-visible)` en lugar de `:focus-within`. Solo navega el enlace del año, no la fila. El borde inferior doble queda como en Figma. El `eslint-disable` justificado de los selectores de atributo se mantiene.
  - **B3:** dos huecos frente a H2‑4, el `INSERT` de `liv_app` sobre toda la tabla y la falta de `CHECK` de coherencia de la traza, se corrigen en un PR B3b con una migración nueva, antes de B6. La RLS que solo admite una transición queda anotada para la regla 3 del ERD y la feature 1.5.1, al cerrar.
  - **8d (iconos):** `ui/THIRD_PARTY_NOTICES.md` pasa a 40 iconos, con `plus` y `circle`, en el 8f, antes de 0.4.0.
- Pendientes menores anotados para el cierre:
  - T5 tocó `FlywayProfilesTest.java`, que no declaraba;
  - un comentario viejo en `CurrentUserTest.java:48`;
  - la descripción del conjunto `Icon` en Figma (40) y su sección;
  - `ChecklistItem` dibuja su propio círculo en lugar de usar `liv-icon`.
- Docker Desktop no arrancaba: había *sockets* viejos que Windows no deja borrar (error 1920) en `%LOCALAPPDATA%\Docker\run` y `%LOCALAPPDATA%\docker-secrets-engine`. Se resolvió renombrando las dos carpetas, y Docker las creó de nuevo.

### 2026-11-12

- **Feature 007 · Vigencias fiscales (1.4): diseño aprobado y H2 decidida.** La persona aprobó el diseño completo en LIV‑Diseño: los componentes nuevos, las modificaciones de `Button`, `Dialog` e `Icon` (cambio crítico de `liv-components`, aprobado de forma explícita) y las 3 pantallas de la sección «1.4 · Vigencias fiscales». Después tomó las 15 decisiones de la H2 con las recomendaciones del plan (PR #176):
  - autorizó migrar las tablas de vigencias con la lista previa a Flyway abierta (H2‑1), el `CHECK` del año calendario (H2‑2), los permisos nuevos (H2‑3), la RLS (H2‑4), el ADR 0035 (H2‑5) y la versión de `liv-components` en la serie 8a a 8f (H2‑15);
  - aprobó tres enmiendas a la spec: el límite de años futuros (H2‑6), la entidad auditada (H2‑7) y los códigos `V‑05` y `V‑06` (H2‑8);
  - eligió la fecha larga para fechas sueltas (H2‑13), el componente `RadioGroup` (H2‑12), la propiedad `Tone` de `Dialog` (H2‑11) y quitar el mensaje «Sin permiso» del diálogo (H2‑14).
  La H2 queda formal cuando la verificación acotada del paso 6 salga sin hallazgos altos. En paralelo, la sesión de Figma diseña H2‑11, H2‑12 y H2‑14.

- **Feature 006 · Pruebas *golden* en rojo (F0‑11): hecha, y con ella se cierra la Fase 0** (ADR 0031). Las tres condiciones se cumplen:
  - el *walking skeleton* funciona en local con las pruebas de navegador en verde;
  - el CI de cada proyecto es obligatorio en `main`;
  - F0‑02, F0‑10 y F0‑11 están hechos.
- **PR de la feature**, integrados por la persona después de su H3:
  - spec, plan y tareas: #168 (H1 y H2 del 2026-11-11);
  - D1, Doc. 04 v0.3: #169;
  - B1a, la base común: #170;
  - B1b, liquidación L1 a L15 (*issue* #171): #172;
  - B2, cuenta corriente C1 a C9 (*issue* #173): #174.
- **Revisión:** cada PR de código pasó dos rondas de revisión adversarial de nivel alto y las cuatro lentes.
- **Cierre:**
  - cada criterio de `spec.md` marcado con su prueba: los de comportamiento, con su prueba *golden* en rojo;
  - las tareas de `tasks.md` marcadas;
  - en `plan.md`, la errata de la frontera (la modalidad viaja en `EMISSION` en C1, C2, C3 y C6) y las decisiones de las H3;
  - el *roadmap* con la 006 en «Hecho» y la Fase 0 cerrada;
  - el glosario (`docs/arquitectura/01` §15), con «prueba *golden*» y «*fixture*».
- **Desvíos del plan, aceptados en las H3:**
  - B1 entró en dos PR (B1a y B1b);
  - B1b y B2 pasaron del tamaño estimado;
  - C4 también depende del pendiente 9 del Doc. 04 §14.
- **Las sesiones de las tareas y este cierre** los hizo la sesión de diseño a pedido de la persona, no el orquestador.
- **Siguiente:** la primera feature de la Fase 1, que elige la persona.

### 2026-11-11

- **Seguimiento de la feature 005 (referencias y reglas):** tres PR, uno por proyecto y cada uno por su proceso:
  - comentario de `jurisdiction/package-info.java` (#165, integrado): flujo directo;
  - `AGENTS.md` §5.1 y §5.2 (#166, integrado): RLS de `ledger` y tasa nacional, redondeo de los intereses con sus pendientes 2 y 12 sin resolver, imputación a la vigencia más antigua y CJ02, CJ15 y CJ16;
  - documentos de arquitectura y constitución (#167, a la espera de la H3 de la persona): `docs/arquitectura/00` pasa a la versión 1.1 (documentos base 01 a 05 y fase 5 con el Doc. 05), `docs/arquitectura/01` a la 1.2 (CJ01–CJ16, saldos como vista normal y formatos del archivo bancario del Doc. 04 v0.2) y `docs/arquitectura/03` a la 1.1 (vista de saldos normal); `tech-stack.md` y `mission.md` alineados con el Doc. 03 v0.5 y el Doc. 05. Es una alineación con documentos ya aprobados, no una decisión nueva: sin ADR.
  No se resolvió ningún `PENDIENTE`. La marca «Latest» de la *release* 1.1 queda como propuesta en §6, punto 4.
- **Empieza la feature 006 · Pruebas *golden* en rojo (F0‑11)**, por decisión de la persona, después de integrar el cierre de la 005 (PR #163). La sesión de diseño, de nivel alto, escribe la spec para la H1. Los ejemplos del Doc. 05 §4.3 quedan fuera, como fijó la decisión 14 de la H1 de la 005.
- **Seguimiento de la 005 en curso**, en una sesión aparte que arrancó la persona: las referencias y las reglas pendientes de §6, punto 4.
- **Feature 005 · Cartera y recaudo: hecha.** Fue la primera feature con el orquestador (ADR 0033). La implementación entró en 10 PR, cada uno con su revisión adversarial de nivel alto, las cuatro lentes y la H3 de la persona:
  - R0: ADR 0034 (#152 y #154);
  - R2: ERD 2.2 (#156 y #159);
  - R3b: anexos 1.1 (#153);
  - B0: pruebas por versión (#158);
  - B1: esquema 1.1 (#160);
  - R1: Doc. 05 (#161);
  - R3a: Doc. 04 v0.2, Doc. 03 v0.5 y Excel (#157);
  - R4: `AGENTS.md` y referencias (#162).
- **Cierre (T20):**
  - cada criterio 005‑01 a 005‑22 marcado con su evidencia;
  - la *release* `jsonschema-config-jurisdiccion-v1.1` comprobada contra `main` (T17);
  - las decisiones de la persona en las H3 registradas en `spec.md` («Ajustes aprobados en las H3») y en `plan.md`;
  - el roadmap con la feature en «Hecho», la Fase 5 en el *backlog* según el menú del Doc. 05 y el validador CJ01–CJ16;
  - el glosario (`docs/arquitectura/01` §15) con los términos de cartera.
- **Desvíos del plan:**
  - B1 se integró antes que R1 y R3a, y las referencias adelantadas se cerraron al integrar estos dos;
  - el ERD 2.2 entró en dos PR, porque el #156 se integró antes de los cambios de su H3;
  - el ADR 0034 entró «Propuesto» y se aceptó en un PR aparte (#154).
- **Queda para después** (§6, punto 4): referencias que todavía dicen «CJ01–CJ14» o «Doc. 05 pendiente» fuera del alcance de R4, `AGENTS.md` §5.1 y §5.2, la marca «Latest» de la *release* 1.1 y la verificación jurídica de la UVT, las tasas y la fórmula de intereses.
- **Siguiente:** F0‑11, pruebas *golden* en rojo, que cierra la Fase 0.

### 2026-11-09

- **Feature 005: ADR 0034 aceptado, anexos congelados y empieza la ola 2.**
  - **R0 (T3 y T4):** el ADR 0034, «Casos comunes por versión», entró como «Propuesto» en el PR #152. La persona lo aceptó en la H3, y la aceptación quedó registrada en el PR #154.
  - **R3b (T7 a T9, PR #153):** la persona resolvió en la H3 los 9 puntos de forma que dejaron las revisiones, con las recomendaciones del orquestador.
    - `recaudo.bancos[].cuenta_recaudo` pasa a `cuenta_recaudo_ref`, una referencia opaca al gestor de secretos, porque las cuentas son datos restringidos (`docs/arquitectura/02` §6).
    - `prescripcion.inicio_termino` admite `FECHA_PRESENTACION_DECLARACION`.
    - `estatuto_municipal` pasa a `estatuto_territorial`.
    - La plantilla deja `intereses_mora` en `PENDIENTE`.
    - `antiguedad` pasa a `POR_CONFIRMAR` (pendiente 19).
    - Los puntos 2, 4, 5 y 9 quedan como estaban.
    - Con la segunda ronda sobre esos cambios, la persona aprobó la H3, que congela los YAML en el *commit* `6f2c817`. El PR se integra después de B1.
    - La spec, el plan y `tasks.md` todavía usan los nombres anteriores. Los nuevos se pasan en los *briefs* de R3a y B1, y se llevan a la spec y al plan al cerrar la feature.
  - **Ola 2:** B0 (pruebas por versión) y R3a (Doc. 04, Doc. 03 y Excel) en paralelo con R2. R1 espera a que termine R2, porque necesita sus nombres de tablas, y a que haya un hueco: máximo tres sesiones a la vez.

- **Feature 005: `tasks.md` integrado y empieza la ola 1.**
  - **Tareas (PR #150):** 20 tareas en los 8 PR del plan.
  - **Huecos que señaló la fase Tareas, resueltos por el orquestador con la spec y el plan:**
    - `backend/README.md` entra en T6 y T16;
    - `cartera.sanciones.uvt` va en `POR_CONFIRMAR`, porque la spec manda sobre la tabla del plan;
    - R1 empieza con T2 terminada;
    - las filas del Doc. 05 §14 que agregan R3a y R4 no chocan, por el orden obligatorio.
  - **Ola 1, en paralelo, con sesiones de nivel estándar:** R2 (ERD 2.2), R0 (ADR 0034) y R3b (anexos).

- **Feature 005 · Cartera y recaudo: plan aprobado (H2) y empieza la fase Tareas.**
  - **Revisión:** el plan pasó dos rondas de revisión adversarial con dos revisores ciegos de nivel alto.
    - Primera ronda: 1 crítico y 7 altos.
    - Segunda ronda: 0 críticos y 5 altos.
    - Todo quedó corregido. Como seguían apareciendo altos, la persona pidió una verificación independiente de las correcciones de la segunda ronda: apto para H2, con 3 observaciones medias, 2 bajas y 1 nota, que se corrigieron antes de aprobar.
  - **Decisiones de la persona:**
    - aprobó la H2 (P1 a P19, `spec/features/005-cartera-y-recaudo/plan.md`);
    - eligió la opción (a) de P19: `administration_id` y política RLS en `ledger.tax_account_movement` y en las demás tablas de `ledger` que no lo tienen;
    - aprobó, según §4.5, que B0 y B1 cambien por versión las pruebas del esquema de configuración, sin debilitar las de la 1.0.
  - **Integración:** la spec y el plan entraron a `main` en el PR #147.
  - **Siguiente:** la fase Tareas, en la sesión `f005-tareas` de nivel estándar.
  - **El plan deja pendientes:**
    - el ADR 0034 se acepta en la H3 de R0;
    - el cambio de reglas de `AGENTS.md`, en la H3 de R4.

### 2026-11-08

- **Feature 005 · Cartera y recaudo: empieza con el orquestador y se aprueba su H1.**
  - **Origen:** la persona trabajó en su proyecto de claude.ai «Liquidacion de impuestos vehicular» reglas que el repositorio no tiene:
    - el Doc. 05 v0.1 (Módulo 5: intereses de mora, sanciones, prescripción, cartera histórica y cortes);
    - el Doc. 04 v0.2 (bancos, formatos Asobancaria 2001 y CSV canónico, y la imputación a la vigencia más antigua, aprobada);
    - las secciones `recaudo` y `cartera` del YAML de Ipiales;
    - `Formatos_Intercambio_Recaudo.xlsx`.

    El orquestador los copió, con SHA‑256 verificado contra el original, a una carpeta local que Git ignora (`.entrada-claude-ai/`), como insumo de datos.
  - **Decisión de la persona:** la pasarela de pagos (Wompi) queda para después del piloto, como dicen la misión y el roadmap (P8 y P9). Quedan fuera de esta feature el Doc. 04 v0.2 §12.3, WP‑01 a WP‑09, CA‑4.14 a CA‑4.17 y `recaudo.pasarela`.
  - **Spec (H1):** la escribió la sesión de diseño (PR #147, borrador): 22 criterios y 14 decisiones. La persona la aprobó con las 14 recomendaciones. Entre ellas:
    - los códigos del Doc. 05 se renombran a `CH`, `MO` y `PS` para no chocar con OB, IN y PR;
    - se reutilizan las tablas de `portfolio` que el ERD ya tiene;
    - la UVT y la fórmula de intereses quedan `POR_CONFIRMAR` hasta verificarlas con la fuente oficial;
    - el esquema 1.1 es compatible con el 1.0;
    - F0‑11 no espera a esta feature.
  - **Siguiente:** la misma sesión hace el plan (H2), con revisión adversarial de nivel alto.
- **Feature 004 · Esquema de la configuración de jurisdicción (F0‑10) hecha:** spec, plan y tareas cerrados, con cada criterio marcado con su prueba del backend (`spec/features/004-esquema-configuracion-jurisdiccion/`). Decisión del responsable al cerrar: los pasos 4 y 5 del plan (el validador de los anexos en `tools/config-jurisdiccion/` y sus dos *checks* en el *ruleset*) y el criterio 004‑13 pasan a la feature 1.5.9, para no agregar más verificaciones de CI ni *rulesets* en este punto; se anula la decisión 3 de la H2 (la ruta crítica nueva). Las decisiones de la H3 de los PR #141, #142 y #144 quedan en `plan.md`. `docs/arquitectura/01` pasa a la versión 1.1 (§5.3: publicación al integrar y versiones inmutables). En la Fase 0 solo falta F0‑11. La guía del desarrollador se ajustó al cierre. Pendiente de seguimiento: la *release* 1.0 quedó marcada como «Latest» en GitHub; se revisa con el arreglo de `publish` del backend.
- **Decisión del responsable: quien dirige el trabajo decide.** La excepción de `AGENTS.md` §4.3 se mantiene y se extiende: la persona que dirige el trabajo (la que interactúa con el agente) cumple todos los papeles humanos, H1, H2, H3 y las aprobaciones de §4.5, y revisa e integra sus propios PR. Nada depende de una persona fija. Un agente nunca aprueba ni integra. No se cambia la protección de `main` ni `CODEOWNERS`.
- **Guía del desarrollador** (`docs/guia-del-desarrollador.md`), para entregar el proyecto: qué está hecho, las primeras tareas (terminar la feature 004 y F0‑11, que cierran la Fase 0), las lecturas en orden, los accesos que da el responsable (al sumarse una segunda persona termina la excepción del equipo de una persona), las trampas conocidas y los pendientes que no bloquean el cierre. Enlazada desde el `README.md`. Flujo directo: documentación sin reglas nuevas.
- **Feature 004 · paso 3 (T6) en el PR #144**, a la espera de la H3 (cambio de `.github/` aprobado de forma explícita por el responsable):
  - **Qué se hizo:**
    - `backend-contracts-pr.yml`: paso nuevo en «backend · contratos (Q08)», solo en la pierna `backend`. Corre `jsonschema.sh check HEAD^1` sobre el *merge commit* (`fetch-depth: 2`) con el *script* y `lib.sh` de un *worktree* de la base, así que un PR no puede debilitar a su juez. Falla cerrado si no hay `HEAD^1` o si hay esquemas y ningún *script*; si la base no tiene el *script*, juzga el del PR, que no puede cambiar a la vez los esquemas;
    - `backend-main.yml`: trabajo propio «backend · publicar esquemas», sin `needs`, solo en `main`, con `contents: write` y su propio grupo `concurrency` sin cancelar. Al integrar el PR se publica la *release* `jsonschema-config-jurisdiccion-v1.0`;
    - `aplica.sh` y los nombres de los *checks* no cambian. `tasks.md` y `ESTADO.md` van en el mismo PR porque solo cambia la raíz.
  - **Revisión:** adversarial con dos revisores de nivel alto y las cuatro lentes (riesgo en nivel alto), sin críticos ni altos; la descripción del PR tiene el resumen.
  - **Pendiente del responsable:** integrar el PR (publica la 1.0), y decidir sobre las etiquetas `jsonschema-*` en el *ruleset* de etiquetas y sobre endurecer `jsonschema.sh` (en la descripción del PR).
- **Feature 004 · paso 2 (T4 y T5) en el PR #142**, a la espera de la H3:
  - **Qué se hizo:**
    - `backend/contracts/scripts/jsonschema.sh` con `check <referencia>`: una versión del esquema o de sus casos que existe en la base no cambia ni se quita; todo tiene la forma `<nombre>/<MAYOR.MENOR>[.casos].json`, con su pareja; el nombre no se repite con un contrato OpenAPI; `HEAD` conserva el *script* y sus pruebas; la carpeta del proyecto no pasa por un enlace simbólico;
    - y `publish`: la *release* `jsonschema-<nombre>-v<MAYOR.MENOR>` con el protocolo de `publish.sh`. Los dos leen lo guardado en Git, no los archivos del disco;
    - los escenarios están en `test/jsonschema-escenarios.sh`, que `run.sh` carga y exige (211 comprobaciones en el `run.sh` completo, con `dash` y el `gh` falso), más el README y el CHANGELOG del backend. No se tocó `.github/` ni se publicó ninguna *release*.
  - **Revisión:** adversarial con dos revisores de nivel alto y las cuatro lentes, en dos rondas, sin críticos. Se corrigieron los dos hallazgos altos de la primera ronda (la comprobación leía los archivos del disco y no los guardados en Git, y un enlace simbólico en la ruta del proyecto la engañaba) y los medios.
  - **Decisiones del responsable (2026-11-08):**
    - las *releases* con archivos de más no se detectan (también pasa en `publish.sh`): se arregla en un PR aparte, para los dos *scripts*, después de este;
    - las guardas comprueban que existan el *script* y sus pruebas, no su contenido: se acepta y se anota en los Riesgos de `plan.md` en el paso 6, a la espera de CODEOWNERS cuando haya una segunda persona.
  - **Para el paso 3 (detalle en el PR):** juzgar el *merge commit* con `fetch-depth: 2`, un grupo `concurrency` en la publicación y los *scripts* de la base.
- **Orquestador de la feature en curso (ADR 0033), decidido por el responsable:**
  - la *skill* `liv-orquestador` dirige la feature en curso: lanza cada fase y cada tarea en una sesión nueva, paraleliza solo dentro de la feature lo que no depende de otra tarea ni comparte recursos (hasta tres sesiones a la vez), supervisa, valida y escala a la persona;
  - se mantiene una sola feature a la vez; la persona elige cuál empieza, aprueba H1, H2 y H3 de cada PR y lo integra. El orquestador no integra de ninguna forma;
  - las plantillas de `tasks.md` y `plan.md` declaran el proyecto, las dependencias y los recursos;
  - solo el orquestador escribe `ESTADO.md`, el roadmap, el glosario y las marcas de `tasks.md` y `spec.md`, y eso prevalece sobre las demás reglas; `ESTADO.md` tiene ahora el tablero «Trabajo en curso» en §1;
  - la feature 004 termina con las reglas anteriores;
  - cambian `AGENTS.md` §4.3, §4.4, §7, §9, §10 y §11, `CLAUDE.md`, el doc. 05 (versión 1.1), las *skills* `liv-estado`, `liv-sdd-feature` y `liv-figma`, `spec/README.md` y el roadmap;
  - pasó una revisión de legibilidad y una adversarial de nivel alto, y sus hallazgos se corrigieron.
- **Feature 004 · paso 1 (T1 a T3) en el PR #141:** el esquema `backend/contracts/jsonschema/config-jurisdiccion/1.0.json`, sus casos comunes de carga y de validación (`1.0.casos.json`) y las pruebas del backend: carga segura del YAML con el subconjunto portable, un caso por criterio, mutación de cada nodo de las copias de los anexos contra la clase de cada campo y meta‑prueba (004‑11). Revisión adversarial con dos revisores de nivel alto y las cuatro lentes, en dos rondas: sin críticos; los altos y los medios propios se corrigieron. Quedan para el responsable, antes de integrar: aceptar las reglas de carga y el anclaje de los patrones que la revisión agregó al plan, y cinco decisiones de contenido del esquema (descritas en el PR).
- **Feature 004 · tareas:** `spec/features/004-esquema-configuracion-jurisdiccion/tasks.md`, con las tareas T1 a T12 de los seis pasos del plan, un PR por paso y en su orden. No entró en el PR #138.
- **Feature 004 · Esquema de la configuración de jurisdicción (F0‑10), spec (H1) y plan (H2) aprobados:** `spec/features/004-esquema-configuracion-jurisdiccion/` (PR #138).
  - **Alcance:** el esquema 1.0 en JSON Schema solo valida la forma del YAML (CJ01). CJ02–CJ14 quedan para el validador de la feature 1.5.9.
  - **Decisiones del responsable en la H1:**
    - la configuración publicada vive en un esquema propio de la base, `jurisdiction`, no en `core` (resuelve el pendiente del ADR 0003). El Doc. 03 §5.6 y el Doc. 01 se ajustan con la feature 1.5.9;
    - el esquema exige solo seis secciones (las de un municipio que no liquida, Doc. 03 §5.5);
    - es estricto: rechaza las claves que no declara;
    - describe los dos anexos tal como están, sin `fuente`, que ningún YAML tiene.
  - **Plan:** el esquema es un contrato del backend, publicado como *release* `jsonschema-config-jurisdiccion-v1.0`; la raíz valida los anexos contra lo publicado, con el validador de la rama base como juez. Validadores nuevos (`networknt json-schema-validator` en el backend y `jsonschema` de Python en la raíz) en el ADR 0032, aceptado. Revisión adversarial con dos revisores de nivel alto, en dos rondas, sin críticos. Los 12 altos de la primera ronda y los 2 de la segunda se corrigieron en el plan. Como no hubo tercera ronda, estos 2 últimos se llevaron a la H2.
  - **Decisiones del responsable en la H2:** aprobó el plan y aceptó el ADR 0032; ajustó tres criterios (`PENDIENTE` en los textos libres, `normas[].tipo` abierto y la validez real de las fechas en el validador de la 1.5.9), y decidió que `tools/config-jurisdiccion/**` sea ruta crítica (`AGENTS.md` §4.3), lo que se agrega con el validador de la raíz.
  - **Hallazgos para otras features**, en la spec: CJ06 frente a la modalidad C (0,20), claves que la plantilla no tiene y Ipiales sí, `ADMINISTRACION_DIRECTA` en distritos y los nombres de los estados del ciclo de vida.

### 2026-11-07

- **F0‑02 hecho:** cada ADR del 0001 al 0022 tiene su archivo en `docs/adr/` (PR #135, #136 y #137). Resumen solo lo que ya estaba documentado, sin cambiar ninguna decisión. Cada uno pasó una revisión de exactitud contra las secciones que cita.
  - **Pendientes documentados que quedaron a la vista:**
    - el esquema de la configuración de jurisdicción: `jurisdiction` en el doc. 01 frente a `core` en el documento funcional 03 (ADR 0003);
    - la retención documental (P7, ADR 0011);
    - el idioma de los mensajes de *commit* (ADR 0015);
    - el archivo `docs/glosario.md`, que el doc. 01 §15 nombra y no existe (ADR 0017);
    - la región de AWS (ADR 0020).
  - La fila del ADR 0018 en el doc. 00 §6 suma que el ADR 0022 también lo modificó.
  - Para cerrar la Fase 0 quedan F0‑10 y F0‑11.
- **Feature 003 · CI obligatorio en `main`: hecha.** La protección de `main` exige ahora la verificación de cada proyecto, los contratos y los *scripts* de CI, además del título y los secretos, y nadie puede saltársela (T5, aprobado por el responsable). Los PR de demostración #126 a #133, cerrados sin integrar, prueban cada criterio: la omisión cuando el proyecto no cambia, el bloqueo con una prueba rota o un contrato incompatible, un archivo movido, `.gitattributes` y las dos formas de cancelar. Con esto se cumple la condición 2 del cierre de la Fase 0 (ADR 0031). Faltan F0‑02, F0‑10 y F0‑11.
- **Feature 003, CI obligatorio en `main` (F0‑07), T1 a T4 en un PR de la raíz (integrado en el PR #125):** los *workflows* de PR de cada proyecto dejan de filtrar por ruta y corren en todos los PR.
  - **Decisión:** el trabajo `<proyecto> · cambios` llama a `.github/scripts/aplica.sh` (el de la rama base) y la verificación solo se omite si `cambios` terminó bien y dijo `false`. La regla es una lista de lo que no afecta (otros proyectos y documentación); `.github/`, la raíz y cualquier ruta desconocida hacen correr todo.
  - **Pruebas:** `.github/scripts/test/aplica.test.sh`, sobre repositorios temporales con un *merge* real, corre en el trabajo nuevo `sistema · scripts de CI`. Los contratos tienen el agregado `backend · contratos`, porque un trabajo de matriz omitido publica su nombre sin expandir.
  - **Documentación:** `docs/arquitectura/04` §9 (versión 1.1).
  - **Pendiente:** T5 (agregar `backend · verify`, `bff · verify`, `frontend · verify`, `ui · verify`, `backend · contratos` y `sistema · scripts de CI` al *ruleset* `main`, lo hace el responsable) y T6 (demostración). Hasta T5, el CI de los proyectos sigue sin ser obligatorio.
- **Fase 0, criterio de cierre (ADR 0031), decidido por el responsable:** se cierra con el *walking skeleton* en el entorno local y las pruebas de navegador en verde, el CI de cada proyecto obligatorio en `main` y F0‑02, F0‑10 y F0‑11 hechos. *Staging* pasa a antes de la primera entrega a usuarios.
  - Los demás pendientes tienen su momento en el ADR: MinIO y ClamAV con la primera feature que suba archivos; observabilidad, logs en JSON e imágenes antes de *staging*; tablas tributarias con su feature; regresión visual y *script* de *tokens* cuando se toquen.
  - La tabla de la Fase 0 quedó al día: F0‑05 hecho; en F0‑03 las *skills* de código hechas (siguen faltando la plantilla de PR y los ganchos), y en F0‑09 la auditoría hecha.
- **Feature 001, enmienda 4 (001-01 y 001-23), decidida por el responsable:** al abrir LIV a veces se veía un 404 en `/bff/login`, que solo se arreglaba con Ctrl+Shift+R. Chrome precarga `/bff/login` desde el historial y el BFF, que no inicia sesión con una precarga, respondía 404. Ahora una precarga recibe una página que, al abrirse, vuelve a pedir `/bff/login` como navegación, y no gasta el límite del inicio de sesión (T21c, PR #121 de `backend/bff/`, contrato `bff` 1.4.0).
  - **Revisión:** dos rondas, adversarial y las cuatro lentes. La primera versión redirigía a `returnTo` y dejaba entrar con la sesión abierta de quien estuviera antes; se rehízo.
  - **Falta:** probarlo en Chrome. Aparte, en el navegador integrado y sin poder reproducirlo en uno limpio, Keycloak reutilizó un `sid` ya cerrado en LIV y la API rechazó los inicios con 001-14 durante un rato.

### 2026-11-06

- **Skills de código para los agentes**, por flujo directo; en `ui/`, que es ruta crítica, con la aprobación del responsable. Los cambios de los `AGENTS.md` y de `CLAUDE.md` esperan su aprobación en cada PR. Siguen el código real de la feature 001 para que el agente no improvise la estructura:
  - `liv-migracion` y `liv-endpoint` (`backend/`, PR #115), `liv-pantalla` (`frontend/`, PR #116), `liv-prueba-e2e` (`e2e/`, PR #117) y `liv-componente` (`ui/`, PR #118);
  - el servidor MCP del CLI de Angular en modo de solo lectura, con la guía oficial y la documentación de la versión instalada, en `frontend/` y `ui/` (PR #116 y #118, donde los `.vscode/mcp.json` dejan de descargar la última versión con `npx -y`) y en la raíz, con el CLI de `frontend/`;
  - en la raíz, `AGENTS.md` §9 las lista y §1.1 refleja que `e2e/` y `tools/` ya existen;
  - no se agregan *skills* públicas de Spring Boot: no hay oficiales, y las de la comunidad chocan con la arquitectura del proyecto;
  - **decisiones del responsable** (2026-11-06):
    - **claves UUID versión 7 en lo nuevo**, como pide el doc. 01 §9: las tablas nuevas usan `DEFAULT uuidv7()` (PR #115). Lo de la feature 001 conserva la versión 4 y no se migra; así lo dice ahora el doc. 01 §9;
    - **`OnPush`, `input()`/`output()` y carga diferida** en las pantallas nuevas (PR #116), y una tarea aparte migra las de la feature 001;
    - **las pruebas localizan por rol y texto visible**, y `data-testid` solo si no hay ninguno de los dos (PR #117). Así lo dicen ahora los docs. 01 §11, 04 y 05 §9;
    - **el `.mcp.json` de la raíz se queda.**
- Frontend, convenciones de Angular 21 en las pantallas de la feature 001 (flujo directo, decisión del responsable del 2026-11-06):
  - `OnPush` en todos los componentes. No había `@Input` ni `@Output`;
  - carga diferida de Inicio, Sin permiso y Próximamente. La estructura general y «Error» siguen en el paquete inicial, con el motivo en `app.routes.ts`;
  - único cambio de comportamiento: si no llega el paquete de una pantalla diferida (red caída o despliegue nuevo), la persona va a «Error» en vez de quedarse ante una página en blanco (`withNavigationErrorHandler`). Lo decidió el responsable tras la revisión de `liv-revisor`;
  - pruebas unitarias y de navegador en verde, incluidas las del aviso de inactividad, que piden levantar el BFF con una sesión de 150 s.
- **Próximos pasos al día tras cerrar la feature 001:** se quitaron los PR ya integrados (#69, #70, #80 y #91), los contratos ya publicados, T19 y las decisiones de T21 (las tomó el responsable el 2026-11-05). Quedan las decisiones de identidad y del BFF (T16 a T18), la configuración de los contratos y T24.
- Scripts de desarrollo (flujo directo):
  - `sh tools/dev/iniciar.sh` levanta LIV completo en local con un solo comando: entorno, API, BFF y frontend. Verifica los requisitos y los puertos, espera a que cada servicio esté listo y muestra su registro si falla;
  - `sh tools/dev/detener.sh` lo detiene, conservando los datos salvo con `--borrar-datos`;
  - el README raíz los explica;
  - `AGENTS.md` §4.6 aclara que no son una herramienta de build. Esa aclaración espera la aprobación del responsable en el PR.

- **Feature 001 · Inicio de sesión: hecha.** Los 24 criterios de la spec están probados y la feature pasa a «Hecho» en el roadmap. El cierre de `tasks.md`:
  - **ERD versión 2.1:** los ajustes al modelo aprobados en H2:
    - `core.admin_user` con la identidad del proveedor y `last_login_at`;
    - las tablas `core.user_session` y `audit.import_cursor`;
    - las columnas nuevas de `audit.audit_event`;
    - los valores de `status` y `entity_type`;
    - los esquemas técnicos `platform` y `bff`.
  - **Doc. 01 versión 0.3:** la matriz de permisos de consulta del menú (§4.1).
  - **`AGENTS.md` §3.1** (aprobado por el responsable): el ERD tiene 65 tablas en 9 esquemas funcionales, más los técnicos `platform` y `bff`.
  - **Glosario (`docs/arquitectura/01` §15):** usuario funcionario, sesión, motivo de fin de sesión, rol y permiso, capacidades, evento de auditoría, proveedor de identidad, cierre por canal trasero, barrido de sesiones vencidas y límite de peticiones.
  - **Antes de producción, con T24:** imágenes, TLS, el e2e en CI, la CSP con *nonce* del frontend y las variables `LIV_BFF_TRUSTED_PROXIES` y `LIV_BFF_REPLICAS` del despliegue.

- Feature 001, **T19 hecha** (endurecimiento del BFF), en tres PR del BFF y uno de e2e:
  - **PR #106:** las sesiones vencidas terminan aunque la persona no vuelva. Un barrido con ShedLock avisa a LIV (`IDLE` o `ABSOLUTE`), revoca y borra, y reintenta si algo falla.
  - **PR #107:** cierre por canal trasero. Cuando el proveedor cierra una sesión, el BFF la termina al instante, también desde otra réplica.
  - **PR #108:** límite de peticiones (429), cabeceras de seguridad y `returnTo` con `%2F`.
  - **e2e:** el aviso de inactividad y el vencimiento en el navegador, con el BFF en una sesión corta.
  - **Enmienda 3 de la spec** (decisión del responsable):
    - 001-18: tres excepciones que se borran sin auditoría, con un error en el registro;
    - 001-21: volver a vincular a un usuario con otro proveedor queda fuera de alcance;
    - criterios nuevos 001-23 (límite de peticiones) y 001-24 (cabeceras).
  - **Spec:** quedan marcados los **24 criterios**.
  - **Pasan a T24:** la CSP con *nonce* del frontend y las variables `LIV_BFF_TRUSTED_PROXIES` y `LIV_BFF_REPLICAS` del despliegue.
  - **Pendiente:** el límite de las exportaciones, con la primera feature que exporte.
  - **Falta para «Hecho»:** el cierre de `tasks.md`: ERD, matriz de permisos, glosario y roadmap.

- Feature 001: el proyecto `e2e/` (T23, PR #104) quedó integrado. Tiene 18 pruebas de Playwright con axe, todas en verde contra el entorno local, y 5 capturas de referencia aprobadas por el responsable.
  - **Segundo factor:** las pruebas crean y borran sus propios usuarios con la API de administración de Keycloak, y calculan el código TOTP. El segundo factor de los usuarios de desarrollo no cambia.
  - **Spec:** quedan marcados **19 de 22** criterios. Se suman 001-01, 001-02, 001-09, 001-11, 001-12, 001-15, 001-16 y 001-19.
  - **Siguen abiertos:**
    - 001-10: espera a T19;
    - 001-21: falta definir cómo se vuelve a vincular a un usuario con otro emisor;
    - 001-22: su e2e necesita una sesión corta del BFF.
  - **F0‑12:** queda hecho con este e2e local (ADR 0030).
  - **Para dar la feature por «Hecho»:** falta cerrar o reasignar esos tres criterios, y hacer el cierre de `tasks.md` (ERD, matriz de permisos y glosario).

- ADR 0030, aceptado por el responsable: las pruebas de navegador (`e2e/`, Playwright) corren contra el entorno local, sin imágenes, `Dockerfile`, TLS ni CI.
  - **T23** pasa a ser el e2e local de la feature 001: funcionalidad, capturas de referencia y axe.
  - **T24, antes de producción:** las imágenes, `infra/` con TLS y el CI de e2e. No se despliega a producción sin T19 ni T24.
  - **Cambia también:** `AGENTS.md` §4.2 (paso 7) y la *skill* `liv-sdd-feature`. Cada feature con interfaz trae sus pruebas de navegador, y el agente las corre y revisa la pantalla contra Figma al validar.

- Feature 001, criterios de `spec.md`: quedan marcados **11 de 22**.
  - **Recién marcados:** 001-08, 001-14 y 001-17. Ya tenían su prueba, que ahora se anota en la spec. 001-08 lo prueba `identity/theme/check.sh` contra Keycloak real (PR #101).
  - **001-21:** se anotan sus pruebas, pero queda sin marcar. Falta probar que cambiar de proveedor solo cambia el vínculo (emisor, `sub`), y hoy no hay cómo volver a vincular a un usuario.
  - **Esperan la prueba e2e de T23:** 001-01, 001-02, 001-09, 001-11, 001-12, 001-15, 001-16, 001-19 y 001-22.
  - **Espera T23 y T19:** 001-10.
  - **`tasks.md`:** se marca la tarea aparte de F0-07 (PR #69 a #71).

- Feature 001, T22b (PR #99): el menú lateral pinta el tercer nivel (1.5.x y 1.6.x) como en Figma. Guarda qué ramas están abiertas: la persona puede contraerlas y ninguna se cierra sola. Revisión adversarial en dos rondas, sin críticos ni altos.
- Feature 001, T21b (PR #97): la aplicación no arranca durante la precarga del navegador; antes se veía un 404 en `/bff/login` al escribir la dirección. Espera a que la persona abra la página y decide con datos actuales. El README de la raíz («Problemas conocidos») lo refleja.

- Feature 001, T22a (PR #95): el frontend adopta `liv-components` 0.3.1, que el responsable publicó, y la cuadrícula de Inicio tiene filas iguales: todas las tarjetas miden lo mismo, como en Figma. T05b queda hecha con la 0.3.1 publicada.
  - **Revisión:** dos revisores adversariales ciegos, sin críticos ni altos; se hizo más robusta la prueba que lee las hojas de estilo.
  - **Sigue en la feature 001:**
    - el tercer nivel del menú en el frontend (1.5.x y 1.6.x);
    - T23 (`infra/` y e2e);
    - T19 antes de producción;
    - aceptar el ADR 0029;
    - los arreglos directos del 404 por la precarga y de `check.sh`.

- `README.md` de la raíz: nueva sección «Ejecutar LIV en local», con el paso a paso para levantar todo el sistema. Cubre entorno, API, BFF y frontend, cómo entrar, cómo crear un usuario, cómo detener y los problemas conocidos de la primera prueba completa. Los `README.md` de cada proyecto no cambian; la sección enlaza a ellos. Flujo directo (documentación).
- Feature 001, T05b (PR #92): `ModuleCard` se estira con su celda (`liv-components` 0.3.1), por la prueba de Inicio del responsable: las tarjetas de módulo medían lo que su texto, y el diseño las pide iguales.
  - **Cómo:** el anfitrión pasa a `flex` y el enlace a `flex-1`, sin altura fija, así que quien usa el componente conserva el control. Hay una historia nueva, «Cuadrícula de Inicio».
  - **Verificación:** prueba en rojo primero y medición en un navegador: 158 px por tarjeta en la primera fila, como en Figma.
  - **Revisión:** dos revisores adversariales de nivel alto y las lentes. Sin críticos ni altos; por sus hallazgos se cambió `height: 100%` por `flex`.
  - **Sigue:**
    - un humano publica la 0.3.1;
    - T22a adopta la 0.3.1 en el frontend con filas iguales en Inicio;
    - de la prueba de Inicio quedan además dos arreglos directos: la precarga del navegador, que hacía ver un 404 en `/bff/login`, y que `check.sh` revise los permisos de `liv_owner`.

### 2026-11-05

- Feature 001, T05a (PR [#91](https://github.com/jorgearaujoSap/liv/pull/91), `ui/`): `NavItem` de tres niveles en `liv-components`.
  - **Qué hace:** `NavItem` gana `subgroup` (opción de segundo nivel que se expande, sin icono, a 44 px; Active solo con texto y sin relleno) y `nested` (tercer nivel, a 60 px), según el diseño aprobado del 2026-11-05. Historias de cada variante y estado.
  - **Versión 0.3.0** y su sección en el `CHANGELOG.md`: **un humano publica** desde `main` tras integrar el PR.
  - **Pruebas:** 398 en `npm test` (con axe); lint, formato, empaquetado y Storybook en verde.
  - **Revisión:** adversarial con dos `liv-revisor-critico` ciegos y las cuatro lentes, dos rondas; ninguna dejó críticos ni altos. **Sin tercera ronda** para las últimas correcciones. Resumen en `tasks.md` (T05a) y en el PR.
  - **Decisiones para el responsable (PR):** el peso del texto de `Subgroup` Active como única señal sin color; el Hover del subgrupo activo y Active+Disabled, que Figma no define; sin capturas de regresión visual (no hay mecanismo).
  - **Falta:** publicar la 0.3.0 (un humano) y usarla en el frontend (otro PR, con la versión exacta).

- Feature 001, el responsable funcional aprobó el diseño del tercer nivel del menú (1.5.x y 1.6.x) en Figma.
  - **Aprobado:** `NavItem` con `Type=Subgroup` y `Type=Nested`, y el marco de referencia «Menú · tres niveles». La sección de `03 Pantallas` y las descripciones de `NavItem` y `SideNav` quedaron marcadas «✅ Aprobado 2026-11-05».
  - **Falta** (tareas aparte, en este orden):
    - la variante en `liv-components` (`ui/`, otro PR, con versión nueva y regresión visual: modificar un componente existente es un cambio crítico; solo un humano publica en npm);
    - su uso en el frontend (otro PR, después de publicar la versión).
  - **Sigue abierto:** si el menú del módulo 1 se abre solo con la opción actual o recuerda lo abierto.

- Feature 001, diseño del tercer nivel del menú (1.5.x y 1.6.x) en Figma, pendiente de aprobación del responsable funcional (decisión del 2026-11-05 sobre T22).
  - **Qué se diseñó:**
    - [NavItem](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=22-147) (`02 Componentes`) gana `Type=Subgroup` (opción de segundo nivel que se expande, con chevron: `chevron-right` cerrado y `chevron-down` abierto) y `Type=Nested` (tercer nivel, sangrado 16 px más que `Subitem`), cada uno con Default, Hover, Active y Disabled; el estado Active de `Subgroup` solo cambia el color del texto para no apilar tres barras azules;
    - marco de referencia [Menú · tres niveles](https://www.figma.com/design/s2r2Kdu31sQW5CmVeQNyZb/LIV-Dise%C3%B1o?node-id=51-1519) (`03 Pantallas`, sección propia marcada «pendiente de aprobación»): módulo Administración abierto, 1.5 expandido con 1.5.3 como pantalla actual, 1.6 cerrado, opciones sin construir deshabilitadas y el menú que se desplaza cuando no cabe; los textos largos pasan a dos y tres líneas;
    - las descripciones de `NavItem` y `SideNav` documentan el nivel 3.
  - **Todo con estilos y componentes existentes:** sin colores, textos ni sombras nuevos; las variantes nuevas se hicieron a partir de las de `Group` y `Subitem`.
  - **Falta:**
    - la aprobación del responsable funcional;
    - la variante en `liv-components` (`ui/`, otro PR, con versión nueva y regresión visual: modificar un componente existente es un cambio crítico) y su uso en el frontend (otro PR);
    - decidir si el menú del módulo 1 se abre solo con la opción actual o se recuerda lo abierto.

- Feature 001, decisiones del responsable sobre T22 (PR #89 y #90):
  - **Aceptadas:**
    - el ADR 0029: `axe-core` 4.14.0 como dependencia de desarrollo de `frontend/`, para la prueba de accesibilidad de cada pantalla (el contraste, en T23);
    - el texto del aviso del límite de 8 horas, que no estaba en Figma;
    - el grupo de módulo del menú lateral habilitado aunque todo lo suyo esté sin construir, como en Figma.
  - **Pasa a una tarea aparte:** diseñar el tercer nivel del menú (1.5.x y 1.6.x), primero en Figma y, si hace falta, en `ui/`. Mientras tanto se pintan dos niveles.
  - **Sigue sin hacerse:** la pantalla local de «sesión terminada» (no está en los diseños aprobados).

- Feature 001, T22 (PR [#89](https://github.com/jorgearaujoSap/liv/pull/89), `frontend/`): estructura general y pantallas del frontend.
  - **Qué hace:**
    - estructura general (`SideNav`, `AppHeader`) con el menú que arma `core/navigation/menu-presentation.ts` a partir de las capacidades: solo lo permitido y las opciones `COMING_SOON` deshabilitadas (001-02, 001-15);
    - Inicio, Aviso de sesión por expirar, Sin permiso (403), Próximamente, Cargando y Error, según sus diseños de Figma (nodos `26:793`, `26:1157`, `26:1454`, `29:1689`, `26:1640` y `26:1672`), comparadas a mano en el navegador;
    - ruta `opcion/:code` con `capabilityGuard` para abrir cualquier opción por URL (001-16);
    - contrato `bff` 1.1.0 adoptado;
    - regla de ESLint: las pantallas solo usan `liv-components`, sin estilos propios.
  - **Pruebas:** 253 de Vitest (con axe por pantalla) y 89 de `node --test`; lint, formato y build en verde; `frontend · verify` en verde.
  - **Revisión:** adversarial con dos `liv-revisor-critico` ciegos y las cuatro lentes, dos rondas. La segunda dejó 1 alto (callar el 401 dejaba «Cargando» colgado, una regresión de la primera corrección), corregido con prueba primero **sin una tercera ronda**. Resumen en `tasks.md` (T22) y en el PR.
  - **Ajustes:** ver el plan, «Ajustes de T22».
  - **Decisiones para el responsable (PR de la feature):**
    - `axe-core` 4.14.0 en `frontend/` sin ADR (`AGENTS.md` §4.5): **ADR 0029 propuesto**; el PR no debe integrarse sin decidirlo;
    - el texto del aviso del límite de 8 horas, que no está en Figma;
    - el tercer nivel del menú (1.5.x y 1.6.x), sin diseño;
    - el grupo de módulo habilitado en el menú lateral aunque todo lo suyo esté sin construir, frente a la tarjeta deshabilitada de Inicio;
    - la pantalla local de «sesión terminada»: no se inventó.
  - **Falta:** T23 (infra y e2e), que cubre el contraste de color, la prueba visual y los flujos de 001-01 a 001-22 en un navegador real.

- Feature 001, decisiones del responsable sobre los 8 pendientes de T21 (PR #84):
  - **Aceptadas:**
    - la CSP con `style-src 'unsafe-inline'` para validar con usuarios;
    - el aviso a 5 minutos del límite absoluto;
    - las rutas de T22;
    - que todo 403 de `/api/**` que no sea anti-CSRF lleve a «sin permiso».
  - **Corregidas:**
    - `bff.yaml` 1.1.0 declara el 403 anti-CSRF con `code` 001-12, también en `/api/**` (PR #86);
    - `redirectToLogin` avisa el cierre a las demás pestañas (PR #87).
  - **Pasan a T19:** el *nonce* de la CSP y `returnTo` con `%2F`.
  - **Pasa a T23:** el CI de la imagen del frontend, que necesita aprobación.

- Feature 001, T21 (PR #84, `frontend/`): núcleo de sesión del frontend e imagen con nginx.
  - **Qué hace:**
    - `SessionService` sobre `BffApi`, `authGuard` con `returnTo` y `capabilityGuard` (403 y «Próximamente») sobre `PlatformApi`;
    - interceptor con `X-Correlation-Id`, token anti-CSRF, reintento tras un 401 una vez y solo en lecturas o con `Idempotency-Key`, y recarga de capacidades tras un 403;
    - `IdleService`: aviso a los 13 de 15 minutos con una sola consulta a `/bff/session` (sin sondeo ni `/api`), aviso aparte del límite de 8 horas y `BroadcastChannel` entre pestañas;
    - cierre de sesión con navegación completa;
    - `nginx.conf` (CSP, HSTS, `Referrer-Policy`, `nosniff`, `no-store` salvo archivos con hash) y `Dockerfile` en dos etapas con `nginx-unprivileged` fijado por digest y usuario 101, verificado en un contenedor de solo lectura.
  - **Pruebas:** 135 de Vitest y 27 de `node --test`; lint y build en verde.
  - **Regla de ESLint de T20:** no hizo falta ampliarla.
  - **Revisión:** adversarial con dos `liv-revisor-critico` ciegos y las cuatro lentes, dos rondas; la segunda dejó 2 altos (regresiones de `IdleService`) que se corrigieron con prueba primero **sin una tercera ronda**. Resumen en `tasks.md` (T21) y en el PR.
  - **Falta:** T22 (pantallas) y T23 (e2e). Decisiones para el responsable (PR #84): la CSP con `style-src 'unsafe-inline'`, el 403 de una mutación, `returnTo` con `%2F`, el 403 anti-CSRF fuera de `bff.yaml`, el cierre entre pestañas por expiración y el trabajo de CI de la imagen.

- Feature 001, T20 (PR #82, `frontend/`): el frontend adopta `liv-components` 0.2.0 y los contratos.
  - **Qué hace:**
    - `liv-components` 0.2.0 con versión exacta y `ng-openapi-gen` 1.1.0;
    - `api-spec/versions.json` fija versión y SHA-256 de `core`, `platform` y `bff` 1.0.0 (los SHA-256 coinciden con los publicados en las *releases*); `npm run api:update` descarga sin *token*, verifica y no cambia nada si uno falla;
    - cliente generado en `src/app/api/{core,platform,bff}/`;
    - `proxy.conf.json` hacia el BFF (`localhost:8081`), comprobado arrancando `ng serve`;
    - regla de ESLint: `HttpClient` y las demás vías de llamada HTTP solo en las carpetas de los contratos de `src/app/api/`.
  - **Pruebas:** 6 de Vitest y 41 de `node --test` (descarga y verificación, cliente guardado igual al generado, reglas de ESLint); lint y build en verde.
  - **Revisión:** adversarial con dos revisores ciegos y la lente de legibilidad; resumen en `tasks.md` (T20) y en el PR.
  - **Falta:** T21 (núcleo) y T22 (pantallas). Decisiones para el responsable (PR #82): «servicios de datos» = el cliente generado, un cliente por contrato y `npm test` con las pruebas de los *scripts*.

- Feature 001, T18 (PR #80): reenvío a la API y sesión mínima del BFF, con el alcance del 2026-11-03.
  - **Qué hace:**
    - `/api/**` va a `liv-api` con el *token* de la sesión y `/internal/**` no se enruta;
    - CSRF por cookie y cabecera;
    - 15 minutos de inactividad y 8 horas de duración máxima, comprobada en cada petición;
    - `GET /bff/session` sin extender la sesión y `POST /bff/session/keepalive` que renueva siempre el *token*;
    - `invalid_grant` termina la sesión con 401;
    - el contrato `bff.yaml`, que necesita T20, y la copia de los *scripts* de Q08 en el BFF.
  - **Revisión:** adversarial con dos revisores críticos ciegos y las cuatro lentes: ningún crítico ni alto en las dos rondas; los medios coincidentes (el `scope` del navegador, el *token* CSRF como parámetro, `LOGOUT` en lugar de `ABSOLUTE`, la API con cookies, el 502 sin contrato) se corrigieron con prueba en rojo primero.
  - **Pruebas:** 219 en `./mvnw verify`, contra PostgreSQL y un proveedor OIDC genérico reales.
  - **Falta:** T19 (endurecimiento antes de producción) y, para el frontend, T20 a T22. Las decisiones del responsable están en el plan, «Ajustes de T18».
- Feature 001, T17 (PR #79): inicio y cierre de sesión del BFF, con el alcance mínimo del 2026-11-03.
  - **Qué hace:**
    - `/bff/login` con código, PKCE, `prompt=login` y `returnTo` validado;
    - al volver, cambia el id de sesión y llama a `StartSession` con el *token* de servicio y el del usuario;
    - si LIV rechaza, o falla cualquier paso, revoca el *refresh token*, borra la sesión y vuelve a `/bff/login`;
    - `POST /bff/logout`: `EndSession`, revocación y borrado, y responde la ruta de inicio de sesión;
    - Spring Session JDBC con los *tokens* cifrados, y la comprobación del rol `liv_bff` en cada conexión (pendiente de T16).
  - **Revisión:** adversarial con dos revisores críticos ciegos y las cuatro lentes. Los dos encontraron los mismos 2 altos (el token de servicio caído dejaba una sesión a medias y salir no cerraba nada), corregidos con prueba en rojo primero; segunda ronda sin críticos ni altos.
  - **Pruebas:** 167 en `./mvnw verify`, contra PostgreSQL y un proveedor OIDC genérico reales.
  - **Falta:** T18 (reenvío a la API, CSRF, inactividad, límite absoluto, `keepalive`, `/bff/session`) y T19. Las decisiones del responsable están en el plan, «Ajustes de T17».
  - **CI:** `gitleaks` marcó dos literales de cabecera de JWT y una clave de relleno en las pruebas, y se reescribieron los commits de la rama para quitarlos.
- SDD adaptativo (ADR 0028, aceptado por el responsable el mismo día), a su pedido: antes de escribir una spec, el agente evalúa la solicitud. El SDD sigue siendo la metodología principal; no se instala ODD ni otra metodología.
  - **Criterios de SDD** (`AGENTS.md` §4.3): reglas, contratos y datos, riesgo y rutas críticas, arquitectura, interfaz, y alcance ambiguo o grande. Con uno basta para ir por el SDD; ante la duda, también.
  - **Flujo directo:** reemplaza al tipo «trivial». Va sin carpeta de feature ni documentos de planificación, pero lleva:
    - prueba primero si cambia el comportamiento;
    - verificaciones y CI en verde;
    - si cambia el comportamiento, un revisor independiente (`liv-revisor`) antes del PR; si no, la lente de legibilidad;
    - «Flujo: directo» en el PR y la revisión H3;
    - su registro en el `CHANGELOG.md` del proyecto y en esta bitácora (la raíz, solo aquí).
  - **Revisión:** dos revisores adversariales ciegos (nivel estándar). Sus hallazgos altos se corrigieron:
    - un cambio directo sin revisión de su corrección;
    - la declaración del flujo sin ninguna comprobación (queda para `sdd-guard`);
    - las ambigüedades con rutas críticas, parches de dependencias y textos de pantallas.
  - **Reevaluación:** si durante un cambio directo aparece un criterio, el agente se detiene y el cambio sigue por el SDD desde `spec.md`.
  - **Dónde:** `AGENTS.md` §2, §4.1, §4.3, §10 y §11; doc. 05 §1, §3.3 y §12; doc. 04 (Q11 y ramas); doc. 00 §6; `spec/README.md`; *skill* `liv-sdd-feature`. Los `AGENTS.md` de cada proyecto, en un PR por proyecto.

### 2026-11-04

- F0‑07, tarea aparte antes de T20 (PR #69 de `backend/` y #70 de `.github/`, por integrar en ese orden; ADR 0027): comparador de cambios incompatibles de los contratos (Q08) y su publicación.
  - **Diseño aprobado por el responsable:** una *release* `contract-<nombre>-vX.Y.Z` por contrato y versión, con el YAML y su SHA-256; `openapi-diff-maven` 2.1.7 como comparador; la etiqueta `contrato-incompatible` más la versión mayor para aprobar un cambio incompatible.
  - **Decisiones posteriores, tras la revisión:**
    - el BFF tendrá su propia copia de los *scripts* (T18);
    - dos PR, uno por proyecto;
    - por ahora no se activan las *releases* inmutables;
    - los huecos de `openapi-diff` se documentan;
    - `main` juzga cada versión contra la última *release* publicada antes de publicarla.
  - **Juez:** en CI juzgan los *scripts* de la base, no los del PR. Las pruebas del PR corren en otro trabajo, sin compartir caché.
  - **Pruebas:** 79 casos en `contracts/scripts/test/run.sh`. Entre ellos, quitar un campo requerido de la respuesta falla con `[INCOMPATIBLE]`; los demás cubren el modo Git y la publicación con un `gh` falso.
  - **Revisión:** tres rondas adversariales con `liv-revisor-critico` (la tercera, autorizada por el responsable), las cuatro lentes y una verificación puntual. Al final no queda ningún hallazgo crítico ni alto.
  - Se creó en el repositorio la etiqueta `contrato-incompatible`.
- F0-07, CI del BFF: nuevo *workflow* `bff-pr` con el trabajo `bff · verify` (Q01–Q03), aprobado por el responsable.
  - **Qué hace:** en los PR que tocan `backend/bff/`, corre `./mvnw verify` del BFF: compilación, formato, arquitectura y pruebas con Testcontainers.
  - **Por qué:** `backend/bff/` es un proyecto Maven aparte y el `verify` de `backend/` no lo compila. Va antes de T17 para que el código del BFF que agregan T17 y T18 ya tenga CI.
  - **Cómo se usa:** el *check* informa pero todavía no bloquea. Si fuera obligatorio, los PR que no tocan el BFF lo esperarían para siempre, porque el filtro de ruta no lo corre. Hasta que los *workflows* corran siempre y omitan los trabajos que no aplican (F0‑07), cada PR de `backend/bff/` se integra solo con `bff · verify` en verde.
  - **Documentación:** doc. 04 §9, `tasks.md` (T02 y T16) y el plan, en «Ajustes de T16».
  - **Revisión:** dos revisores adversariales de nivel alto y las lentes de resiliencia, confiabilidad y legibilidad; sin críticos ni altos.
  - **Sigue pendiente:**
    - la publicación de la imagen del BFF;
    - exigir el *check* en la protección de `main`;
    - que `backend-pr` no corra en los PR que solo tocan el BFF (`!backend/bff/**`);
    - una verificación automática que compare los permisos de `backend/dev/initdb` con los que repiten las pruebas del BFF;
    - fijar con su suma el Maven del *wrapper* y la imagen Ryuk de Testcontainers, en `backend/` y en el BFF.

### 2026-11-03

- Feature 001, T16 (PR #66): *spike* de Spring Cloud Gateway y esqueleto del BFF en `backend/bff/` (`liv-bff`).
  - ***Spike*:** Spring Cloud 2025.1.3 (Gateway Server MVC 5.0.3) es compatible con Spring Boot 4.1.2, así que no hace falta el plan B.
  - **Esqueleto:** proyecto Maven autónomo con Spotless, ArchUnit (sin `org.keycloak`, 001-20), catálogo de paquetes y tamaño de clases. Flyway del esquema `bff` como `liv_bff_owner`; la aplicación usa `liv_bff`. Sin endpoints ni tablas.
  - **Migración:** comprueba el contrato de los roles que entrega la infraestructura y fija los permisos del dueño. 50 pruebas con Testcontainers.
  - **Revisión:** dos rondas de revisión adversarial con revisores de nivel alto y las cuatro lentes. Se corrigieron los hallazgos altos, entre ellos las membresías de los roles, quién migra y pruebas que no detectaban permisos de más. La segunda ronda no dejó críticos ni altos.
  - **Pendiente del responsable:**
    - el trabajo de CI del BFF, porque hoy el CI del backend no lo compila;
    - Spring Boot 4.1.2, con menos de dos semanas de publicado;
    - las dependencias de prueba del BFF;
    - la etiqueta `bff-vX.Y.Z`;
    - la rotación de credenciales en AWS;
    - quitar del *initdb* local los permisos por defecto sobre `bff`.

    Todo está en el plan, en «Ajustes de T16».

- Feature 001, alcance del BFF, por decisión del responsable: primero un BFF mínimo para validar con usuarios, y el endurecimiento antes de producción.
  - **T17:** inicio y cierre de sesión.
  - **T18:** reenvío a la API, CSRF, inactividad, límite absoluto, `keepalive` y `bff.yaml`.
  - **T19, antes de producción:** terminador y barrido de sesiones vencidas, canal trasero, límite de tasa y cabeceras.
  - Se mantiene el BFF porque lo piden 001-11 y el ADR 0010.

- Feature 001, límites del perfil del *realm* (PR #62): cierra el pendiente de los ajustes de T13.
  - **Qué cambia:** nombre de hasta 74 caracteres, apellido de hasta 75 y correo de hasta 200. Nombre y apellido son obligatorios y los espacios cuentan al medir.
  - **Efecto:** Keycloak rechaza al crear o editar un usuario lo que no cabe en el registro de LIV, en lugar de que el primer ingreso falle con 401 `001-14`.
  - **Pruebas:** se comprueba contra Keycloak real.
  - **Revisión:** dos revisores adversariales de nivel alto, que aprobaron en la segunda ronda.

- Feature 001, T15 (PR #60): auditoría en el backend. 001-18 queda marcado.
  - **Eventos de LIV:** inicio, fin, rechazo y primer ingreso llegan por el *outbox* JDBC de Spring Modulith a oyentes asíncronos, cada uno en su administración. Los rechazos sin administración válida quedan como fila de plataforma, sin actor.
  - **Eventos de Keycloak:**
    - un importador programado, con ShedLock y el cliente `liv-audit-importer`, copia intentos fallidos, bloqueos y cambios de administradores;
    - enmascara el usuario intentado (HMAC), la IP y el autor, y solo guarda las claves del plan;
    - lee desde el instante exacto y no salta eventos;
    - se prueba contra Keycloak real.
  - **Decisiones del responsable**, registradas en el plan (ajustes de T15): sin actor, un solo PR, `SessionDenied` sin emisor ni `sub`, purga del *outbox* y lista blanca del plan.
  - **Verificación:** `./mvnw verify` termina con 342 pruebas en verde. Hubo tres rondas de revisión adversarial de nivel alto y las cuatro lentes.
  - **Variables obligatorias nuevas:** `LIV_AUDIT_HMAC_KEY` y `LIV_AUDIT_IMPORTER_SECRET`.

- Feature 001, T08 hecha en dos PR: tema `liv` de Keycloak e imagen propia (`backend/identity/`). Usa `liv-components` 0.2.0 con versión exacta y solo sus *tokens*.
  - **PR #57:** imagen de Keycloak 26.8.1 con el tema, optimizada para PostgreSQL; plantilla común con `Keycloak/BrandPanel`; inicio de sesión en escritorio y móvil, con "Ingresando…" y credenciales incorrectas; página de error. El *realm* activa el tema y `backend/dev/compose.yaml` construye la imagen.
  - **PR #58:** contraseña nueva, configurar el segundo factor (pasos, QR y clave) y pedir su código, con los errores en su campo.
  - **Prueba:** `backend/identity/theme/check.sh` en un entorno desechable, 45 verificaciones.
    - Mensaje único y **misma página** para contraseña incorrecta, usuario inexistente, cuenta bloqueada y usuario desactivado.
    - Campos de Keycloak, entrada con datos correctos (TOTP calculado) y bloqueo tras 5 códigos inválidos.
    - Arranque con `start --optimized`.
    - `./mvnw verify` en verde.
  - **Decisiones del responsable:**
    - prueba visual y axe a T23 (Playwright y axe no están aprobados en `backend/identity/`);
    - fuente del sistema;
    - cerrar las demás sesiones al cambiar la contraseña o activar el segundo factor;
    - subtítulo neutro en "Actualizar contraseña" (también en Figma);
    - sin aviso de bloqueo al configurar el segundo factor;
    - la latencia del bloqueo de Keycloak, como riesgo aceptado en el plan.
  - **Revisión:** adversarial y las cuatro lentes, dos rondas en cada PR. Altos corregidos:
    - la cuenta desactivada se distinguía por el marcado;
    - la prueba no verificaba los nombres de campo ni los caminos de éxito;
    - no se cerraban las demás sesiones.
  - **Spec:** 001-03 a 001-07 quedan marcados con `check.sh`, que se ejecuta a mano hasta que exista su trabajo de CI (pendiente, con aprobación del responsable). 001-19 sigue pendiente de T22 y T23.
- Feature 001, T14 (PR #55): autorización de los casos de uso y menú de capacidades en el backend.
  - **Autorización:** se niega por defecto.
    - Cada método público de un servicio de `application` lleva `@RequiresPermission` o `@OpenUseCase`; sin marca se niega a todos.
    - Sin el permiso, 403 `001-16` y el caso de uso no corre. Si no se pueden leer los permisos, 503.
    - ArchUnit cierra las vías alrededor del *proxy*.
  - **Menú:** `GET /api/v1/me/capabilities` con el catálogo `platform/menu-catalog.yaml` (Doc. 01 §3 hasta las hojas de 1.5 y 1.6, todo en `COMING_SOON`), comparado con la matriz aprobada rol por rol y permiso por permiso.
  - **Decisiones del responsable**, registradas en el plan (ajustes de T14): profundidad del catálogo, estados, reparto de 1.5, `@OpenUseCase` por método y negar por defecto.
  - `./mvnw verify` termina con 294 pruebas en verde. Dos rondas de revisión adversarial de nivel alto (en la segunda, un revisor aprobó y el hallazgo medio del otro quedó corregido y verificado) y las cuatro lentes.
  - 001-15 y 001-16 quedan probados en el backend; faltan el frontend y el e2e.
- `liv-components` 0.2.0 publicada en npm por el responsable. Destraba T08 y la adopción en el frontend (T20).

### 2026-11-02

- Feature 001, T13 terminada con la parte 2 (PR #53): `GET /api/v1/me`.
  - Usuario y administración del registro de LIV bajo RLS; roles del token que están en el catálogo de LIV y la unión de sus permisos (`PermissionCatalog`); sin roles conocidos, listas vacías.
  - Pruebas contra la matriz aprobada en H2, escrita aparte. 001-13 queda marcado en la spec.
  - `./mvnw verify` termina con 225 pruebas en verde. Dos rondas de revisión adversarial de nivel estándar, sin altos.

- Feature 001, T13 parte 1 (PR #51): inicio y fin de sesión de LIV en `core`.
  - **Qué hace:**
    - `StartSession` registra al usuario en su primer ingreso, con su identificador de LIV (001-21), y crea la sesión;
    - rechaza con 401 `001-14`, 403 `001-05` o 403 `001-17`, y publica `SessionDenied` en todos los casos;
    - `EndSession` cierra una sola vez;
    - un inicio rechazado no deja cambios;
    - eventos `SessionStarted`, `UserProvisioned` y `SessionEnded`.
  - **Pruebas:** 220 en verde, con concurrencia determinista y Keycloak real.
  - **Revisión, dos rondas:** dos adversariales de nivel alto y las cuatro lentes. En la segunda ronda, 0 críticos y 0 altos.
  - **Decisiones del responsable**, registradas en `plan.md`:
    - rechazar y auditar los datos de identidad que no caben;
    - una sesión cerrada no se reabre;
    - auditar los 401;
    - el interruptor `liv.sessions.auto-provision`.

- Feature 001, T12 terminada con la parte 3 (PR #49): la API contra Keycloak real.
  - Keycloak 26.8.1 con el *realm* como código, aplicado por keycloak-config-cli como en `dev/compose.yaml`, sin dependencias nuevas.
  - Verifica la forma real de los tokens (`typ: JWT`, `liv-api`/`liv-internal`, `azp`, roles planos) y que cada token sirva solo en su lugar, con todas las cuentas registradas para que el rechazo solo venga del token.
  - También verifica 001-17 con un usuario real de otra administración, y que el *realm* exige PKCE.
  - `./mvnw verify` termina con 199 pruebas en verde. Dos rondas de revisión adversarial de nivel estándar; la segunda, sin altos.

- Feature 001, T12 parte 2 (PR #47): contexto RLS por transacción y rol `liv_app` en el backend.
  - **Qué hace:**
    - un `JpaTransactionManager` extendido fija siempre, con alcance local, `app.administration_id` (o vacío) y vacía `app.platform_job` al empezar cada transacción;
    - abrir otra administración dentro de una transacción abierta falla;
    - cada conexión nueva exige `liv_app` sin superusuario, `BYPASSRLS`, membresías, tablas propias ni contexto fijado, y la *readiness* incluye la base;
    - el token de usuario exige `azp = liv-bff`, y el emisor y el JWKS van por `https` salvo en `dev` y pruebas.
  - **Pruebas:** con un *pool* de una conexión (A y luego B, misma conexión física), con escritura, con `REQUIRES_NEW` y con un oyente asíncrono, y con cada forma de saltarse la RLS. `./mvnw verify` termina con 191 pruebas en verde.
  - **Revisión, dos rondas:** dos adversariales de nivel alto y las cuatro lentes. En la segunda ronda, 0 críticos y 0 altos.
  - **Decisiones del responsable**, registradas en `plan.md`:
    - fijar siempre el contexto;
    - comprobar el rol por conexión, más *readiness*, en lugar de al arrancar;
    - la prueba contra Keycloak real, en un PR aparte (T12 parte 3).

- Feature 001, T12 parte 1 (PR #45): seguridad de `platform` en el backend.
  - **Qué hace:**
    - servidor de recursos con solo OIDC estándar (001-20) y tres cadenas: `/api` (token de usuario y `CurrentUserFilter`, con 401 `001-14`, `001-05` o `001-17`), `/internal` (token de servicio de `liv-bff-service` y `X-User-Token`) y el resto (solo salud);
    - `AdministrationContext` con la administración registrada, y `LeakedContextFilter`, que rechaza y limpia un contexto que alguien dejó abierto en el hilo;
    - todo error como Problem Details con `code` (`SYS-<estado>` para los técnicos y 503 solo para caídas), también desde los filtros;
    - correlación solo como UUID;
    - credenciales enmascaradas en mensajes y trazas.
  - **Pruebas:** con la configuración de producción contra PostgreSQL real y `mock-oauth2-server`. `./mvnw verify` termina con 169 pruebas en verde.
  - **Revisión, dos rondas:** dos adversariales de nivel alto y las cuatro lentes. En la segunda ronda, 0 críticos y 0 altos.
  - **Pendientes:**
    - el alto de la lente de riesgo (comprobar al arrancar el rol `liv_app`) queda para la parte 2, con el gestor de transacciones;
    - **decisiones del responsable** sobre lo que salió de la revisión, registradas en `plan.md`:
      - van a la parte 2: exigir `azp = liv-bff` en el token de usuario, `https://` para el emisor fuera de `dev` y `test`, y la prueba contra Keycloak real;
      - se queda como está: solo `typ: JWT` y los códigos `SYS-<estado>`;
      - pasan a F0‑09: el enmascarado de datos personales y el log en JSON.
  - En paralelo, en otra sesión, T05 (PR #43 y #44).

- Decisión del responsable: en un cambio crítico, solo la revisión adversarial y la lente de riesgo usan el nivel alto. Resiliencia y confiabilidad usan el estándar, y legibilidad el económico. `AGENTS.md` §10.1, regla 2, se alinea con su tabla y con `liv-revision-4r`, que ya lo decían. La contradicción la encontró la revisión del registro de T11.

- Feature 001, T04a en revisión (PR #38): contraste de *tokens* de `liv-components`, primero en Figma (LIV‑Diseño) y después en `theme.css`. Sin cambio de versión: la 0.2.0 y su `CHANGELOG.md` son T05, que debe registrar este cambio.
  - **Valores aprobados por el responsable:**
    - `border/strong`: `#cbd5e1` → `#64748b` (1,48 → 4,76:1 sobre `bg/surface`);
    - `focus/ring`: de `#2563eb` al 40 % a un anillo opaco con 2 px de separación en `bg/surface` (1,81 → 5,17:1);
    - placeholder de `CodeInput`: `text/disabled` → `text/muted` (2,56 → 4,76:1), y el de `TextField` deshabilitado en `text/disabled`, como en Figma;
    - icono de ayuda a 16 px en Figma; se quitó la nota de «decisión pendiente».
  - **Revisión:** adversarial con dos revisores ciegos y las cuatro lentes, todos de nivel alto.
    - Primera ronda: 0 críticos, 0 altos, 14 medios y 39 bajos. El anillo opaco se fundía con el relleno de `Button` Primary (1,30:1) y con el borde de Error. El responsable eligió el anillo con separación (**segunda decisión**), que se aplicó primero en Figma. Faltaban además pruebas del foco por componente.
    - Segunda ronda, solo sobre lo corregido: 0 críticos, 0 altos y 2 medios coincidentes (geometría del anillo y guardas de foco que se podían engañar). Se corrigió endureciendo las pruebas, comprobadas con mutaciones, sin tercera ronda.
  - 225 pruebas en verde (27 nuevas, con contraste WCAG calculado sobre `theme.css`). Además, `lint`, `format:check`, `build-storybook` y `pack`.
  - **Pendientes para T05:** registrar el cambio de *tokens* en `CHANGELOG.md` y medir el anillo sobre los fondos oscuros de `SideNav` y `AppHeader` (≈2,8:1 sobre `bg/inverse-subtle`).

- Feature 001, T04 en revisión (PR #36): `Button`, `IconButton`, `TextField`, `CodeInput` y `Alert` en `liv-components`, con 95 pruebas nuevas (198 en total, con axe) y una historia de Storybook por variante enlazada a su nodo de Figma. Sin cambio de versión: la 0.2.0 y su publicación son T05.
  - **Revisión:** adversarial con dos revisores ciegos y las cuatro lentes, todos de nivel alto.
    - Primera ronda: 2 altos únicos, corregidos. Pegar un código con espacios perdía dígitos por `maxlength`; el commit verde había quitado las pruebas del borde.
    - Segunda ronda, solo sobre lo corregido: 1 alto nuevo. Al mostrar la contraseña volvía el corrector ortográfico. Se corrigió sin tercera ronda y se pide verificarlo en H3.
    - Medios y bajos corregidos: foco visible en alto contraste, pegado sobre un campo lleno, composición de IME, `change` del autocompletado y bloqueo del clic en fase de captura.
  - **Decisiones del responsable (2026-11-02)** sobre lo que dejó abierto la revisión:
    - **Contraste**, «Corregir antes de T05». En Figma y luego en `theme.css`:
      - `border/strong` y `focus/ring` se oscurecen hasta al menos 3:1; hoy dan ≈1,5:1 y ≈1,8:1;
      - el texto de ejemplo deja `text/disabled` (≈2,6:1) por un *token* de texto con 4,5:1.

      Es un cambio de *tokens*, por tanto crítico. Queda como tarea **T04a**, y T05 depende de ella.
    - **Formularios de Angular**, «Decidir con la primera pantalla». Se mantiene `[(value)]`; el ADR para `@angular/forms` se escribe cuando la primera pantalla de Angular con formulario lo necesite.
    - **Icono de ayuda**, «Ajustar Figma a 16 px». Figma pasa a 16 px en `TextField` y `CodeInput` (en T04a); `Icon` mantiene 16, 20 y 24.
    - **Tooltip**, «Provisional y al backlog». `IconButton` sigue con `title` nativo, y un componente `Tooltip` queda en el backlog (primero en Figma).
    - **Sin decisión todavía:** `Disabled` en `CodeInput` y `fullWidth` en `Button`, que no existen en Figma.
  - **Desviaciones declaradas en `tasks.md`:** el ayudante `src/testing/css.ts`, un PR de unas 2.140 líneas y el anuncio de Loading con `loadingLabel`.

- Decisiones del responsable sobre los pendientes de T03:
  - **`Skeleton`** mantiene `width` y `height` como estilo del anfitrión, solo medidas. Queda como única excepción explícita a «sin atributo `style`» en `ui/AGENTS.md` (PR #34).
  - **CI de `ui/`:** `ui-pr` ejecuta ahora `npm test` (103 pruebas con axe) y `npm run build-storybook`. Es un cambio de CI aprobado por el responsable (`AGENTS.md` §4.5).

- Feature 001, T03 integrada (PR #30): *tokens* nuevos de Figma y los componentes `Icon` (38 iconos de Lucide), `Logo`, `Spinner`, `Skeleton`, `Badge` y `Avatar` en `liv-components`, con 103 pruebas (incluida accesibilidad con axe) y su catálogo de Storybook. La versión 0.2.0 no se publica hasta T05.
  - Revisión adversarial con dos revisores de nivel alto: 3 altos, corregidos.
  - **ADR 0026 aceptado** por el responsable el 2026-11-02, tras revisar el catálogo (propuesto en el PR #31 y aceptado en el PR de registro de T03): dependencias de desarrollo de `ui/` (Tailwind, axe-core, complementos de Storybook) y excepción para las 3 vulnerabilidades altas y 39 moderadas que trae Storybook en desarrollo. El paquete publicado tiene 0. La excepción vence el **2027-01-31**.
  - Al probar el catálogo apareció que `npm run storybook` fallaba (Storybook 10 exige `browserTarget`) y que `format:check` marcaba 33 archivos en Windows por el fin de línea. Corregido en el PR #32.
  - **Pendientes:** decidir si `Skeleton` puede recibir ancho y alto como estilo del anfitrión, lo que roza la regla "sin atributo `style`"; y agregar `npm test` y `build-storybook` al CI de `ui/`, que es un cambio de CI y requiere aprobación.
  - **Desviaciones declaradas en `tasks.md`:** archivos de configuración fuera de la lista y un PR de unas 1.650 líneas.

- Feature 001, T10 integrada (PR #25 y #28): migraciones Flyway del backend con roles, funciones y RLS.
  - **Qué hay:** esquemas `platform`, `core` y `audit`; el *outbox* de Spring Modulith; `core.territorial_entity`, `tax_administration`, `admin_user` y `user_session`; `platform.app_role`, `app_permission` y `role_permission` con la matriz de H2; `audit.audit_event` de solo inserción, `import_cursor` y ShedLock; las funciones `core.find_user_by_identity` y `audit.record_platform_session_denied`. La aplicación se conecta siempre como `liv_app`; Flyway (`liv_owner`) corre solo en los perfiles `dev` y `test`.
  - **Pruebas:** 87 con PostgreSQL 18.6 en Testcontainers y los roles reales de `dev/initdb`: aislamiento (001-17), la función de identidad (incluido un operador falso en el `search_path`), permisos exactos de `liv_app`, inmutabilidad de la auditoría, los dos caminos de filas de plataforma, el contrato de la primera migración y los perfiles de Flyway sobre bases vacías.
  - **Revisión:** adversarial con dos `liv-revisor-critico` y las cuatro lentes en cada PR; 0 críticos y 0 altos tras corregir. Lo principal que salió: el *outbox* con `DELETE` y sin RLS, una sesión que se podía reabrir, la política del importador sin limitar el origen, la función de rechazos sin lista blanca ni fecha, y un contrato de roles que no se comprobaba. Hubo segunda ronda en #25; #28 no la tuvo.
  - **Tamaño:** no cupo en ~400 líneas; se dividió en dos PR (1500 y 980, con unas 1200 y 700 de pruebas).
  - **Desviaciones declaradas en `tasks.md`:** archivos fuera de la lista (`application.yml`, `config/application-dev.yml`, `dev/initdb`, `dev/README.md`, `dev/seed`, `README.md`, `CHANGELOG.md`) y los puntos que pasan a T12, T13 y T15.
  - **Decisiones humanas pendientes** (detalle en `plan.md` › Decisiones, ajustes de T10):
    - registrar en doc. 02 §5.2 y en el ADR 0025 la membresía de `liv_owner` en los dueños de las funciones, que la infraestructura de AWS debe repetir; los volúmenes locales anteriores deben recrearse;
    - confirmar y llevar al ERD los valores de `entity_type` y de `admin_user.status`;
    - aceptar la excepción de RLS del *outbox* en doc. 02 §5.1 y definir quién lo purga;
    - decidir si el riesgo residual de `app.platform_job` se acepta o se pasa a un rol propio del importador;
    - llevar la matriz de permisos a Doc. 01 §4 (doc. 02 §4.4);
    - retención y particionado de la bitácora (requiere un ADR).
- Feature 001, T07 integrada (PR #26): *realm* `liv` de Keycloak como código en `backend/identity/config/base/liv-realm.yaml`, aplicado con keycloak-config-cli.
  - Roles con MFA por rol compuesto, flujo con TOTP condicional, bloqueo de 15 min tras 5 intentos, política de contraseñas, tiempos de 001-10, eventos, `administration_id` solo para administradores y clientes `liv-bff`, `liv-bff-service` y `liv-audit-importer`.
  - `RealmConfigTest` con 17 pruebas; verificado contra Keycloak 26.8.1 desde cero y al reaplicar.
  - La revisión adversarial y las cuatro lentes encontraron 7 altos y 0 críticos, todos corregidos; en la segunda ronda, 0 altos. Los principales: `admin-cli` daba *token* solo con contraseña, la prueba del flujo MFA pasaba con el flujo roto, la capa dev podía publicarse y `jboss-logging` escribía datos personales.
  - **Dos decisiones del responsable:** sin rotación del *refresh token* y HTTPS siempre (`sslRequired: all`). Están en `plan.md` › Decisiones, junto con el resto de los ajustes de T07.
  - **Desviaciones declaradas en `tasks.md`:**
    - la capa de desarrollo vive en `backend/dev/keycloak/` y no trae TOTP; los usuarios con TOTP conocido pasan a T23;
    - la prueba está en `src/test/java`;
    - se tocaron archivos de `backend/dev/` (T09).
  - **Hallazgo:** keycloak-config-cli no puede reaplicar credenciales TOTP sin duplicarlas.

### 2026-11-01

- Feature 001, T06 hecha (PR #23): *spike* de Keycloak 26.8.1 en el entorno local.
  - Se confirman la revocación del *refresh token* (cierra la sesión del usuario) y los eventos.
  - El tema no distingue la cuenta bloqueada ni recibe parámetros propios.
  - El responsable decidió: **mensaje único** para todo fallo, con aviso del bloqueo (enmienda 2 de la spec: 001-04 y 001-19; 001-03 sin excepción), y **sin mensaje de motivo** al salir o expirar.
  - En Figma, "Credenciales incorrectas" lleva el nuevo texto y "Cuenta bloqueada" y "Sesión cerrada o expirada" pasan a `99 Archivo` (quedan 8 pantallas de acceso).
  - Plan y tareas ajustados; no hace falta ninguna extensión de Keycloak.
- Feature 001, T09 integrada (PR #20): entorno local del backend en `backend/dev/`.
  - PostgreSQL 18.6 y Keycloak 26.8.1 fijados por *digest*, puerto 5433 para no chocar con un PostgreSQL local.
  - Roles sin privilegios de administración, nada abierto a `PUBLIC` y funciones nuevas sin `EXECUTE` para `PUBLIC`.
  - Semilla ficticia para T10 y `check.sh` con 28 verificaciones.
  - **Desviación declarada:** la verificación del *realm* importado queda pendiente hasta T07.
  - **Hallazgo:** la imagen de PostgreSQL confía (`trust`) en `127.0.0.1`, así que las pruebas de contraseña deben conectar por el nombre del servicio.
  - Casillas de T01, T02 y T09 marcadas en `tasks.md`.
- Decisión del responsable: no se usa un servicio automático de actualización de dependencias. Se retiró Dependabot (`.github/dependabot.yml`) y se cerraron sus 11 PR. Las actualizaciones son manuales, con los comandos de cada proyecto, al iniciar cada fase y ante una vulnerabilidad; una versión mayor sigue exigiendo ADR. Actualizado doc. 02 §11 (antes preveía Renovate). La mención a Dependabot en las consecuencias del ADR 0023 queda reemplazada por esta decisión.
- Creada la regla de protección de `main` (*ruleset* "main"), sin excepciones para nadie: bloquea borrado y *force push*; exige PR, historial lineal, conversaciones resueltas y los *checks* `sistema · título Conventional Commits` y `sistema · secretos`; 0 aprobaciones (equipo de una persona). El repositorio integra solo con *squash* (título del PR como *commit*) y borra la rama al integrar.
- Decisión del responsable: mientras el equipo sea de una sola persona, la rama `main` no exige aprobaciones y quien abre el PR lo revisa (H3) e integra. Las dos aprobaciones de los cambios críticos se suplen con las revisiones automáticas de nivel alto. Registrada como excepción temporal en `AGENTS.md` §4.3, que se elimina al sumar una segunda persona.
- Integrado el PR #7 (documentación de la feature 001, ADR 0023–0025 y política de modelos).
- Preparado T02 (F0‑07, CI de PR mínimo), en la rama `chore/f0-07-ci-pr`:
  - cuatro *workflows* con acciones fijadas por SHA y CODEOWNERS (Dependabot se retiró después, ver la entrada más reciente);
  - los comandos de cada proyecto pasan en local;
  - en Windows, `format:check` falla en local por los finales de línea CRLF de la copia de trabajo (en Git están en LF y pasan).
- Abierto el PR #7 (raíz, tarea T01 de la feature 001): spec, diseño, plan (H2) y tareas del inicio de sesión, ADR 0023–0025 con sus cambios en la arquitectura, y política de modelos con los subagentes del proyecto. Antes del *commit* se aplicó la lente de legibilidad (`liv-revisor-rapido`): 7 hallazgos corregidos y 3 descartados. Siguiente: T02 (F0‑07, CI), que necesita aprobación humana.
- Feature 001 · Inicio de sesión:
  - **Plan aprobado (H2)** por el arquitecto y el responsable funcional (versión 4). La aprobación incluye la matriz de permisos, los ajustes al modelo, los roles de BD nuevos, la política de contraseñas, la pantalla "Próximamente" y la autorización de migrar antes del *checklist* del ERD.
  - Creados y aceptados los ADR 0023 (dependencias), 0024 (identidad como `backend/identity/` y excepción del tema de Keycloak al ADR 0018) y 0025 (dependencias `audit → core` y `audit → platform`, `/internal/v1`, filas de plataforma).
  - Actualizados doc. 00 §5 y §6, doc. 01 §3.2, §10, §11.1 y §14, doc. 02 §5.1 y §5.2, las rutas críticas y los conteos de estilos en `AGENTS.md` y `tech-stack.md`.
  - Escrito `tasks.md`: 23 tareas, una por PR. Orden: raíz, F0‑07, librería, identidad, entorno local, API, BFF, frontend y e2e. Incluye la trazabilidad de cada criterio a sus tareas.
- Feature 001, plan versión 4:
  - El responsable autorizó una tercera ronda de revisión adversarial, como excepción al máximo de dos. La hicieron dos subagentes `liv-revisor-critico` (Opus).
  - Resultado: 0 críticos; 4 y 2 altos según el revisor.
  - Altos corregidos: cierre único de sesión (`SessionTerminator`) también cuando Spring Session borra al leer, contexto RLS por transacción, auditoría de rechazos sin administración y cliente/audiencia exclusivos para el *token* de servicio. También se corrigieron 14 medios y bajos.
  - Se agregó en Figma la pantalla "Próximamente", pendiente de aprobación en H2.
  - Lo corregido en la versión 4 pasa a H2 sin una cuarta ronda; lo vuelven a cubrir las revisiones de cada PR.
- Definida la política de modelos de IA y consumo de tokens (`AGENTS.md` §10), válida para cualquier herramienta:
  - tres niveles: alto para spec, plan, ADR y revisión de cambios críticos; estándar para construir y revisar cambios normales; económico para búsquedas, legibilidad y cambios triviales;
  - prácticas para no gastar de más.
  - En Claude Code (`CLAUDE.md`): alto = Opus, estándar = Sonnet, económico = Haiku, y 4 subagentes del proyecto en `.claude/agents/` que fijan su modelo: `liv-explorador` (Haiku), `liv-revisor-rapido` (Haiku), `liv-revisor` (Sonnet) y `liv-revisor-critico` (Opus).
  - Las *skills* `liv-revision-adversarial`, `liv-revision-4r` y `liv-sdd-feature` indican el nivel de cada paso.
- Feature 001 · Inicio de sesión:
  - **Diseño aprobado** por el responsable funcional (versión 2, con sus ajustes en Figma); secciones de `03 Pantallas` marcadas "✅ Aprobado".
  - Se agregó a la spec el criterio 001-22 (aviso de sesión por expirar, WCAG 2.2.1).
  - Escrito `plan.md`. La revisión adversarial (dos revisores ciegos) encontró 1 hallazgo crítico y 17 altos entre los dos, entre ellos un ciclo de dependencias `platform`–`core`, alta de usuarios incompatible con RLS, un endpoint de auditoría falsificable y criterios de H1 cambiados sin enmienda.
  - El responsable funcional decidió la **enmienda 1** de la spec: 001-04 mantiene el aviso de bloqueo aunque revele que el usuario existe; el segundo factor voluntario pasa a una feature "Mi cuenta"; los eventos de Keycloak se copian a la auditoría de LIV; se aprueba la excepción del tema de Keycloak a la regla de componentes.
  - Plan corregido a la versión 2 (ADR 0023 a 0025 propuestos). La segunda ronda de revisión encontró 7 hallazgos altos por revisor (6 comunes): el endpoint interno sin la identidad del usuario, el dueño de los eventos de sesión, los tiempos BFF/Keycloak, el ID *token* en la URL de cierre, las expiraciones sin registrar y el e2e sin semilla. **Revisión escalada al responsable** (máximo dos rondas).
- Rediseñada en Figma la feature 001 · Inicio de sesión (versión 2, a pedido del responsable funcional: más profesional y moderna, con iconos y logotipo). Se reemplazó la versión 1 (no aprobada). Nuevo: 38 iconos de Lucide (licencia ISC) como componentes, logotipo de LIV (monograma y nombre), 4 estilos (`text/inverse-secondary`, `bg/inverse-subtle`, `heading/display`, `code/lg`) y 20 componentes (Button con iconos, tamaños y estado de carga, IconButton, Badge, Avatar, Spinner, Skeleton, TextField con icono y acción, CodeInput, Alert con icono, NavItem, SideNav, AppHeader, PageHeader, ModuleCard, ResultState, Dialog y, solo para Keycloak, BrandPanel y Step). 15 pantallas: 10 de acceso en pantalla dividida con panel de marca (incluye "Ingresando…" y versión móvil) y 5 de la aplicación (inicio con tarjetas de módulos, aviso de sesión por expirar, sin permiso, carga con skeleton y error). Esperan la aprobación del responsable funcional.
- Iniciada la feature **001 · Inicio de sesión** (`spec/features/001-inicio-de-sesion/`), primera feature y guía de referencia del flujo SDD para el equipo. Alcance acordado: página de inicio de sesión de Keycloak con el tema de LIV, BFF, `/api/v1/me`, guarda de rutas, cierre de sesión y expiración, segundo factor obligatorio para administradores y aprobadores, y recurso de capacidades para el menú. Escrita la `spec.md` con 21 criterios (`001-01` a `001-21`) y 6 decisiones propuestas (D-001-1 a D-001-6), entre ellas la independencia del proveedor de identidad para poder reemplazar Keycloak sin cambiar el dominio ni el frontend. **Spec aprobada (H1)** por el responsable funcional; sigue el diseño en Figma.
- Integrados en `main` los PR #2 (raíz: aprobación de los ADR 0001–0022, *skills*, estructura de proyectos), #3 (`backend/`), #4 (`ui/`) y #5 (`frontend/`), uno por proyecto según la regla IN‑07. Creada la etiqueta `ui-v0.1.0` sobre el *merge* del PR #4, que corresponde a `liv-components@0.1.0` publicada en npm.

- Publicada `liv-components@0.1.0` en npm (cuenta del responsable del proyecto); el frontend ya la instala desde npm y su `package-lock.json` la registra. Documentado el proceso de publicación para cualquier desarrollador en `ui/README.md` (permiso con `npm owner add`, versión nueva en un PR con `npm run version:patch|minor|major` y `CHANGELOG.md`, publicación desde `main` después de integrar, etiqueta `ui-vX.Y.Z`, adopción en el frontend y tabla de errores). Nuevo `npm run release:check` (`ui/scripts/check-release.mjs`), que corre solo antes de `npm run release` y detiene la publicación si la rama no es `main`, hay cambios pendientes, falta la sesión o el permiso, la versión ya existe o no es mayor, o falta su sección en el `CHANGELOG.md`. Actualizados `ui/AGENTS.md`, `ui/CHANGELOG.md`, `frontend/README.md`, `AGENTS.md` §4.6 y doc. 01 §11.1.

- Separada la librería de componentes del frontend (ADR 0022): ahora es el proyecto autónomo `ui/` en la raíz, un workspace de Angular con la librería **`liv-components`** (el *scope* `@liv` es de otra organización en npm), que se publicará en npm como paquete **público**. El frontend la declara con versión exacta (`0.1.0`), importa sus *tokens* desde `liv-components/styles/theme.css` y no lee `../ui`. Verificado con el paquete generado (`npm pack`): el frontend pasa *lint*, pruebas y build, y las nuevas reglas de ESLint bloquean importar archivos internos del paquete o de otros proyectos. Pendiente: la primera publicación en npm, que hace un humano. Actualizados docs. 00, 01, 04 y 05, `AGENTS.md`, `README.md`, *skills* y `tech-stack.md`.

- Rehecho el backend con **Maven** a partir del proyecto que usa el equipo. Se tomó su base (Maven con *wrapper*, un artefacto, módulos como paquetes, capas `api`/`application`/`domain`/`infrastructure`, pruebas guardianas) y se mejoró: proyecto en la raíz de `backend/` sin anidar en `apps/api`, migraciones en la ruta estándar de Flyway y sin credenciales en el `pom.xml`, dominio puro en los módulos con reglas de negocio, catálogo de módulos en inglés y límites de tamaño sin excepciones, fronteras verificadas con Spring Modulith y formato aplicado con Google Java Format. Registrado como ADR 0021; contratos movidos a `backend/contracts/`; actualizados docs. 00, 01, 04 y 05, `AGENTS.md` y `tech-stack.md`. `./mvnw verify` en verde con 12 pruebas.
- Creados los esqueletos de los proyectos (F0‑01, F0‑04, F0‑05 y F0‑05a), con decisiones del equipo: **Angular 21 LTS** (Angular 22 exige Node 22.22.3 y el equipo tiene 22.21.1) y paquete Java **`co.com.sapenlinea.liv`**. `backend/`: build y 7 pruebas en verde. `frontend/` con la librería `@liv/ui`: *lint*, 2 pruebas, build de la aplicación y de la librería en verde; los tokens salen de los estilos de Figma. Cada proyecto tiene su `README.md`, `AGENTS.md`, `CLAUDE.md` y `CHANGELOG.md`, y no referencia nada fuera de su carpeta. Storybook queda para cuando exista el primer componente.
- Revisados con el equipo los ADR 0001–0020: **los 20 aceptados** sin ajustes. Los documentos de arquitectura 00–05 pasan a la versión 1.0, aprobada, y se levanta en `AGENTS.md` la restricción de no crear código. Cambio previo: el backend usará **Java 21 LTS** (ya instalado en los equipos) en lugar de Java 25 (ADR 0001, docs. 00 y 03, `tech-stack.md`).
- Creadas 6 *skills* de proceso dentro del repositorio (`.claude/skills/`), para que cualquier equipo y cualquier agente tenga los mismos procedimientos: `liv-sdd-feature` (reemplaza a los comandos SDD de gentle‑ai), `liv-revision-adversarial` (reemplaza a `judgment-day`), `liv-revision-4r` (reemplaza a las cuatro `review-*`), `liv-figma`, `liv-adr` y `liv-estado`. Engram queda como opcional. Actualizados `CLAUDE.md`, `AGENTS.md` (nueva §9), doc. 05 §9–§11 y `spec/README.md`.
- Integrado a `main` el PR #1 (fundaciones de la Fase 0).
- Reorganizada la documentación: funcionales en `docs/funcional/` (anexos YAML y Excel en `anexos/`) y arquitectura en `docs/arquitectura/`; creado `README.md`. Definido el monorepo separable: `backend/` y `frontend/` serán proyectos autónomos sin archivos ni herramientas compartidas, con el OpenAPI publicado como único contrato, PR, CI y versiones por proyecto (doc. 01 §14.1, reglas IN‑01 a IN‑11; ADR 0013 actualizado). Actualizados `AGENTS.md` (§1.1 y §4.6), docs. 00, 03, 04 y 05 y `spec/`.
- Confirmado el plan de Figma: Professional con Dev Mode. Como no incluye Code Connect, la correspondencia Figma ↔ `@liv/ui` es por nombre idéntico y se documenta en Storybook (docs. 00, 01 y 05).
- Revisadas con el equipo las decisiones P1–P10: AWS, Keycloak propio, Java/Spring confirmado, GitHub con CI portable a Bitbucket, producto para departamentos, firma digital y portal después del piloto, y diseño sin diseñador dedicado aprobado por el responsable funcional. P6 queda a la espera de la entidad y P7 provisional. Nuevo ADR 0020 (AWS). Actualizados los docs. 00 a 05, `AGENTS.md` y `spec/`.
- Alineada la metodología SDD con la plantilla del curso (`Curso Desarrollo con IA/spec`): nueva carpeta `spec/` con `README.md`, constitución (`mission.md`, `tech-stack.md`, `roadmap.md`) y plantilla de feature `features/NNN-nombre-feature/` (`spec.md`, `plan.md`, `tasks.md`). Reemplaza la estructura anterior `specs/changes/<id>/` con `proposal`, `design` y `verify`. Actualizados `AGENTS.md`, `CLAUDE.md` y los docs. 01, 04 y 05.
- Creado `AGENTS.md` como fuente única de reglas y metodología para cualquier agente de IA. `CLAUDE.md` ahora lo importa y solo agrega lo específico de Claude Code (Figma MCP, revisiones de gentle‑ai, Engram, ganchos). Actualizado el doc. 05 §4.
- Creado `ESTADO.md` y establecida la regla de actualizarlo en el mismo cambio que inicia, completa o bloquea una tarea (`CLAUDE.md`, docs. 04 §7 y 05 §4.1, §7.2 y §11). Documentada la hoja de fundamentos de Figma en el doc. 01 §11.2.
- Creada la hoja de muestras en `01 Fundamentos` de Figma, con color, tipografía y efectos enlazados a los estilos.
- Creados en Figma 42 estilos locales: 26 de color, 11 de texto y 5 de efecto, con descripción de uso en español.
- Reducida la estructura de páginas de Figma a cinco: una sola página `03 Pantallas` para todos los diseños y sin página de plantillas.
- Registrado LIV‑Diseño como único archivo de Figma oficial.
- Agregadas a la arquitectura la librería de componentes `@liv/ui` dentro del monorepo y la regla de diseño en Figma antes de cada pantalla, con su excepción para pantallas que copian estructura (ADR 0018 y 0019).
- Ajuste del equipo en el frontend: Tailwind CSS con componentes propios, sin librería de terceros (ADR 0012).
- Escrita la serie de arquitectura 00–05: Spring Boot (frente a NestJS, 187 contra 153 puntos), monolito modular hexagonal, seguridad, escalabilidad, calidad y CI, y gobierno de agentes de IA con SDD y TDD.
- Creado `CLAUDE.md` con la guía para agentes.
