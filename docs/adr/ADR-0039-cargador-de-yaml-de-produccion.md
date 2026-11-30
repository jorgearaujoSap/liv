# ADR-0039 · Cargador de YAML de producción: SnakeYAML declarado y el validador del esquema en `compile`

- **Estado:** Propuesto
- **Fecha:** 2026-11-30
- **Decisores:** responsable del proyecto, que aprobó la decisión en la H1 de la feature 008 (decisión 3, 2026-11-16) y su detalle en la H2 (H2‑11, 2026-11-17); la acepta en la H3 del PR que agrega este ADR (equipo de una persona, `AGENTS.md` §4.3)
- **Documentos relacionados:** `spec/features/008-configuracion-jurisdiccion/spec.md` (decisión 3; criterios 008-07, 008-08 y 008-30); `spec/features/008-configuracion-jurisdiccion/plan.md` (H2‑9, H2‑11, B1 y B2); `docs/arquitectura/00` §5 (*stack*); `docs/arquitectura/02` §7 (fila «YAML»); ADR 0032 y 0034; `AGENTS.md` §4.5

## Contexto

La opción 1.5.9 (feature 008) lee en producción el YAML de configuración de jurisdicción que carga el usuario, y lo valida contra el esquema de su versión (CJ01). Hasta ahora las dos cosas solo existían en las pruebas del backend (feature 004):

- el cargador seguro `SafeYamlLoader` (en `src/test`), que lee con `org.yaml:snakeyaml` los eventos del YAML y rechaza alias, etiquetas, claves repetidas, caracteres de control y escalares ambiguos antes de construir nada, con los motivos de los casos comunes (ADR 0034);
- el validador `com.networknt:json-schema-validator` 3.0.9, en `test`, con `jackson-dataformat-yaml` excluido.

El ADR 0032 decidió que el validador pasaría a `compile` con la 1.5.9, y que `snakeyaml` **no se declara**: llega en `compile` con `spring-boot-starter`, y declararlo en `test` lo sacaría del empaquetado. La decisión 3 de la H1 de la 008 pide además declarar de forma explícita la biblioteca de lectura del cargador, sin Jackson YAML, porque con Jackson YAML Spring aceptaría `application/yaml` sin las reglas de carga segura (008-08). Ese punto cambia lo que dice el ADR 0032, y por eso hace falta este ADR.

El `docs/arquitectura/00` §5 nombraba «Jackson YAML (carga segura)» como biblioteca de la configuración de jurisdicción, antes de que la feature 004 eligiera SnakeYAML para las pruebas.

## Opciones consideradas

1. **Jackson YAML (`jackson-dataformat-yaml`)** (decisión 3, alternativa descartada). Haría que Spring registrara un convertidor de `application/yaml` que lee YAML sin las reglas de carga segura, y su lectura de escalares es otra que la de los casos comunes.
2. **SnakeYAML sin declararlo, como hoy.** El código de producción dependería de una biblioteca que llega por un *starter*: si Spring Boot dejara de traerla, el cargador dejaría de compilar sin que nadie lo hubiera decidido.
3. **SnakeYAML declarado en `compile`, con la versión que gestiona Spring Boot**, y el validador del esquema en `compile` con `jackson-dataformat-yaml` excluido.

## Decisión

Opción 3. **No es una dependencia nueva:** las dos bibliotecas ya están en el árbol del backend; cambia cómo se declaran.

- **`org.yaml:snakeyaml`** se **declara** en `backend/pom.xml` en `compile`, **sin versión** (la gestiona Spring Boot). Reemplaza en parte al ADR 0032, que decía que no se declaraba.
- **`com.networknt:json-schema-validator` 3.0.9** pasa de `test` a `compile`, como ya preveía el ADR 0032, y conserva la **exclusión de `jackson-dataformat-yaml`** que hoy tiene el `pom.xml`: los esquemas son JSON, y sin esa biblioteca en el *classpath* Spring no registra ningún convertidor de YAML. Reemplaza también en parte al ADR 0032 en este punto: el 0032 decía que el validador traía `jackson-dataformat-yaml` (con `snakeyaml-engine`), y ni esa biblioteca ni `snakeyaml-engine` quedan en el artefacto de producción.
- **Ningún convertidor de YAML** en la API, y ningún punto de la API acepta `application/yaml`, `application/x-yaml` ni `application/*+yaml` (008-08; H2‑9: la carga es el cuerpo crudo `application/octet-stream`). Los convertidores por omisión de Spring que aceptan `*/*` (bytes, texto, `Resource`) no interpretan YAML, así que la prueba no mira solo los tipos que declaran. Comprueba:
  - que ningún convertidor del contexto interpreta YAML (por su clase o su lector);
  - que no están en el *classpath* `YAMLMapper` ni `YAMLFactory`, ni de Jackson 3 (`tools.jackson`) ni de Jackson 2 (`com.fasterxml.jackson`);
  - que la carga con `Content-Type: application/yaml` da 415.
- **Un solo cargador.** `SafeYamlLoader` pasa a producción (`jurisdiction/infrastructure`) con las mismas reglas de carga; su entrada pasa a ser los bytes recibidos (hoy recibe una ruta o un texto) y devuelve el árbol o el motivo de los casos comunes. Lo usan también las pruebas del esquema y de los casos comunes (ADR 0034, «Casos de carga»): el backend no tiene otro cargador de YAML (008-08). Su límite de `TAMANO` es el de los casos comunes (1 MiB, regla (1) de los `*.casos.json`; 004‑10), el mismo `MAX_FILE_BYTES` del motor de ingesta (ADR 0038), y no es configurable.
- **Fuera del cargador no se interpreta YAML** en la API: ni Spring, ni el validador, ni otro código. Los números se leen exactos, sin pasar por `double` (008-30; ADR 0016).
- Lo demás del ADR 0032 no cambia: el validador de la raíz, el subconjunto portable de JSON Schema y de YAML, las versiones del esquema y su publicación.

## Consecuencias

- **Positivas:**
  - la biblioteca de la que depende el código de producción está declarada y la revisa quien cambie el `pom.xml`;
  - Spring no puede aceptar YAML por un camino que no sea el cargador seguro;
  - las pruebas y la producción usan el mismo cargador, así que los casos comunes prueban lo que corre en producción.
- **Negativas o costos:**
  - la versión de SnakeYAML sigue la de Spring Boot: un salto de Spring Boot puede cambiarla, y lo detectan las pruebas de los casos comunes;
  - SnakeYAML lee YAML 1.1, y el ADR 0032 ya acota las diferencias con el subconjunto portable;
  - el validador del esquema va en el artefacto de producción, con su dependencia `com.ethlo.time:itu`.
- **Qué cambia en el repositorio:**
  - la tabla del doc. 00 §6, con la fila 0039;
  - **al aceptar este ADR (T10):** la fila 0032 del doc. 00 §6 y el estado del ADR 0032 pasan a «Aceptado (2026-11-08); reemplazado en parte por el ADR 0039 (`snakeyaml` se declara; sin `jackson-dataformat-yaml`)», la única edición de un ADR aceptado que permite la *skill* `liv-adr`. Mientras este ADR esté en «Propuesto» no se tocan;
  - el doc. 00 §5: la biblioteca de la configuración de jurisdicción pasa de «Jackson YAML» a SnakeYAML con el cargador seguro;
  - en el *backend* (feature 008): `backend/pom.xml`, el cargador en `jurisdiction/infrastructure` y la prueba de los convertidores.
