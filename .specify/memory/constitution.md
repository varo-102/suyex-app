<!--
Sync Impact Report
==================
- Version change: unratified template -> 1.0.0 (initial ratification)
- Modified principles:
  - [PRINCIPLE_1_NAME] -> I. Arquitectura de Monolito Modular con Núcleo Independiente del Canal
  - [PRINCIPLE_2_NAME] -> II. Estándares de Java 21 y Spring Boot 4.x
  - [PRINCIPLE_3_NAME] -> III. Contratos API-First para Compatibilidad con Android
  - [PRINCIPLE_4_NAME] -> IV. Persistencia con PostgreSQL, Spring Data JPA y Flyway
  - [PRINCIPLE_5_NAME] -> V. Seguridad Stateless Multicanal y Protección de Datos Personales (PII)
- Added sections:
  - VI. Estrategia de Pruebas Equilibrada (under Principios Fundamentales)
  - VII. Observabilidad, Convenciones de Código e Idioma (under Principios Fundamentales)
  - Restricciones Técnicas y Stack Oficial
  - Flujo de Desarrollo y Puertas de Calidad
  - Gobernanza (populated from template)
- Removed sections: None
- Follow-up TODOs: None (all placeholders resolved; remove this HTML comment before committing)
-->

# Suyex — Constitución del Proyecto

Esta constitución define los principios arquitectónicos, técnicos, de seguridad, pruebas y gobernanza obligatorios para **Suyex**, una aplicación web y API REST orientada a la gestión de clientes en el sector asegurador, desarrollada con Java 21, Spring Boot 4.x, Thymeleaf/HTMX, PostgreSQL y Maven por un desarrollador individual con apoyo de IA, y preparada para integrar una aplicación móvil Android en una fase posterior.

Todas las reglas aquí establecidas aplican de forma transversal a todas las funcionalidades del sistema.

## Principios Fundamentales

### I. Arquitectura de Monolito Modular con Núcleo Independiente del Canal

- La aplicación DEBE estructurarse como un monolito modular empaquetado por dominio o módulo de negocio, evitando microservicios prematuros y abstracciones innecesarias (principio YAGNI).
- Toda la lógica de negocio y las reglas de dominio DEBEN residir exclusivamente en la capa de aplicación y dominio, sin depender de detalles de presentación ni de transporte HTTP.
- Los controladores Web (Thymeleaf/HTMX) y los controladores REST (`/api/**` para Android y clientes externos) DEBEN actuar únicamente como adaptadores delgados que delegan a los mismos servicios de aplicación. NO DEBE duplicarse lógica de negocio entre controladores ni dentro de plantillas HTML.
- La interfaz web DEBE renderizarse en el servidor con Thymeleaf y enriquecerse progresivamente con fragmentos HTMX, evitando incorporar frameworks SPA pesados o duplicar estado de negocio en el cliente.

**Justificación**: Un núcleo independiente del canal mantiene baja la complejidad operativa para un desarrollador individual y garantiza consistencia de reglas de negocio entre la aplicación web y la futura aplicación Android.

### II. Estándares de Java 21 y Spring Boot 4.x

- El código DEBE escribirse en Java 21 LTS sobre Spring Boot 4.x, utilizando Maven Wrapper (`./mvnw`) para garantizar compilaciones reproducibles en cualquier entorno.
- Se DEBEN usar `record` de Java para DTOs, comandos, consultas, respuestas de API y clases `@ConfigurationProperties`. Se DEBE preferir modelado explícito con tipos `sealed` y pattern matching cuando aporten claridad y seguridad de tipos.
- NO DEBE utilizarse Lombok. La inyección de dependencias DEBE realizarse exclusivamente por constructor (queda prohibido `@Autowired` en campos).
- Los Virtual Threads de Java 21 DEBEN habilitarse (`spring.threads.virtual.enabled=true`); el código NO DEBE usar bloques `synchronized` alrededor de operaciones de entrada/salida que bloqueen hilos portadores (DEBE usarse `ReentrantLock` cuando se requiera sincronización).
- Los paquetes públicos y contratos de servicio DEBEN adoptar nulabilidad explícita con anotaciones JSpecify (`@NullMarked` / `@Nullable`) en alineación con Spring Framework 7 y Spring Boot 4.

**Justificación**: Aprovechar de forma idiomática las capacidades nativas de Java 21 y Spring Boot 4 elimina dependencias de generación de código innecesarias, mejora la seguridad ante nulos y prepara la concurrencia para cargas de E/S modernas.

