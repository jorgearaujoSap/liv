# Arquitectura 00 — Decisiones técnicas, stack y hoja de ruta

> **Proyecto:** Liquidación del impuesto anual de vehículos automotores
> **Documentos base:** `ERD_impuesto_vehicular_definitivo_v2_CSV_cartera.md` · `01` a `05` · `config_jurisdiccion_*.yaml`
> **Serie de arquitectura:** `00` Decisiones (este) · `01` Arquitectura de software · `02` Seguridad · `03` Escalabilidad y operación · `04` Calidad, testing y CI · `05` Gobierno de agentes de IA y SDD
> **Versión:** 1.5 — 2026-11-30, §6 con los ADR 0038 y 0039 (feature 008: el motor de ingesta en `platform` y el cargador de YAML de producción); §5, la biblioteca de la configuración de jurisdicción. La 1.4 (2026-11-30) trajo §6 con los ADR 0036 y 0037 (feature 008: el original de la configuración en la base de datos y las dependencias entre módulos). La 1.3 (2026-11-20) trajo §6 con el ADR 0043 (reemplaza en parte al ADR 0042: el agente aprueba la publicación con la confirmación de la persona en el chat). La 1.2 (2026-11-19) puso el ADR 0022 reemplazado en parte por el ADR 0042 (feature 002). La 1.1 (2026-11-11) alineó los documentos base y la fase 5 con el Doc. 05 (feature 005). La versión 1.0 se **aprobó** el 2026-11-01 (ADR 0001–0020 aceptados)
> **Alcance:** solo definición. No incluye implementación ni código.

---

## 1. Propósito

Sentar las bases técnicas del sistema antes de escribir la primera línea de código: estilo de arquitectura, stack, seguridad, escalabilidad, mantenibilidad, prácticas de calidad y el modo controlado en que trabajarán los agentes de IA. El objetivo explícito es **evitar el *vibe coding***: código generado sin especificación, sin pruebas y sin límites, que produce deuda técnica.

Cada decisión de este documento se justifica con evidencia de la documentación funcional. Las decisiones quedan como ADR en estado **Propuesto** (§6) hasta que el equipo las apruebe.

---

## 2. Impulsores de arquitectura extraídos de la documentación

| # | Impulsor | Evidencia en la documentación | Consecuencia técnica |
|---|---|---|---|
| D1 | **Exactitud monetaria** | LQ‑C01 (NUMERIC sin pérdida, ≥ 6 decimales, redondeo solo al final); CA‑4.04 (imputación $191.597 / $8.403); descuento efectivo tras redondeo (Doc. 03 §9.3) | Aritmética decimal exacta nativa; tipo de valor `Dinero`; prohibido `float`/`double` en dominio |
| D2 | **Ninguna regla tributaria en el código** | Doc. 03 §5.1: "El motor de liquidación no tiene ninguna regla escrita en el código"; Doc. 02 encabezado | Motor de reglas dirigido por una configuración versionada, validada con esquema (JSON Schema) y reglas CJ |
| D3 | **Procesos masivos reiniciables** | 389.530 avalúos (Doc. 03 §2); emisión masiva en bloques de 1.000 idempotentes con reinicio seguro (LM‑05); exportación asíncrona > 50.000 filas; imputación diaria sin duplicados (IM‑06) | Framework de lotes con *checkpoint*, reinicio e idempotencia; separación de procesos API / *worker* |
| D4 | **Patrón de ingesta repetido** | Staging → validación → aprobación → publicación en avalúos (1.5.3), configuración YAML (1.5.9), archivo del banco (4.2.2), reporte del departamento (4.6.1) y cartera histórica (ERD) | Un componente común de ingesta (Template Method) con piezas específicas por tipo de archivo |
| D5 | **Consistencia transaccional fuerte** | Publicación atómica de catálogos; liquidación → obligación → movimientos; imputación que no exceda el pago (ERD hallazgo 4) | Una sola base de datos transaccional; sin transacciones distribuidas |
| D6 | **Inmutabilidad y libro mayor** | "Lo publicado nunca se modifica" (Doc. 01 §2); saldo = Σ movimientos, sin borrados, con reversos (Doc. 04 §2) | Tablas *append‑only* con permisos de BD que impiden UPDATE/DELETE; versionamiento explícito |
| D7 | **Segregación de funciones** | Cargador ≠ aprobador; doble firma para habilitar vigencia (Doc. 01 §4); aprobador de corrida ≠ creador (LM‑04) | Reglas de segregación como invariantes de dominio, no solo de interfaz |
| D8 | **Aislamiento territorial** | RLS por `administration_id` (Doc. 01 §2.7); FK que no mezclen administraciones (ERD hallazgo 2) | Multi‑inquilino con *Row Level Security* de PostgreSQL |
| D9 | **Reproducibilidad y trazabilidad** | Cada liquidación guarda `jurisdiction_config_id`, `rule_version` y la traza de cálculo (Doc. 03 §5.6, LM‑07) | Motor determinista (función pura); traza JSONB; versión semántica del motor |
| D10 | **Auditoría total** | Toda acción, incluida la exportación, en `audit.audit_event` (Doc. 01 §2.9) | Auditoría transversal automática, correlación de extremo a extremo |
| D11 | **Excel intensivo** | Tablas del Ministerio en XLSX nativo; exportaciones con hoja *Parámetros* + *Datos* (Doc. 01 §7.1) | Lectura y escritura de XLSX en *streaming* |
| D12 | **Integraciones por archivo** | Bancos (formato Asobancaria o propio), extractos, reporte del departamento, SIBGA, RUNT (ERD AUDIT) | Puertos y adaptadores; un adaptador por formato; trazabilidad en `audit.external_integration_event` |
| D13 | **Máquinas de estado explícitas** | Lote, configuración, liquidación, corrida masiva, pago, saldo a favor | Patrón State con transiciones permitidas en el dominio y CHECK en BD |
| D14 | **Datos personales** | Contribuyentes, direcciones, documentos, pagos | Cumplimiento de la Ley 1581/2012 (habeas data); datos sintéticos en desarrollo |
| D15 | **Normativa cambiante y pendientes jurídicos** | Secciones "Pendientes por confirmar" en todos los documentos; estados `VIGENTE` / `POR_CONFIRMAR` / `PENDIENTE` | Especificaciones y decisiones versionadas (SDD + ADR); nada se implementa sobre un pendiente sin decisión |
| D16 | **Escala variable** | Primer caso: un municipio (Ipiales); el ERD pide validar con Bogotá; modalidad `ADMINISTRACION_DIRECTA` para departamentos | Un mismo producto para municipio o departamento: escalado horizontal y multi‑inquilino desde el inicio |

