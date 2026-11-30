# ADR-0038 · Piezas comunes del motor de ingesta en `platform`: coordinador, ciclo de vida, registro de intentos rechazados y topes del cuerpo

- **Estado:** Propuesto
- **Fecha:** 2026-11-30
- **Decisores:** responsable del proyecto, que aprobó la decisión en la H1 de la feature 008 (decisión 2, 2026-11-16) y su detalle en la H2 (H2‑4, H2‑8, H2‑10, H2‑11 y H2‑24, 2026-11-17); la acepta en la H3 del PR que agrega este ADR (equipo de una persona, `AGENTS.md` §4.3)
- **Documentos relacionados:** `spec/features/008-configuracion-jurisdiccion/spec.md` (decisiones 1, 2, 7, 10 y 18; criterios 008-03, 008-05, 008-07, 008-10, 008-33, 008-37, 008-38, 008-39 y 008-47; enmienda 2); `spec/features/008-configuracion-jurisdiccion/plan.md` («Enfoque», «Códigos de rechazo (H2‑4)», «Topes de tamaño (H2‑8)», H2‑10, H2‑24, C3, C9 y «Amenazas»); `docs/arquitectura/01` §5.3 y §6; `docs/arquitectura/02` §7; `docs/funcional/01` §2; `docs/funcional/03` §5.3; ADR 0008, 0025, 0034, 0035, 0036 y 0037; Doc. 01 §6.4 y ERD (`valuation.valuation_import_batch`, con sus propios estados)

## Contexto

El `docs/arquitectura/01` §6 dice que el motor de ingesta se construye una sola vez en `platform` y que cada módulo aporta sus piezas variables. Lo usarán al menos cinco cargas (1.5.3, 1.5.9, 4.2.2, 4.6.1 y 5.x), y la 1.5.9 (feature 008) es la primera. La decisión 2 de su H1 pide construir en `platform` **solo las piezas comunes que la 1.5.9 necesita**, sin el *staging* por filas, que no necesita, y alinear el diagrama de estados del §6.

Hay que decidir:

- **Qué piezas son comunes y cómo se publican.** Hoy ningún módulo expone una interfaz con nombre de Spring Modulith; `jurisdiction` debe poder usar el motor sin ver el resto de `platform`.
- **Quién coordina la carga y las transiciones**, qué queda dentro de la transacción y qué fuera, para que ninguna transacción espere a la red (plan, «Enfoque»).
- **Cómo se audita un rechazo** cuando la transacción del negocio se deshace (decisión 18; 008-07, 008-33 y 008-47).
- **Los códigos de rechazo comunes** (`CG-01` a `CG-06`, Doc. 01 §2) y el estado HTTP del archivo demasiado grande, que no encaja en los tipos del ADR 0035 (409 y 422).
- **El tope del cuerpo** en el BFF y en la API. El `docs/arquitectura/02` §7 decía «límite por tipo de carga, configurado en `parametros_sistema`», y la enmienda 2 de la spec (H2‑8) fijó un tope técnico, el mismo en los dos, con una particularidad: el *gateway* del BFF quita el `Content-Length` al reenviar.

## Opciones consideradas

**Dónde viven las piezas comunes**

1. **Un motor propio en `jurisdiction`, que se extrae después** (decisión 2, alternativa descartada). Contradice el §6 y obliga a moverlo con la segunda carga.
2. **Las piezas comunes en `platform`, publicadas como interfaz con nombre (`@NamedInterface("ingestion")`), y las variables en el módulo** detrás de interfaces que define `platform`.

**La auditoría de un rechazo**

3. **Auditar dentro de la transacción del negocio.** El rechazo la deshace y el evento se pierde con ella.
4. **Un registro aparte, con su propia transacción, llamado sin transacción activa** (H2‑10): el patrón de `JdbcSessionStore.denied` de la feature 001, sin cambiar el del ADR 0025.

**El tope del cuerpo**

5. **Un límite por tipo de carga en `parametros_sistema`** (02 §7). El BFF tendría que conocer la ruta y el parámetro, y el tope de los casos comunes (ADR 0032) podría desalinearse.
6. **Que el BFF avise a la API de los cuerpos que corta, para auditarlos** (propuesta de la H2, descartada en la enmienda 2): necesitaba un mecanismo de autorización nuevo entre el BFF y la API y chocaba con el *gateway*.
7. **Un tope técnico fijo, el mismo en el BFF y en la API, sin auditoría por encima de él** (H2‑8, enmienda 2).