### III. Contratos API-First para Compatibilidad con Android

- Todos los endpoints REST DEBEN versionarse explícitamente (por ejemplo, `/api/v1/...` o mediante el versionado nativo de Spring Boot 4) y mantener compatibilidad hacia atrás dentro de una misma versión mayor.
- Toda la API REST DEBE documentarse y mantenerse sincronizada mediante una especificación OpenAPI 3.1 versionada en el repositorio.
- Todos los errores de la API REST DEBEN responder usando el estándar RFC 9457 (`ProblemDetail`), con códigos HTTP semánticos, mensajes seguros y sin exponer trazas de pila (stack traces) ni detalles internos del sistema.
- Todas las entradas externas (formularios web, fragmentos HTMX y payloads JSON) DEBEN validarse en el borde usando Jakarta Bean Validation (`@Valid`) antes de invocar la lógica de negocio.

**Justificación**: Contratos estables, versionados y documentados en OpenAPI permiten desarrollar y evolucionar clientes Android desacoplados sin romper integraciones existentes.

### IV. Persistencia con PostgreSQL, Spring Data JPA y Flyway

- PostgreSQL es la única base de datos relacional del sistema. Toda evolución de esquema DEBE ejecutarse mediante migraciones versionadas e inmutables de Flyway (`V{n}__{descripcion}.sql`).
- `spring.jpa.hibernate.ddl-auto` DEBE configurarse en `validate` en todos los entornos ejecutables; queda prohibido usar `update` o `create` fuera de pruebas descartables.
- `spring.jpa.open-in-view` DEBE establecerse en `false` para evitar consultas implícitas (N+1) durante el renderizado de vistas o la serialización JSON.
- Las entidades JPA (`@Entity`) NO DEBEN exponerse directamente como parámetros de entrada, respuestas JSON ni modelos de plantillas Thymeleaf; siempre DEBEN mapearse explícitamente a DTOs (`record`).
- Los límites transaccionales (`@Transactional`) DEBEN definirse en la capa de servicios de aplicación, usando `readOnly = true` por defecto en operaciones de lectura.
- Las entidades expuestas externamente DEBEN usar identificadores opacos (`UUID`) en rutas y contratos públicos, evitando exponer IDs secuenciales internos de base de datos.

**Justificación**: El control estricto de migraciones, fronteras transaccionales y modelos expuestos previene fugas de esquema, problemas de rendimiento ocultos y enumeración de registros sensibles.

### V. Seguridad Stateless Multicanal y Protección de Datos Personales (PII)

- La seguridad DEBE seguir un enfoque de denegación por defecto (`anyRequest().authenticated()`), declarando explícitamente solo las rutas públicas estrictamente necesarias.
- La autenticación DEBE diseñarse con tokens stateless (JWT / OAuth2) preparada para múltiples clientes, utilizando cadenas `SecurityFilterChain` separadas y ordenadas:
  1. Rutas `/api/**`: completamente stateless con tokens en la cabecera `Authorization: Bearer` y sin sesiones HTTP.
  2. Rutas Web (`/**`): consumo seguro del token mediante cookies `HttpOnly`, `Secure` y `SameSite`, manteniendo la protección CSRF activa y compatible con las cabeceras de HTMX.
- La autorización y la verificación de propiedad de los datos DEBEN aplicarse en la capa de servicio; nunca DEBEN depender únicamente de ocultar elementos en la interfaz de usuario.
- Los datos personales identificables (PII) de clientes, credenciales y tokens NO DEBEN escribirse jamás en logs, mensajes de error ni URLs (query params).
- Ningún secreto, contraseña o clave de firma DEBE almacenarse en el código fuente; toda configuración sensible DEBE inyectarse mediante variables de entorno y validarse al arranque.

**Justificación**: El sector asegurador maneja datos personales altamente sensibles; aislar cadenas de seguridad por canal y blindar la autorización en el dominio protege tanto la web como los clientes móviles.

### VI. Estrategia de Pruebas Equilibrada

- Toda lógica de negocio y reglas de dominio DEBEN contar con pruebas unitarias rápidas (JUnit 5, AssertJ y Mockito) sin levantar el contexto de Spring.
- Las integraciones críticas (migraciones Flyway, consultas JPA, reglas de seguridad y contratos de controladores Web y REST) DEBEN verificarse mediante pruebas de integración usando Testcontainers con PostgreSQL real (`@ServiceConnection`).
- NO DEBEN usarse bases de datos en memoria (como H2) para sustituir a PostgreSQL en pruebas de integración.
- Ninguna funcionalidad se considera terminada si rompe pruebas existentes o carece de pruebas para sus flujos principales y casos de error críticos.

