# ADR-0036 · El original de la configuración de jurisdicción en la base de datos (excepción temporal)

- **Estado:** Propuesto
- **Fecha:** 2026-11-30
- **Decisores:** responsable del proyecto, que aprobó la decisión en la H1 de la feature 008 (decisión 10, 2026-11-16) y el modelo que la usa en su H2 (H2‑2 y H2‑11, 2026-11-17); la acepta en la H3 del PR que agrega este ADR (equipo de una persona, `AGENTS.md` §4.3)
- **Documentos relacionados:** `spec/features/008-configuracion-jurisdiccion/spec.md` (decisión 10, criterios 008-04, 008-05, 008-07 y 008-41); `spec/features/008-configuracion-jurisdiccion/plan.md` («Ajustes al modelo de datos», H2‑2, H2‑8 y «Amenazas»); `docs/arquitectura/02` §7 y §8; `docs/funcional/01` §2 (principio 4); `docs/funcional/03` §5.6; ERD 2.5 (esquema `jurisdiction`), estos tres en su versión del PR de documentos de la feature 008; ADR 0020, 0031 (F0‑06), 0032, 0034 y, propuestos en la misma rebanada, 0038 (topes) y 0039 (cargador de producción). Orden de integración: los documentos de la feature 008, este ADR con el 0037, y después el 0038 con el 0039. Si el 0039 no se aceptara, el cargador seguro sigue siendo el de los casos comunes (ADR 0032 y 0034)

## Contexto

La opción 1.5.9 (feature 008) carga el archivo YAML de configuración de jurisdicción de cada vigencia y debe guardar el **original sin cambios**, con su SHA‑256, para poder descargarlo después y reproducir lo que se validó y se publicó (008-04, 008-05 y 008-41; impulsores D6, D9 y D10 del doc. 00 §2). El Doc. 01 §2, principio 4, pide además guardarlo «en almacenamiento documental».

El `docs/arquitectura/02` §7 fija los controles de todo archivo cargado: escaneo con ClamAV antes de cualquier lectura, guarda en un almacenamiento de objetos con versionado y bloqueo (inmutable) y descarga por URL firmada de corta duración. Ninguna de esas piezas existe todavía. El ADR 0031 dejó MinIO y ClamAV (F0‑06) para «la primera feature que suba archivos (1.3 o 1.5.x)», y la 1.5.9 resulta ser esa primera feature. La decisión 10 de su H1 los dejó para la feature de la opción 1.3 (normas y soportes, con su PDF), que es la primera que necesita guardar documentos de forma general.

Construir ahora el almacenamiento de objetos y ClamAV solo para la 1.5.9 adelantaría decisiones de la 1.3 (servicio, cubos, políticas, retención) y alargaría una feature que ya es grande. Por otro lado, el archivo de la 1.5.9 es pequeño, es texto, lo lee un cargador seguro que rechaza lo que no entiende (ADR 0032 y 0034, `docs/arquitectura/02` §7, fila «YAML») y nunca se interpreta fuera de ese cargador.

## Opciones consideradas

1. **Construir ya el almacenamiento de objetos y ClamAV** (decisión 10, alternativa descartada). Cumple el §7 completo, pero adelanta las decisiones de la 1.3 y agrega infraestructura nueva al entorno local y a AWS (ADR 0020) en una feature de configuración.
2. **Guardar el original en la base de datos, acotado y temporal.** Cumple la inmutabilidad y la integridad con lo que ya existe (PostgreSQL, permisos por columna y disparadores), sin antivirus, y deja una deuda con un fin definido por un evento.
3. **No guardar el original, solo el contenido leído.** Pierde los bytes exactos, el SHA‑256 deja de poder comprobarse y la descarga de 008-04 no sería el archivo cargado.

## Decisión

Opción 2, como **excepción temporal** al `docs/arquitectura/02` §7 y al Doc. 01 §2, principio 4 (almacenamiento documental), solo para el original de la configuración de jurisdicción. **Modifica en parte al ADR 0031:** exime solo a la 1.5.9, primera feature que sube archivos, de traer MinIO y ClamAV (F0‑06). Para cualquier otra feature que suba archivos, el ADR 0031 sigue igual.