## Decisión

Opciones 2, 4 y 7.

**Piezas comunes y su lugar.**

- Viven en **`platform.ingestion`**, publicado como **interfaz con nombre de Spring Modulith (`@NamedInterface("ingestion")`)**, la primera del proyecto. Los módulos usan el motor por esa interfaz, sin ver el resto de `platform` (la flecha `jurisdiction → platform` es la del ADR 0037).
- Son código, sin tablas propias de `platform` ni *staging* por filas. Lo que guarda cada carga es del módulo (en la 1.5.9, `jurisdiction.jurisdiction_config`; ERD 2.5). Tres piezas que la decisión 2 nombraba como comunes quedan en el módulo, detrás de las interfaces de abajo, porque son de su tabla: la guarda del original (`VersionStore`), el reporte de hallazgos (el resultado de `IngestionRules`, que guarda el módulo) y la auditoría de las transiciones (los eventos del módulo, ADR 0037). `platform` solo audita el intento rechazado. Así lo dejó el plan aprobado en la H2 (C3 y C7), y se aparta del texto de la decisión 2 de la H1: la persona lo confirma al aceptar este ADR, y se anota en la spec.
- **`IngestionLimits`:** los topes como constantes, no configurables: `MAX_FILE_BYTES` = 1.048.576 (1 MiB, el del cargador seguro: regla (1) de los casos comunes, ADR 0034 y 004‑10) y `MAX_REQUEST_BYTES` = 1.114.112 (1 MiB + 64 KiB; el cuerpo es crudo, sin sobre).
- **`FileReceiver`:** recibe el cuerpo, cuenta los bytes al leer y calcula el SHA‑256 mientras lee, **fuera de la transacción**. Es el único dueño del tope en la API (véase «Topes»).
- **`IngestionStatus` e `IngestionLifecycle`:** los **ocho estados** de la decisión 7, con los nombres del Doc. 03 §5.3: `CARGADA` (solo de paso, no se guarda), `CON_ERRORES`, `VALIDADA`, `APROBADA`, `PUBLICADA`, `REEMPLAZADA`, `RECHAZADA` y `ANULADA`; y las acciones aprobar, rechazar, anular, publicar y reemplazar. Dan `CG-02` (transición no permitida, con el estado actual) y `CG-01` (segregación: el actor no es quien cargó para aprobar, rechazar y publicar, y es quien cargó para anular). **Es el ciclo de vida de la 1.5.9, su primer uso**, no el de todas las cargas: el Doc. 01 §6.4 y el ERD fijan otros estados para el lote de la 1.5.3 (`valuation.valuation_import_batch`) y el Doc. 01 §6.2 otros para el catálogo. La carga que necesite otro ciclo de vida (otros estados o transiciones) lo agrega a `platform.ingestion` con su ADR, sin cambiar el de la 1.5.9, y generaliza el coordinador para que lo reciba; la recepción, los topes y el registro de intentos rechazados se reutilizan tal cual.
- **`IngestionEngine`, el coordinador, sin transacción propia.** Como `RejectedAttemptLog`, comprueba al empezar que no haya una transacción activa y falla si la hay: así un caso de uso con `@Transactional` no deja una conexión tomada mientras se lee el cuerpo. Los casos de uso que lo llaman no llevan `@Transactional`, y una regla de ArchUnit lo comprueba.
  - **carga:** recibe y lee el archivo fuera de la transacción (`FileReceiver` y `IngestionReader`); después abre una transacción (`TransactionTemplate`, `READ_COMMITTED`) que toma el bloqueo de la vigencia, aplica las reglas (`IngestionRules`) y guarda (`VersionStore`). Si algo falla dentro, no queda nada;
  - **transiciones:** abre la transacción, lee la vigencia de la fila, toma el bloqueo de esa vigencia, **vuelve a leer la fila** bajo el bloqueo, aplica `IngestionLifecycle` y la parte del módulo, y guarda con un `UPDATE` condicionado al estado leído (0 filas da `CG-02`); la publicación usa además `IngestionPublisher`.