---

## 3. Evaluación del backend: Spring Boot vs. NestJS

Puntuación de 1 a 5 por criterio, ponderada por su peso para **este** proyecto.

| Criterio | Peso | Spring Boot | NestJS | Motivo |
|---|:-:|:-:|:-:|---|
| Aritmética decimal exacta (D1) | 5 | 5 | 3 | `BigDecimal` es nativo en Java. En TypeScript se necesita una librería (decimal.js, big.js) y existe el riesgo permanente de mezclar con `number` |
| Lotes reiniciables (D3) | 5 | 5 | 3 | Spring Batch trae *chunks*, repositorio de ejecuciones, reinicio y particionamiento. En Nest hay que construirlo sobre BullMQ y Redis |
| Transacciones y consistencia (D5, D6) | 4 | 5 | 4 | Ambos las soportan; el modelo transaccional de Spring es más maduro |
| PostgreSQL avanzado: RLS, EXCLUDE, particiones; Flyway (ya citado en el ERD) | 4 | 5 | 4 | Flyway y jOOQ son nativos del ecosistema Java; los ORM de Node tienen soporte limitado de RLS |
| Excel en *streaming* (D11) | 3 | 5 | 4 | Apache POI (SXSSF) y lectores en *streaming* frente a ExcelJS |
| Modularidad verificable (anti *vibe coding*) | 4 | 5 | 4 | Spring Modulith + ArchUnit verifican fronteras en el build; en Nest, dependency‑cruiser |
| Seguridad (D7, D8) | 4 | 5 | 4 | Spring Security con seguridad por método y servidor de recursos OAuth2 |
| Mismo lenguaje que Angular | 3 | 3 | 5 | Ventaja de Nest. Se mitiga generando el cliente Angular desde OpenAPI |
| Mantenibilidad a largo plazo en sector público | 3 | 5 | 4 | Ecosistema estable, LTS largos, amplia oferta de talento en Colombia |
| Curva de entrada del equipo | 2 | 3 | 4 | **A confirmar** con la experiencia real del equipo |
| Calidad del código generado por agentes de IA | 3 | 4 | 4 | Ambos tipados; los tipos explícitos de Java reducen la ambigüedad |
| **Total ponderado (máx. 200)** | **40** | **187** | **153** | |

**Decisión: Spring Boot.** El núcleo del sistema es cálculo monetario exacto, procesos masivos reiniciables y consistencia transaccional; ahí Spring Boot tiene herramientas maduras y NestJS obligaría a construirlas. La única ventaja relevante de NestJS (un solo lenguaje) se compensa con un contrato OpenAPI del que se genera el cliente Angular.

> El equipo confirmó que tiene experiencia en Java y Spring Boot (P3, §7), así que el criterio "curva de entrada del equipo" ya no es una incertidumbre.

---

## 4. Evaluación del estilo de arquitectura