- **Dónde:** la columna `original_file` (`BYTEA NOT NULL`) de `jurisdiction.jurisdiction_config` (ERD 2.5), con `CHECK (octet_length(original_file) BETWEEN 1 AND 1048576)`: de 1 byte a **1 MiB**.
- **Qué se guarda:** solo **texto UTF‑8 que el cargador seguro aceptó** (el de producción del ADR 0039, con los casos comunes del ADR 0034), también cuando la validación da errores y la carga queda *Con errores*. Un archivo que el cargador rechaza (`CG-06`, Doc. 01 §2), por su tamaño, su codificación o su contenido, no se guarda: solo se audita el intento con su SHA‑256, salvo un cuerpo por encima del tope duro, que queda solo en el registro técnico (enmienda 2 de la feature 008; ADR 0038). Un archivo vacío lo rechaza el cargador (motivo `DOCUMENTOS` de los casos comunes), así que nunca llega al `CHECK` de 1 byte. El SHA‑256 se calcula al recibir los bytes y se guarda en `file_sha256`.
- **Inmutable:** desde que se guarda, `liv_app` no puede cambiar el original ni su SHA‑256 (permisos por columna, sin `DELETE`; ERD 2.5, regla 6 de `jurisdiction`). Una corrección es una carga nueva.
- **Descarga:** la sirve la API, nunca por URL directa al almacenamiento, después de comprobar el permiso `jurisdiction.config.download`, siempre como adjunto (`Content-Disposition: attachment`), con `Content-Type: application/octet-stream`, `X-Content-Type-Options: nosniff`, `Cache-Control: no-store` y un nombre que genera el servidor con la extensión `.yaml` (`config_jurisdiccion_<DANE>_<AÑO>_v<N>.yaml`). Cada descarga queda en la auditoría (008-04).
- **Sin antivirus, con el riesgo acotado:** el archivo no se escanea. Lo compensan que solo se guarda texto UTF‑8 que el cargador aceptó, que nunca se interpreta como YAML fuera de ese cargador, que solo se entrega como adjunto con `nosniff`, sin mostrarse en línea, y que los valores del archivo que la pantalla muestra (hallazgos y comparación) se muestran siempre escapados, con la sanitización de Angular (`docs/arquitectura/02` §8). «Aceptado por el cargador» no quiere decir inofensivo: una carga *Con errores* puede traer cualquier texto en sus valores, y es la que más riesgo tiene.
- **Sin tope de cargas:** cada carga que el cargador acepta guarda hasta 1 MiB que no se borra, también las *Con errores*, que no bloquean otra carga. No hay cuota por vigencia ni por usuario: se acepta ese riesgo, acotado a quien tiene el permiso de carga y auditado. Si hace falta un tope, lo decide la persona.
- **Fin de la excepción:** con la **feature de la opción 1.3 o antes de producción, lo que llegue primero** (decisión 10). Si otra feature trae antes ClamAV y el almacenamiento de objetos (por ejemplo, la de las opciones 1.5.2 a 1.5.4, que también sube archivos; ADR 0031), la persona decide si la migración se adelanta a esa feature. La feature que termine la excepción:
  - trae ClamAV y el almacenamiento de objetos del §7, si no los trajo antes otra feature;
  - **escanea todos los originales ya guardados** en `original_file`, de todos los estados, también los *Con errores*;
  - si el escaneo encuentra un original infectado: bloquea su descarga, lo deja en cuarentena, alerta y lo audita. Qué pasa con una versión *Publicada* infectada (si sigue vigente para liquidar) lo decide esa feature con la persona, sin borrar la fila (008-41);
  - **los migra** al almacenamiento de objetos con una migración que conserva su SHA‑256 (los bytes guardados y los migrados deben dar el mismo `file_sha256`), y cambia la columna por la referencia al objeto (`source_storage_key` del Doc. 03 hasta la v0.5), con *expand/contract*. La migración tiene que prever el disparador `jurisdiction.jurisdiction_config_guard()`, que rechaza cambiar una columna fuera de una transición, y dar a la columna nueva la misma protección (permisos por columna y disparador);
  - cambia la descarga a la URL firmada del §7, y revisa la carga (008-05) y la publicación (008-39), que hoy leen y guardan los bytes en la misma base de datos y en la misma transacción.
- **ClamAV en cuanto exista:** desde que ClamAV exista en el sistema, lo traiga la feature que lo traiga, toda carga nueva de la 1.5.9 pasa por él antes del cargador, aunque la migración de los originales no se haya adelantado.
- **Seguimiento:** el fin de la excepción no puede depender de la memoria. Se propone a la persona un *issue* `deuda` que lo registra (`liv-backlog`), junto con la aceptación de este ADR, y su número se cita aquí al aceptarlo (T7). La condición entra en la lista «antes de producción» del *roadmap*, junto a la T24 de la feature 001: no se despliega a producción con la excepción viva.
- **Alcance:** la excepción vale solo para este archivo. Ningún otro archivo cargado se guarda en la base de datos por este ADR.

## Consecuencias

- **Positivas:**
  - la 1.5.9 guarda el original exacto, inmutable y descargable sin infraestructura nueva;
  - la publicación y la validación leen los bytes guardados en la misma base de datos y en la misma transacción, sin una llamada externa que pueda fallar a mitad de camino (008-39);
  - el SHA‑256 se puede comprobar en cualquier momento contra los bytes guardados.
- **Negativas o costos:**
  - archivos sin antivirus hasta el fin de la excepción: es un riesgo aceptado, acotado por el cargador seguro, el tamaño, la descarga como adjunto y la sanitización de la pantalla;
  - los originales ocupan la base de datos (hasta 1 MiB por carga) y van en sus respaldos, que crecen con cada carga, también con las *Con errores*, sin tope;
  - queda una migración pendiente cuyo fin es un evento (la 1.3 o la salida a producción), no una fecha: la sostienen el *issue* `deuda` y la condición del *roadmap*;
  - al terminar la excepción, la publicación ya no lee los bytes en su misma transacción, y la feature que la termine revisa 008-05 y 008-39.
- **Qué cambia en el repositorio:**
  - la tabla del doc. 00 §6, con la fila 0036;
  - **al aceptar este ADR (T7):** el estado del ADR 0031 y su fila del doc. 00 §6 pasan a «modificado en parte por el ADR 0036 (MinIO y ClamAV no llegan con la 1.5.9)», con la fecha de la aceptación, y se cita aquí el número del *issue* `deuda`. Mientras este ADR esté en «Propuesto», no se tocan;
  - el `docs/arquitectura/02` §7, con la remisión a este ADR en las filas «Antivirus», «Integridad» y «Descarga», y su versión;
  - para quien coordina la feature 008 y la persona: el *issue* `deuda` de «Seguimiento», la línea del *roadmap* y el F0‑06 de `ESTADO.md`, que dice que MinIO y ClamAV llegan con la primera feature que suba archivos;
  - en el *backend* (feature 008): la columna `original_file` con su `CHECK` y sus permisos, y la descarga con sus cabeceras;
  - el ERD 2.5 y el Doc. 03 v0.6 §5.6, del PR de documentos de la feature 008, describen la columna: este ADR se integra después de ese PR;
  - la feature de la opción 1.3 hereda las obligaciones de «Fin de la excepción».