- **Interfaces que implementa el módulo**, en su `application` o su `infrastructure`, nunca en `domain` (ADR 0037): `IngestionReader` (el lector del formato), `IngestionRules` (el validador), `VersionStore` (guardar y leer la versión y hacer cada `UPDATE` condicionado) e `IngestionPublisher` (el paso de publicar). Todas las llama `IngestionEngine`.
- **Bloqueo:** un bloqueo consultivo de transacción (`pg_advisory_xact_lock`), con un espacio propio de la ingesta, distinto del de la creación de vigencias de la feature 007. En la 1.5.9 la clave es la administración y la vigencia, y lo toman la carga y todas las transiciones de la misma vigencia. La clave la da el módulo: una carga que no va por vigencia (por ejemplo, el archivo del banco) da la suya.
- **La segregación también en el dominio** (H2‑24): el agregado del módulo comprueba él mismo el actor y el estado de origen con `shared.RuleViolation`, sin depender de `platform`; `IngestionLifecycle` lo comprueba también, como pieza común. Es una comparación de dos identificadores en Java puro.

**Registro de intentos rechazados** (H2‑10).

- Un rechazo auditable (`CG-01`, o `CG-06` dentro del tope) **cierra primero la transacción del negocio** y después se registra con el puerto **`RejectedAttemptLog`**.
- `RejectedAttemptLog` es un puerto de `platform.ingestion`, y su implementación está en `platform/infrastructure`. Abre **su propia transacción**, con el contexto de la administración de la sesión, y publica el evento **`IngestionAttemptRejected`** (entidad, identificador si lo hay, vigencia, código, motivo, SHA‑256 si lo hay, usuario, administración, instante, `eventId` y `correlationId`) por el registro persistente de eventos (ADR 0008). `audit` lo escucha (`audit → platform`, ADR 0025, por la interfaz con nombre).
- **El motivo es solo un código** del catálogo cerrado (`TAMANO`, `ALIAS`, `CLAVE_REPETIDA`…; los de los casos comunes y los de la H2‑22): nunca lleva texto del archivo ni el mensaje de la excepción de la biblioteca, que puede copiar fragmentos del YAML. La auditoría es inmutable, así que lo que entra en ella no se puede corregir.
- **Se llama sin transacción activa:** lo comprueba y falla si la hay, así que nunca hay dos conexiones a la vez. Si su propia transacción falla, la respuesta al usuario no cambia y el fallo queda en el registro técnico con nivel `ERROR` y una métrica.
- Cada intento da exactamente un evento. **No cambia el patrón del ADR 0025** (eventos publicados por el registro persistente, que escucha `audit`): por eso no hace falta otro ADR para la decisión 18.

**Códigos y estados HTTP** (H2‑4).

- `CG-01` (422), `CG-02` (409), `CG-03` (409), `CG-04` (409), `CG-05` (422) y `CG-06` (422), definidos en el Doc. 01 §2, con `shared.RuleViolation` y los tipos del ADR 0035: 409 cuando el estado impide la acción y 422 cuando la regla rechaza la petición. En el contrato y en el código llevan el guion ASCII.
- **Única excepción al ADR 0035:** el archivo demasiado grande da **413** `CG-06` con el motivo `TAMANO`, con una excepción propia de `platform`, **`PayloadTooLarge`**, que lleva el SHA‑256 solo cuando lo tiene. Se lanza en dos sitios, dentro del caso de uso, así que pasa por el `DispatcherServlet` y la traduce `ProblemDetailsHandler` como cualquier otra:
  - entre `MAX_FILE_BYTES` y el tope duro, `FileReceiver` devuelve `Oversize` (tamaño y SHA‑256), e `IngestionEngine` registra el intento con `RejectedAttemptLog` y después lanza `PayloadTooLarge` con el SHA‑256, que va en la extensión `fileSha256`;
  - por encima del tope duro, `FileReceiver` la lanza sin SHA‑256 y sin registrar nada.
- Un plazo de lectura vencido da **408** con `SYS-408`, y un envío cortado a mitad da 400 `SYS-400`: códigos técnicos de `platform` sin regla, como `SYS-404`, sin auditoría.

**Topes del cuerpo** (H2‑8 y enmienda 2). Reemplazan, para todo `/api/**`, al «límite por tipo de carga en `parametros_sistema`» del `docs/arquitectura/02` §7:

- **El mismo tope en el BFF y en la API:** archivo de hasta `MAX_FILE_BYTES` y tope duro del cuerpo de `MAX_REQUEST_BYTES`.
- **El BFF**, en un filtro de `/api/**` que corre después de su cadena de seguridad y antes de que el *gateway* reenvíe:
  - si el `Content-Length` del navegador pasa del tope, responde **413** `CG-06` `TAMANO` (con la extensión `rejectedBy: bff`) sin leer el cuerpo;
  - si no, el cuerpo que reenvía el *gateway* lo lee siempre un flujo del filtro, que cuenta los bytes y aplica el plazo. Sin `Content-Length` (un cuerpo en trozos), el filtro lee hasta el tope + 1 byte **antes** de reenviar; si pasa, responde él mismo el 413 sin reenviar nada. Así la API nunca recibe por el BFF un cuerpo por encima del tope;
  - tiene un plazo total de lectura de 20 s (408 `SYS-408` si vence);
  - lo deja en su registro técnico, **sin auditoría**. Vale para todo `/api/**`, sin lista de rutas: una feature que necesite otro tope lo cambia con su ADR;
  - **ningún otro componente del BFF lee el cuerpo antes que este filtro.** El filtro se registra con un orden explícito: justo después de `springSecurityFilterChain` y antes de cualquier filtro que lea el cuerpo (el `FormFilter` del *gateway* tiene el orden 9901). Además:
    - el BFF desactiva el `FormContentFilter` de Spring (`spring.mvc.formcontent.filter.enabled: false`), que lee sin límite los formularios de PUT, PATCH y DELETE antes de la cadena de seguridad, y el `FormFilter` del *gateway* (`spring.cloud.gateway.server.webmvc.form-filter.enabled: false`, la clave de Spring Cloud Gateway Server MVC 5.0.x); el *multipart* queda desactivado (`spring.servlet.multipart.enabled: false`);
    - `/api/**` no usa formularios: el filtro responde 415 a `application/x-www-form-urlencoded` y a `multipart/*` sin leer el cuerpo, para que nada después (por ejemplo, un `getParameterMap()` del *gateway*) lo lea fuera de su flujo y de su plazo;
    - `server.tomcat.max-http-form-post-size` baja a como mucho el tope;
    - las pruebas del BFF comprueban que no existen los *beans* `FormFilter` ni `FormContentFilter`, y que un formulario por encima del tope y uno que gotea despacio reciben su 413 o 415 del BFF;
  - el tope del BFF es su propia constante (el BFF es otro proyecto, `AGENTS.md` §4.6, y no usa `IngestionLimits`): lo alinean `bff.yaml` 1.5.0, que lo declara, y las pruebas de punta a punta (E1), que fallan si el BFF y la API dan topes distintos;
  - el *gateway* reenvía el cuerpo a la API en *streaming* (es el riesgo que el plan C9 comprueba). Sin `Content-Length`, el filtro retiene hasta el tope + 1 byte antes de reenviar. Con `Content-Length`, si el plazo de 20 s vence a mitad del reenvío, la API puede recibir un prefijo cortado y responder `SYS-400`; el BFF responde al navegador su 408 aunque el *gateway* esté reenviando, y las pruebas del BFF lo comprueban.
- **La API no depende del `Content-Length`**, porque el *gateway* del BFF lo quita al reenviar (`RemoveContentLengthRequestHeadersFilter`, activo por omisión en Spring Cloud Gateway Server MVC, que no se desactiva). Recibe el cuerpo en *streaming* (`InputStreamResource`, sin copiarlo a memoria antes del controlador) y, **después de comprobar el permiso** (un usuario sin permiso recibe 403 sin que la aplicación lea el cuerpo):
  - hasta `MAX_FILE_BYTES`, `FileReceiver` entrega el archivo;
  - entre `MAX_FILE_BYTES` y el tope duro, lo lee entero, calcula el SHA‑256 y responde 413 `CG-06` `TAMANO`, **auditado** con el SHA‑256;
  - por encima del tope duro, deja de leer al primer byte de más y lanza `PayloadTooLarge` (413, con `Connection: close`), solo en el registro técnico, **sin auditoría**. Por el BFF no llega nunca un cuerpo así; solo pasaría con una llamada directa a la API;
  - nunca lee más que el tope + 1 byte, y tiene un plazo total de lectura de 25 s, por debajo del `read-timeout` de 30 s del cliente del BFF.