| Opción | Ventajas | Desventajas para este proyecto | Veredicto |
|---|---|---|---|
| Monolito en capas tradicional | Simple, rápido de iniciar | Sin fronteras entre dominios; con agentes de IA degenera rápido en "bola de lodo" | ❌ |
| Microservicios | Despliegue y escalado independientes | La liquidación, la obligación y los movimientos necesitan una transacción atómica (D5): obligaría a sagas y consistencia eventual en el núcleo contable. Sobrecarga operativa desproporcionada para el equipo y para un municipio | ❌ |
| **Monolito modular con arquitectura hexagonal por módulo** | Fronteras explícitas y verificadas en el build; una BD transaccional; un solo despliegue; los módulos se pueden extraer después si se justifica | Requiere disciplina en las fronteras, que se automatiza con Spring Modulith y ArchUnit | ✅ |

**Decisión:** monolito modular (Spring Modulith) con un módulo por contexto de negocio, alineado con los esquemas del ERD, y arquitectura hexagonal (puertos y adaptadores) dentro de cada módulo con reglas de negocio. El mismo artefacto se despliega con dos roles, **API** y **worker**, para escalar por separado la atención de usuarios y los procesos masivos. El detalle está en `01_Arquitectura_de_Software.md`.

---

## 5. Stack definido

Las versiones exactas se fijan en la Fase 0 con la última versión estable de cada línea y quedan centralizadas (propiedades del `pom.xml`, `package.json`, imágenes por *digest*). Las versiones indicadas son la **línea base mínima**.

| Capa | Tecnología | Línea base | Justificación |
|---|---|---|---|
| Lenguaje backend | Java | 21 LTS | LTS ya instalado en los equipos del proyecto; *records*, *pattern matching*, hilos virtuales. Spring Boot 4 lo soporta. El paso a Java 25 se decide con un ADR |
| Framework backend | Spring Boot | 4.x | Ecosistema de §3 |
| Modularidad | Spring Modulith | Alineado con Spring Boot | Verificación de fronteras, eventos entre módulos con registro persistente (*outbox*) |
| Build | Maven con *wrapper* (`mvnw`), `spring-boot-starter-parent` y un solo artefacto | 3.10 | Base que el equipo ya usa (ADR 0021) |
| Persistencia de escritura | Spring Data JPA (Hibernate) | — | Agregados y concurrencia optimista |
| Consultas, reportes y masivos | jOOQ | — | SQL tipado generado desde el esquema real; consultas con filtros y exportaciones |
| Migraciones | Flyway | — | Ya previsto en el ERD ("Checklist previo a Flyway") |
| Base de datos | PostgreSQL | 18 | RLS, `EXCLUDE USING gist`, particionamiento, JSONB |
| Procesos masivos | Spring Batch + ShedLock | — | D3; bloqueo distribuido de tareas programadas en BD |
| Excel | Apache POI (SXSSF) + lector XLSX en *streaming* | — | D11 |
| Configuración de jurisdicción | SnakeYAML con un cargador seguro propio (sin Jackson YAML) + validador JSON Schema (ADR 0032 y 0039; este, propuesto) | — | D2; esquema versionado (`esquema_version`) |
| Mapeo | MapStruct | — | Mapeos explícitos y verificados en compilación |
| Contrato de API | OpenAPI 3.1 *contract‑first* + openapi‑generator (backend) y ng‑openapi‑gen (frontend, ADR 0023) | — | Interfaces Spring y cliente Angular generados del mismo contrato |
| Errores de API | Problem Details (RFC 9457) | — | Código de error = código de regla (p. ej. `LQ-P04`) |
| Frontend | Angular (*standalone*, *signals*, TypeScript estricto) | ≥ 21 | Requisito del proyecto |
| Estilos de interfaz | Tailwind CSS, un archivo por componente | — | Cada componente declara sus clases en su `.component.css`. `frontend/src/styles.css` solo guarda lo reutilizado en toda la interfaz. Prohibido el atributo `style` y las utilidades de Tailwind escritas en la plantilla |
| Librería de componentes | Librería Angular propia `liv-components`: proyecto autónomo `ui/`, publicada en npm como paquete público e instalada en el frontend con versión exacta (ADR 0022) | — | Una sola línea de componentes para todas las pantallas; un cambio se refleja en todas (01 §11.1) |
| Catálogo de componentes | Storybook + regresión visual con Playwright sobre las historias | — | Referencia viva de la librería y detección de cambios visuales no deseados |
| Diseño | Figma: sistema de diseño (estilos locales de color, texto y efecto, y componentes) + pantallas por módulo; plan Professional con Dev Mode; servidor MCP de Figma para los agentes | — | Toda pantalla nueva se diseña y aprueba antes de implementarse (01 §11.2) |
| Identidad | Keycloak propio (OIDC), desplegado en AWS | — | MFA, roles; federable con un directorio de la entidad (P2) |
| Puerta de entrada | BFF con Spring Cloud Gateway | — | *Tokens* fuera del navegador (cookie HttpOnly) |
| Archivos | Amazon S3 con versionado y bloqueo de objetos (Object Lock); MinIO solo en desarrollo local y pruebas | — | Archivos originales inmutables con SHA‑256 |
| Nube | AWS: ECS sobre Fargate, RDS for PostgreSQL, S3, ECR, Secrets Manager, KMS | — | P1 y ADR 0020 (03 §5) |
| Antivirus de cargas | ClamAV | — | Archivos externos (bancos, ministerio, departamento) |
| Observabilidad | OpenTelemetry, Micrometer, Prometheus, Grafana, Loki, Tempo | — | Trazas, métricas técnicas y de negocio, logs correlacionados |
| Contenedores | Docker, Docker Compose (local), imágenes OCI firmadas (cosign) | — | Paridad de entornos |
| CI/CD | GitHub Actions, con la lógica en comandos de Maven, npm y `tools/` para poder migrar a Bitbucket Pipelines | — | Requisito del proyecto (P4) |
| Calidad estática | Spotless, Error Prone + NullAway, ArchUnit, SonarQube, ESLint, Prettier, sqlfluff, yamllint, markdownlint | — | Ver doc. 04 |
| Pruebas | JUnit 5, AssertJ, jqwik, Testcontainers, PIT (mutación), Vitest + Angular Testing Library, Playwright + axe‑core, k6 | — | Ver doc. 04 |
| Seguridad en CI | CodeQL, Semgrep, gitleaks, Trivy, *dependency review*, OWASP ZAP, Renovate, SBOM CycloneDX | — | Ver doc. 02 |
| Documentación | Markdown + Mermaid, ADR formato MADR, modelo C4 en Mermaid | — | Documentación como código, legible por humanos y agentes |
| Proceso | SDD con la plantilla `spec/` (spec → plan → tareas → código) + TDD | — | Ver doc. 05 y `spec/README.md` |