**Justificación**: Combinar pruebas unitarias rápidas con pruebas de integración contra PostgreSQL real ofrece alta confianza técnica sin degradar la velocidad de iteración.

### VII. Observabilidad, Convenciones de Código e Idioma

- Los logs DEBEN ser estructurados, con niveles adecuados y sin ruido innecesario; los endpoints de salud (`Spring Boot Actuator`) DEBEN exponerse de forma controlada para monitoreo.
- El código fuente (paquetes, clases, métodos, tablas, columnas, rutas API y especificación OpenAPI) DEBE escribirse en inglés para mantener coherencia con el ecosistema Spring/Java.
- Los textos visibles para el usuario final y mensajes de validación DEBEN estar en español y externalizados en archivos de mensajes (`messages.properties`) para facilitar su mantenimiento.
- El historial de cambios DEBE seguir Conventional Commits (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`) con cambios pequeños y enfocados.

**Justificación**: Separar el idioma técnico del idioma de usuario mantiene el código idiomático y el producto claro y mantenible.

## Restricciones Técnicas y Stack Oficial

- **Lenguaje y Runtime**: Java 21 LTS con Virtual Threads habilitados (`spring.threads.virtual.enabled=true`).
- **Framework**: Spring Boot 4.x (Spring Framework 7, JSpecify `@NullMarked` / `@Nullable`).
- **Construcción**: Maven mediante Maven Wrapper (`./mvnw`). Prohibido Lombok.
- **Capa Web**: Thymeleaf (SSR) + HTMX (interactividad progresiva sin SPA).
- **Capa API**: REST versionado (`/api/v1/...`), documentado en OpenAPI 3.1, errores en RFC 9457 (`ProblemDetail`) y validación con Jakarta Bean Validation (`@Valid`).
- **Persistencia**: PostgreSQL + Spring Data JPA (`ddl-auto=validate`, `open-in-view=false`) + Flyway (`V{n}__{descripcion}.sql`) + `UUID` en contratos públicos.
- **Seguridad**: Spring Security con `SecurityFilterChain` separadas para `/api/**` (Bearer stateless) y `/**` (cookies `HttpOnly`/`Secure`/`SameSite` + CSRF compatible con HTMX), secretos por variables de entorno.
- **Pruebas**: JUnit 5, AssertJ, Mockito y Testcontainers con PostgreSQL real (`@ServiceConnection`). Prohibido H2.

## Flujo de Desarrollo y Puertas de Calidad

- Antes de implementar cualquier funcionalidad, el plan técnico generado con `/speckit-plan` DEBE pasar una verificación explícita de cumplimiento constitucional (*Constitution Check*).
- Ningún cambio DEBE integrarse si falla la compilación con `./mvnw`, si rompe pruebas unitarias o de integración existentes, o si omite pruebas para los flujos principales y casos de error críticos de la funcionalidad.
- Toda modificación a endpoints REST DEBE actualizar simultáneamente la especificación OpenAPI 3.1 versionada en el repositorio.
- Todo commit DEBE seguir el formato Conventional Commits (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`) manteniendo cambios atómicos y revisables.

## Gobernanza

- Esta constitución prevalece sobre cualquier especificación, plan técnico, lista de tareas o decisión de implementación generada posteriormente.
- Cada ejecución de `/speckit-plan` DEBE incluir una verificación explícita de cumplimiento constitucional (*Constitution Check*) antes de escribir código.
- Cualquier excepción técnica temporal a un principio de esta constitución DEBE justificarse por escrito en el plan correspondiente, indicando su alcance, motivo y condición de retiro.
- Cualquier cambio permanente a estas reglas requiere enmendar este documento actualizando la fecha de última enmienda e incrementando su versión según Versionado Semántico (`MAJOR.MINOR.PATCH`):
  - **MAJOR**: Eliminación o redefinición incompatible hacia atrás de principios o reglas de gobernanza.
  - **MINOR**: Incorporación de nuevos principios, secciones o expansión material de reglas obligatorias.
  - **PATCH**: Aclaraciones, correcciones de redacción o refinamientos no semánticos.

**Version**: 1.0.0 | **Ratified**: 2026-12-12 | **Last Amended**: 2026-12-12
