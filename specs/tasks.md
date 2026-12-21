# Tareas

## T-01 — Preparar el modelo de ticket

- Crear la representación persistente para `id`, `title`, `description`, `priority` y `status`.
- Asegurar que el estado inicial de un ticket nuevo sea `open`.
- Usar SQLite con consultas parametrizadas.

**Prueba:** crear un registro válido y comprobar que persiste con `status: "open"`.

**Dependencia:** ninguna.

## T-02 — Implementar US-01

- Exponer `POST /tickets`.
- Validar `title`, `description` y `priority`.
- Responder `201` con el ticket creado.
- Responder `422` ante entradas inválidas.

**Pruebas verificables:**

- Payload válido -> `201`, con `id` y `status: "open"`.
- `title` vacío o solo espacios -> `422`.
- `title` de más de 120 caracteres -> `422`.
- `description` fuera de 1 a 1000 caracteres -> `422`.
- Prioridad fuera del enum -> `422`.

**Dependencias:** T-01.

## T-03 — Implementar US-02

- Exponer `GET /tickets`.
- Exponer `GET /tickets/{id}`.
- Responder `404` para un identificador inexistente.

**Pruebas verificables:**

- Lista sin tickets -> `200` y lista vacía.
- Lista con tickets -> `200` y registros existentes.
- `id` existente -> `200` con el ticket esperado.
- `id` inexistente -> `404`.

**Dependencias:** T-01 y T-02.

## T-04 — Preparar la auditoría de estados

- Crear persistencia para transiciones de estado.
- Registrar ticket, estado anterior, estado nuevo y fecha/hora.
- Usar consultas parametrizadas.

**Prueba:** una transición válida genera exactamente una entrada asociada al ticket.

**Dependencia:** T-01.

## T-05 — Implementar US-03

- Exponer `PATCH /tickets/{id}/status`.
- Validar `status` contra `open`, `in_progress` y `resolved`.
- Actualizar el ticket existente y registrar la transición.
- Responder `404` para ticket inexistente.
- Responder `422` para estado inválido.

**Pruebas verificables:**

- Ticket existente y estado válido -> `200` con el estado actualizado.
- Transición válida -> entrada de auditoría completa.
- Estado inválido -> `422` y sin cambios persistidos.
- `id` inexistente -> `404`.

**Dependencias:** T-01, T-03 y T-04.

## T-06 — Verificar cumplimiento de SEC-01

- Comprobar validación de entradas.
- Comprobar consultas SQLite parametrizadas.
- Comprobar que no se almacena PII ni secretos.
- Comprobar que las respuestas no exponen trazas.
- Comprobar que el servicio solo se ejecuta con puerto privado.

**Prueba:** ejecutar las comprobaciones negativas y de seguridad con datos de demostración.

**Dependencia:** T-02, T-03 y T-05.

## T-07 — Verificar Swagger y contrato HTTP

- Comprobar que `/docs` documenta las rutas US-01 a US-03.
- Comprobar que las respuestas usan los estados HTTP especificados.
- Ejecutar los casos positivos y negativos documentados.

**Prueba:** todos los criterios de `specs/spec.md` pasan.

**Dependencias:** T-02, T-03 y T-05.