---

## 6. Registro de decisiones de arquitectura (ADR)

En la Fase 0 cada fila se convierte en un archivo `docs/adr/ADR-NNNN-titulo.md` (formato MADR: contexto, opciones, decisión, consecuencias). Un ADR aceptado solo se cambia con otro ADR que lo reemplace.

| ADR | Decisión | Estado | Documento |
|---|---|---|---|
| 0001 | Backend en Java 21 LTS + Spring Boot | Aceptado (2026-11-01) | 00 §3 |
| 0002 | Monolito modular (Spring Modulith) con hexagonal por módulo; roles API y worker | Aceptado (2026-11-01) | 00 §4, 01 §3 |
| 0003 | Una base PostgreSQL; un esquema por módulo; lectura cruzada solo por vistas publicadas | Aceptado (2026-11-01) | 01 §9 |
| 0004 | Multi‑inquilino por `administration_id` con RLS | Aceptado (2026-11-01) | 02 §5 |
| 0005 | API REST *contract‑first* con OpenAPI; cliente Angular generado | Aceptado (2026-11-01) | 01 §10 |
| 0006 | JPA para escritura de agregados; jOOQ para consultas, reportes y masivos | Aceptado (2026-11-01) | 01 §9 |
| 0007 | Spring Batch para procesos masivos; worker separado | Aceptado (2026-11-01) | 01 §12, 03 §2 |
| 0008 | Eventos entre módulos con *outbox* en PostgreSQL; sin *broker* de mensajes hasta que se justifique | Aceptado (2026-11-01) | 01 §3, 03 §2 |
| 0009 | Motor de reglas propio, determinista y dirigido por configuración (sin Drools ni BPM) | Aceptado (2026-11-01) | 01 §5 |
| 0010 | Autenticación OIDC (Keycloak) con patrón BFF | Aceptado (2026-11-01) | 02 §3 |
| 0011 | Archivos en almacenamiento S3 compatible e inmutable | Aceptado (2026-11-01) | 02 §7 |
| 0012 | Tailwind CSS en el `.component.css` de cada componente; hoja global solo para estilos reutilizados | Aceptado (2026-11-01) | 01 §11 |
| 0013 | Monorepo temporal y separable: *backend* y *frontend* son proyectos autónomos sin archivos, herramientas ni rutas compartidas, que se separarán en repositorios propios; el único contrato entre ellos es el OpenAPI publicado por el backend. Documentación, SDD, e2e e infraestructura compartida se quedan en este repositorio | Aceptado (2026-11-01) | 01 §14 |
| 0014 | Proceso SDD + TDD obligatorio, también para agentes de IA | Aceptado (2026-11-01); modificado en parte por el ADR 0040 | 05 |
| 0015 | *Trunk‑based development*, Conventional Commits, versionado semántico | Aceptado (2026-11-01) | 04 §8 |
| 0016 | Tipo `Dinero` sobre `BigDecimal`; redondeo solo al final y según la configuración | Aceptado (2026-11-01) | 01 §7, 04 §3 |
| 0017 | Código en inglés (alineado con el ERD); interfaz y documentación en español; glosario obligatorio | Aceptado (2026-11-01) | 01 §15 |
| 0018 | Librería de componentes propia `liv-components` en el monorepo; las pantallas solo componen sus componentes; *tokens* generados desde Figma | Aceptado (2026-11-01); modificado en parte por el ADR 0022 (ubicación en `ui/` y publicación en npm) y por el ADR 0024 (tema de Keycloak) | 01 §11.1 |
| 0019 | Diseño en Figma aprobado antes de implementar toda pantalla nueva, con la excepción de las pantallas que copian la estructura de otra existente | Aceptado (2026-11-01); complementado por el ADR 0040 | 01 §11.2, 05 §3 |
| 0020 | Alojamiento en AWS: ECS sobre Fargate, RDS for PostgreSQL, S3, ECR, Secrets Manager y KMS; sin servicios que impidan llevar la aplicación a otro proveedor | Aceptado (2026-11-01) | 03 §5 |
| 0021 | Backend con la base que el equipo ya usa, mejorada: Maven con *wrapper* y un artefacto (`liv-api`) en la raíz de `backend/`; módulos como paquetes con capas `api`/`application`/`domain`/`infrastructure`; API pública del módulo en su paquete raíz; migraciones en `src/main/resources/db/migration`; pruebas guardianas de catálogo, capas y tamaño sin excepciones; Google Java Format. Reemplaza el uso de Gradle y de subproyectos por módulo | Aceptado (2026-11-01) | 01 §4, §14 |
| 0022 | La librería `liv-components` es un proyecto autónomo en la raíz del monorepo (`ui/`), separable como `backend/` y `frontend/`; se publica en npm como paquete público (el *scope* `@liv` es de otra organización) con versionado semántico y etiquetas `ui-vX.Y.Z`, y el frontend la instala con versión exacta. Reemplaza en el ADR 0018 la ubicación dentro del frontend y el consumo por alias de código fuente | Aceptado (2026-11-01); reemplazado en parte por el ADR 0042 (la publicación) | 01 §11.1, §14 |
| 0023 | Dependencias de la feature 001 (inicio de sesión): *starters* de seguridad, JPA, Flyway, *outbox* JDBC de Spring Modulith, ShedLock, Spring Cloud Gateway, Spring Session JDBC, Bucket4j, `keycloak-config-cli`, `ng-openapi-gen` (solo frontend), Storybook, Playwright y Caddy para e2e; iconos Lucide copiados sin dependencia | Aceptado (2026-11-01) | `docs/adr/ADR-0023-…`, feature 001 |
| 0024 | Identidad como proyecto `backend/identity/` (*realm* como código para todos los entornos, capa solo de desarrollo, tema e imágenes publicadas) y excepción del tema de Keycloak al ADR 0018 | Aceptado (2026-11-01) | `docs/adr/ADR-0024-…`, 01 §11.1, §14 |
| 0025 | Dependencias entre módulos `audit → core` y `audit → platform`; endpoints entre servicios `/internal/v1`; filas de auditoría de plataforma y roles de BD nuevos | Aceptado (2026-11-01) | `docs/adr/ADR-0025-…`, 01 §3.2, §10, 02 §5 |
| 0026 | Dependencias de desarrollo de `ui/` (Tailwind, axe-core, complementos de Storybook y los pares obligatorios de `@storybook/angular`) y excepción acotada de vulnerabilidades de desarrollo (vence el 2027-01-31) | Aceptado (2026-11-02) | `docs/adr/ADR-0026-…`, ADR 0023, 02 §11 |
| 0027 | Comparador de cambios incompatibles de los contratos OpenAPI (`openapi-diff-maven` 2.1.7, solo en CI) y su publicación como *releases* `contract-<nombre>-vX.Y.Z`; aprobación con la etiqueta `contrato-incompatible` y versión mayor | Aceptado (2026-11-04) | `docs/adr/ADR-0027-…`, 01 §10, 04 §8–§9 |
| 0028 | SDD adaptativo: evaluación previa antes de la especificación; el flujo directo reemplaza al tipo «trivial» y el SDD sigue siendo la metodología principal (complementa al ADR 0014) | Aceptado (2026-11-05); reemplazado en parte por el ADR 0040 | `docs/adr/ADR-0028-…`, 05 §3.3, `AGENTS.md` §4.3 |
| 0029 | `axe-core` 4.14.0 como dependencia de desarrollo de `frontend/`, para la prueba de accesibilidad de cada pantalla (001-19); el contraste lo cubre el e2e de T23 | Aceptado (2026-11-05) | `docs/adr/ADR-0029-…`, `AGENTS.md` §4.5, feature 001 T22 |
| 0030 | Pruebas de navegador (`e2e/`, Playwright) contra el entorno local de desarrollo hasta antes de producción; las imágenes publicadas, `infra/` con TLS y el CI de e2e (IN‑09, F0‑12) quedan para antes de producción | Aceptado (2026-11-06) | `docs/adr/ADR-0030-…`, 01 §14.1 (IN‑09), `AGENTS.md` §4.2 |
| 0031 | Criterio de cierre de la Fase 0: *walking skeleton* en el entorno local con las pruebas de navegador en verde, CI de cada proyecto en verde y obligatorio, y F0‑02, F0‑10 y F0‑11 hechos; *staging* antes de la primera entrega a usuarios y cada pendiente restante con su momento | Aceptado (2026-11-07) | `docs/adr/ADR-0031-…`, §8 |
| 0032 | Esquema de la configuración de jurisdicción: validadores `networknt` 3.0.9 (backend) y `jsonschema` 4.26.0 (raíz), con un subconjunto portable de JSON Schema y de YAML; versiones inmutables en *releases* `jsonschema-<nombre>-vMAYOR.MENOR` | Aceptado (2026-11-08) | `docs/adr/ADR-0032-…`, 01 §5.3, feature 004 |
| 0033 | Orquestador de la feature en curso: una feature a la vez, paralelismo entre las tareas que no dependen unas de otras ni comparten recursos, dependencias y recursos declarados en `tasks.md`, un solo escritor de `ESTADO.md` y escalamiento escrito a la persona; sin autonomía de integración | Aceptado (2026-11-08); reemplazado en parte por el ADR 0040 | `docs/adr/ADR-0033-…`, 05 §6, *skill* `liv-orquestador` |
| 0034 | Casos comunes por versión: los casos de validación de la versión X del esquema de configuración se evalúan con las versiones hasta X, también en el validador de la raíz y en el de la opción 1.5.9 (complementa al ADR 0032) | Aceptado (2026-11-09) | `docs/adr/ADR-0034-…`, ADR 0032, feature 005 (P18) |
| 0035 | Dependencias entre módulos `audit → tax`, `tax → platform` y `tax → shared` (y `platform → shared` en `ModularityTest`); errores de negocio en `shared`, traducidos por `platform`; la zona tributaria como propiedad con el `Clock` en UTC | Aceptado (2026-11-13) | `docs/adr/ADR-0035-…`, 01 §3.2, ADR 0025, feature 007 (H2‑5) |
| 0036 | El original de la configuración de jurisdicción en la base de datos (`BYTEA` de hasta 1 MiB, solo texto UTF‑8 que el cargador seguro aceptó, inmutable, descargado por la API como adjunto), excepción temporal a 02 §7 hasta la feature de la opción 1.3 o antes de producción, que escanea y migra los originales conservando su SHA‑256 (modifica en parte al ADR 0031) | Propuesto | `docs/adr/ADR-0036-…`, 02 §7, feature 008 (decisión 10) |
| 0037 | Dependencias entre módulos de la feature 008: `jurisdiction → platform`, `jurisdiction → shared`, `jurisdiction → core` (CJ17), `tax → jurisdiction` (puerto `FiscalYearDirectory` y fachada `PublishedJurisdictionConfigs`) y `audit → jurisdiction`; el dominio de `jurisdiction` solo depende de `shared` | Propuesto | `docs/adr/ADR-0037-…`, 01 §3.1 y §3.2, ADR 0025 y 0035, feature 008 (decisión 16 y H2‑11) |
| 0038 | Piezas comunes del motor de ingesta en `platform.ingestion` (interfaz con nombre de Spring Modulith, la primera): coordinador `IngestionEngine`, ocho estados con segregación, registro de intentos rechazados en su propia transacción, códigos `CG`, el 413 `PayloadTooLarge` como única excepción al ADR 0035, y un tope fijo del cuerpo, el mismo en el BFF y en la API, sin auditoría por encima de él | Propuesto | `docs/adr/ADR-0038-…`, 01 §5.3 y §6, 02 §7, ADR 0025 y 0035, feature 008 (decisión 2, H2‑8 y H2‑10) |
| 0039 | Cargador de YAML de producción: `org.yaml:snakeyaml` declarado en `compile` con la versión de Spring Boot, `json-schema-validator` 3.0.9 en `compile` sin `jackson-dataformat-yaml`, ningún convertidor de YAML y un solo cargador, también para las pruebas (reemplazará en parte al ADR 0032 al aceptarse) | Propuesto | `docs/adr/ADR-0039-…`, 00 §5, ADR 0032 y 0034, feature 008 (decisión 3 y H2‑11) |
| 0040 | SDD por rebanadas verticales: spec corta por feature con una sola aprobación (H1), backlog de rebanadas en GitHub Issues, esfuerzo según lo que cuesta cambiar, revisión adversarial solo en las zonas rojas, las reglas y los documentos funcionales, prueba primero solo en las reglas tributarias, *issues* nuevos con la aprobación de la persona, deuda registrada con tope y `ESTADO.md` sin escritor único (modifica en parte los ADR 0014 y 0019 y reemplaza en parte los ADR 0028 y 0033) | Aceptado (2026-11-18); modificado en parte por el ADR 0043 (la aprobación de la publicación de `liv-components`); complementado por el ADR 0041 | `docs/adr/ADR-0040-…`, 05 §3, `AGENTS.md` §4 |
| 0041 | El agente mantiene el tablero del backlog: hace sin preguntar lo trivial y reversible, y pide en el chat la autorización de lo que es una decisión de la persona, incluido mover una rebanada a «Lista» (complementa al ADR 0040) | Aceptado (2026-11-18) | `docs/adr/ADR-0041-…`, `AGENTS.md` §4.2, *skill* `liv-backlog` |
| 0042 | Publicación automática de `liv-components`: al integrar el *commit* que sube la versión, con aprobación humana en el entorno protegido `npm`, publicación de confianza de npm (OIDC) con el entorno exigido, sin clave guardada y con procedencia; sin publicación a mano (reemplaza en parte al ADR 0022) | Aceptado (2026-11-19); reemplazado en parte por el ADR 0043 (quién ejecuta la aprobación) | `docs/adr/ADR-0042-…`, feature 002 |
| 0043 | El agente aprueba o vuelve a ejecutar la publicación de `liv-components` solo después de mostrar en el chat, completos, la ejecución, el *commit*, `nombre@versión`, el SHA‑256 del `.tgz` y sus archivos, y de que la persona confirme en el chat esa ejecución concreta; rechazar y cancelar, a pedido; sigue prohibido cambiar la protección del entorno `npm`, los *rulesets*, el publicador de confianza, el paquete en npm, mover o borrar etiquetas y publicar con un comando (reemplaza en parte al ADR 0042) | Aceptado (2026-11-20) | `docs/adr/ADR-0043-…`, *issue* #244 |

