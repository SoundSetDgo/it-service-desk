# Especificación funcional

## Alcance

API local de incidencias para registrar, consultar y resolver tickets. La interfaz principal será Swagger en `/docs`. No existe autenticación ni interfaz HTML adicional.

## Modelo de datos

Un ticket contiene:

- `id`: identificador único.
- `title`: texto de 1 a 120 caracteres.
- `description`: texto de 1 a 1000 caracteres.
- `priority`: `low`, `medium` o `high`.
- `status`: `open`, `in_progress` o `resolved`.

Los datos se persisten en SQLite mediante consultas parametrizadas. Los datos de demostración no deben incluir PII ni secretos.

## US-01 — Registrar una incidencia

`POST /tickets`

- Entrada: `title`, `description` y `priority`.
- `title` debe tener entre 1 y 120 caracteres después de eliminar espacios externos y no puede contener solo espacios.
- `description` debe tener entre 1 y 1000 caracteres.
- `priority` debe ser `low`, `medium` o `high`.
- La creación establece el estado inicial `open`.
- Respuesta exitosa: `201` con el ticket creado, incluyendo `id` y `status`.
- Entradas inválidas: `422`.

### Criterios verificables

- Dado un payload válido, cuando se crea el ticket, entonces responde `201`, incluye un `id` único y devuelve `status: "open"`.
- Dado un `title` vacío o formado solo por espacios, cuando se crea el ticket, entonces responde `422`.
- Dado un `title` de 121 caracteres, cuando se crea el ticket, entonces responde `422`.
- Dada una `description` vacía o de más de 1000 caracteres, cuando se crea el ticket, entonces responde `422`.
- Dada una prioridad fuera de `low`, `medium` y `high`, cuando se crea el ticket, entonces responde `422`.

## US-02 — Consultar incidencias

`GET /tickets`

- Devuelve la lista de tickets existentes.
- La respuesta exitosa es `200`.

`GET /tickets/{id}`

- Devuelve el ticket cuyo `id` coincida.
- Cuando no exista: `404`.

### Criterios verificables

- Cuando se consulta `GET /tickets` con tickets existentes, entonces responde `200` y devuelve esos registros.
- Cuando se consulta `GET /tickets` sin tickets existentes, entonces responde `200` y devuelve una lista vacía.
- Dado un `id` existente, cuando se consulta `GET /tickets/{id}`, entonces responde `200` y devuelve el ticket correspondiente.
- Dado un `id` inexistente, cuando se consulta `GET /tickets/{id}`, entonces responde `404`.

## US-03 — Cambiar el estado de una incidencia

`PATCH /tickets/{id}/status`

- Entrada: `status`.
- `status` debe ser `open`, `in_progress` o `resolved`.
- Actualiza el estado del ticket existente.
- Devuelve el registro actualizado.
- Cuando no exista el ticket: `404`.
- Toda transición válida debe registrarse en una tabla de auditoría.
- Un cambio válido incluye el ticket, el estado anterior, el estado nuevo y el momento de la transición.

### Criterios verificables

- Dado un ticket existente y un estado válido, cuando se solicita el cambio, entonces responde `200` con el ticket actualizado.
- Dada una transición válida, cuando se actualiza el estado, entonces se conserva una entrada de auditoría con ticket, estado anterior, estado nuevo y fecha/hora.
- Dado un `status` fuera de `open`, `in_progress` y `resolved`, cuando se solicita el cambio, entonces responde `422`.
- Dado un `id` inexistente y un estado válido, cuando se solicita el cambio, entonces responde `404`.

## Reglas generales

- Las entradas inválidas deben responder `422`; los recursos inexistentes deben responder `404`.
- Los errores no deben exponer trazas internas.
- No se requiere autenticación, por tratarse de una demostración local.
- El servicio no debe publicar puertos fuera del entorno privado.
- No almacenar PII ni secretos.
- `/docs` debe mostrar las operaciones disponibles.

## Seguridad aplicable — SEC-01

- Validar todas las entradas antes de procesarlas.
- Usar SQLite con consultas parametrizadas.
- Mantener la auditoría de cambios de estado.
- No publicar datos sensibles ni errores internos.

Estado: aprobada para el laboratorio