- **Tomcat**, en la API y en el BFF: `max-swallow-size` de 64 KiB (nunca un valor negativo, que lo deja sin límite), para no seguir leyendo a un cliente después de un 403, 408 o 413; `connection-timeout` de 20 s; y, en la API, `keep-alive-timeout` de 60 s.
- **Riesgo que se comprueba en la implementación:** toda respuesta que la API da sin leer el cuerpo (el 401 de un *token* inválido, el 403 de un usuario sin permiso, el 404, el 405 o el 415 de `application/yaml`) deja de leer, y Tomcat solo descarta 64 KiB, mientras el BFF sigue enviando hasta el tope. Por el BFF, esa respuesta podría llegar al navegador como un 5xx, y 008-03 exige el 403 por debajo del tope. Se prueba de punta a punta por el BFF, al menos el 403 y el 415 con un cuerpo de 1 MiB. **Si falla, el arreglo es obligatorio** antes de abrir la opción; la persona elige el medio (por ejemplo, subir el `max-swallow-size` de la API hasta `MAX_REQUEST_BYTES`, que cambia los 64 KiB de la H2‑8: la API solo se alcanza por el BFF, que ya acota el cuerpo).
- **Los cuerpos JSON** de las demás peticiones (por ejemplo, aprobar o rechazar) solo los acota el tope del BFF: la API los lee con Jackson antes del permiso, como en el resto de la API, y no se alcanza sin pasar por el BFF.
- **Lo que se pierde** (enmienda 2): la auditoría de los intentos por encima del tope duro, que quedan solo en los registros técnicos; y un usuario sin permiso que envía más del tope recibe el 413 del BFF y no un 403, porque el BFF no conoce los permisos.

**Lo que este ADR no construye.** El *staging* por filas, el registro de filas originales y normalizadas, la vista previa, la exportación de errores, el antivirus y el almacenamiento de objetos del §6 y del 02 §7 llegan con la primera carga que los necesite (la 1.5.3, o la feature de la opción 1.3 con el ADR 0036). Esa feature los agrega a `platform.ingestion` con su ADR.

## Consecuencias

- **Positivas:**
  - el motor existe una sola vez y la 1.5.9 lo usa por una interfaz con nombre, así que la segunda carga reutiliza la recepción, los topes, la segregación y el registro de rechazos;
  - ninguna transacción espera a la red ni a un cliente lento;
  - los rechazos por segregación y por el cargador quedan auditados aunque la operación no cambie nada;
  - el tope es uno solo y está en el código, alineado con el del cargador y los casos comunes; las pruebas de punta a punta comprueban que el BFF y la API dan el mismo.
- **Negativas o costos:**
  - el tope del BFF vale para todo `/api/**`: una carga más grande en el futuro obliga a un ADR que lo cambie en los dos proyectos;
  - los intentos por encima del tope duro no quedan en la auditoría, solo en los registros técnicos;
  - el 413 es la única excepción al ADR 0035, con su excepción propia en `platform`;
  - el registro de intentos rechazados abre una segunda transacción por intento; si falla, el intento queda solo en el registro técnico;
  - con un cuerpo en trozos, el BFF retiene en memoria hasta 1,06 MiB por cada carga que corre a la vez;
  - el coordinador aplica el ciclo de vida de la 1.5.9: la segunda carga con otro ciclo de vida lo generaliza (por ejemplo, el ciclo de vida como parámetro del coordinador), con su ADR;
  - el BFF y la API tienen cada uno su constante del tope: las alinean el contrato y las pruebas de punta a punta, no el código;
  - el 403 por el BFF con un cuerpo grande queda como riesgo que se comprueba en la implementación.
- **Qué cambia en el repositorio:**
  - la tabla del doc. 00 §6, con la fila 0038;
  - el `docs/arquitectura/01` §5.3 (cuándo se construye cada materialización, y que la validación de los anexos en la raíz, IN‑11, llega con la feature aparte del validador de los anexos) y §6 (el diagrama de estados, sin `RECIBIDO` ni `RECHAZADO` como estados guardados, y qué piezas existen ya), y su versión;
  - el `docs/arquitectura/02` §7 (fila «Tamaño») y su versión;
  - el `docs/arquitectura/01` §3.2: un módulo usa a otro por su paquete raíz **o por una interfaz con nombre que aprobó un ADR** (la de `platform.ingestion` es la primera);
  - en el *backend* (feature 008): `platform.ingestion`, `ProblemDetailsHandler` (`PayloadTooLarge` y `SYS-408`), el `application.yml` de la API, la regla de ArchUnit de los casos de uso sin `@Transactional`, y el filtro, el `application.yml` (los filtros de formularios y `max-http-form-post-size`) y `bff.yaml` 1.5.0 del BFF;
  - las reglas de trabajo, la constitución y los ADR 0025 y 0035 no cambian; el 413 se registra aquí como su única excepción.