---

## 7. Decisiones del equipo

Insumos que la documentación funcional no resolvía y que cambian el despliegue, la seguridad o el proceso. Revisadas con el equipo el **2026-11-01**.

| # | Decisión | Resultado | Estado | Afecta |
|---|---|---|---|---|
| P1 | Dónde se aloja el sistema | **Nube pública: AWS** (ADR 0020). La región se elige con jurídica, porque alojar fuera de Colombia es transferencia internacional de datos personales (Ley 1581 de 2012) | ✅ Decidida · región pendiente | 03 §3–§5, 02 §6 y §10 |
| P2 | Proveedor de identidad | **Keycloak propio**, desplegado en AWS; se puede federar después con un directorio de la entidad | ✅ Decidida | 02 §3 |
| P3 | Experiencia del equipo en Java / Spring | **El equipo tiene experiencia**: se confirma el ADR 0001 | ✅ Decidida | 00 §3 |
| P4 | Plataforma Git | **GitHub**; posible migración futura a Bitbucket, por lo que los *pipelines* se mantienen portables | ✅ Decidida | 04 §8–§9 |
| P5 | Volumen objetivo | **Producto multi‑inquilino para departamentos** (hasta ~1.000.000 de vehículos y 500 usuarios); Ipiales es el primer inquilino | ✅ Decidida | 03 §1 |
| P6 | Disponibilidad, RPO y RTO | **Los define la entidad.** Mientras llega el requisito formal se diseña con el supuesto: 99,5 % en horario laboral, RPO 15 min, RTO 4 h | ⏳ Esperando a la entidad | 03 §1, §5, §7 |
| P7 | Retención documental y de auditoría | **No se borra nada** hasta que jurídica entregue la tabla de retención documental (Ley 594 de 2000) | 🔄 Provisional | 02 §6, 03 §7 |
| P8 | Firma digital de actos | **Después del piloto**; queda el puerto previsto | ✅ Decidida | 01 §13 |
| P9 | Portal del contribuyente | **Después del piloto**; la API y `liv-components` ya lo permiten | ✅ Decidida | 01 §1 |
| P10 | Responsable de diseño y plan de Figma | **No hay diseñador dedicado**: diseñan el equipo o los agentes con el servidor MCP de Figma, y **aprueba el responsable funcional** del módulo. Plan de Figma: **Professional con Dev Mode**. No incluye Code Connect (exige Organization o Enterprise), así que la correspondencia Figma ↔ `liv-components` se hace por nombres iguales y se documenta en Storybook | ✅ Decidida | 01 §11, 05 §3 y §6 |

---

## 8. Hoja de ruta

Ninguna fase empieza sin su documento funcional aprobado y sin sus pendientes críticos resueltos. Cada fase se ejecuta como una serie de cambios SDD (doc. 05).

| Fase | Contenido | Documento funcional | Criterio de salida |
|---|---|---|---|
| **0 — Fundaciones** | Sin funcionalidad de negocio (detalle abajo) | Esta serie 00–05 | *Walking skeleton* funcionando en el entorno local con las pruebas de navegador en verde, CI de cada proyecto en verde y obligatorio, y F0‑02, F0‑10 y F0‑11 hechos (ADR 0031). *Staging*, antes de la primera entrega a usuarios |
| 1 — Tablas base y configuración | Vigencias (1.4), normas (1.3), cargue de avalúos (1.5.1–1.5.4), tarifas, calendario, beneficios, sanciones (1.5.5–1.5.8), configuración de jurisdicción (1.5.9), consultas 1.6 | 01, 03 | Tablas 2026 y configuración de Ipiales publicadas en *staging* con las mismas cifras de la prevalidación (Doc. 03 §2 y §9.2) |
| 2 — Homologación y liquidación individual | Homologación 2.6, motor de liquidación, liquidación individual (3.1) y simulador (3.3) | 02, 03 | Los ejemplos de Doc. 02 §B.9 y Doc. 03 §9.3 pasan como pruebas *golden* |
| 3 — Liquidación masiva | Corridas 3.2, excepciones, consultas 3.6 | 02 | Corrida con volumen objetivo dentro del tiempo de 03 §1, con reinicio probado |
| 4 — Cuenta corriente y recaudo | Módulo 4 completo | 04 | CA‑4.01 a CA‑4.13 automatizados en verde |
| 5 — Cartera | Apertura de cartera histórica (5.1), intereses de mora (5.2), sanciones (5.3), prescripción (5.4), cortes y antigüedad (5.5), consultas (5.6) | 05 (borrador v0.1, con los pendientes de su §11) | Por definir: antes se resuelven los pendientes del Doc. 05 §11 |
| 6 — Cobro y medidas cautelares | Esquemas `collection` y `enforcement` | **Pendiente** | Por definir |

### 8.1 Entregables de la Fase 0

| # | Entregable | Documento |
|---|---|---|
| F0‑01 | Reorganización del repositorio: documentación en `docs/` (hecho); creación de `backend/` y `frontend/` como proyectos autónomos y separables al iniciar sus esqueletos (F0‑04, F0‑05) | 01 §14 |
| F0‑02 | ADR 0001–0022 revisados y aceptados (o reemplazados), con un archivo por ADR en `docs/adr/` | 00 §6 |
| F0‑03 | `AGENTS.md` / `CLAUDE.md` jerárquicos, *skills* del proyecto, plantillas SDD, ganchos del agente y de Git | 05 |
| F0‑04 | Esqueleto de backend con los módulos vacíos, verificación de fronteras y reglas de arquitectura activas | 01, 04 |
| F0‑05 | Esqueleto de frontend con autenticación, *layout*, menú dirigido por permisos y cliente API generado, construido solo con componentes de `liv-components` | 01 §11 |
| F0‑05a | Páginas de guía, fundamentos y componentes en el archivo de Figma LIV‑Diseño (las páginas ya existen, sin contenido), con los estilos locales (ya creados: 28 de color, 13 de texto, 5 de efecto) y los primeros componentes; librería `liv-components` con los *tokens* generados, los primitivos y la plantilla de consulta; Storybook y regresión visual en CI | 01 §11.1 |
| F0‑05b | Diseños en Figma aprobados del *layout* general, inicio de sesión y menú | 01 §11.2 |
| F0‑06 | Docker Compose local: PostgreSQL, Keycloak con usuarios de prueba, MinIO, ClamAV y observabilidad opcional | 03 §4 |
| F0‑07 | Flujos de GitHub Actions con todas las compuertas de calidad, aunque haya poco código | 04 §9 |
| F0‑08 | Base de datos: roles, RLS de ejemplo y primera migración con los catálogos de dominio | 01 §9, 02 §5 |
| F0‑09 | Infraestructura de auditoría, correlación y observabilidad funcionando de extremo a extremo | 02 §9, 03 §6 |
| F0‑10 | Esquema JSON de la configuración de jurisdicción, validado en CI contra los dos YAML existentes | 01 §5 |
| F0‑11 | Pruebas *golden* escritas (en rojo) con los ejemplos de los documentos funcionales | 04 §5 |
| F0‑12 | Una prueba Playwright de extremo a extremo (inicio de sesión → menú) en CI. Hasta antes de producción corre en local, contra el entorno de desarrollo (ADR 0030) | 04 §5 |

Qué entregables bloquean el cierre de la Fase 0 y cuándo se hace cada pendiente restante: ADR 0031.
