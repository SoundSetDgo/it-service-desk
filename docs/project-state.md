# Estado
Objetivo: crear API de incidencias.
Completado: infraestructura, especificación aprobada, issues y resumen de experimentos A/B.
Issues:
- US-01 Alta: #6
- US-02 Consulta: #7
- US-03 Estado y auditoría: #8
Decisión US-01: POST /tickets; title trim de 1-120, description de 1-1000, priority low/medium/high y status open.
Validaciones US-01: 201 con id unico y open; 422 en entradas invalidas; SQLite parametrizado; sin PII ni trazas internas.
Pruebas acordadas: casos validos e invalidos, limites, unicidad, persistencia y privacidad de errores.
Pendiente: implementación y ejecución de pruebas.
Próximo paso: implementar US-01 (#6), validar con pruebas y actualizar el estado.

## Plan de traspasos

Las siguientes tareas están planificadas; no indican trabajo implementado, probado ni aprobado hasta que la evidencia correspondiente exista.

### US-01 - Registrar una incidencia (#6)

- **Planner:** comprobar el contrato de `POST /tickets`, los límites de `title` y `description`, los valores de `priority`, el estado inicial `open`, el formato de respuestas `201`/`422`, los datos de prueba seguros y las decisiones pendientes sobre `id`, almacenamiento de `title` y esquema SQLite.
- **Developer:** implementar validación de entrada, generación de `id` único, estado inicial `open`, persistencia SQLite con consultas parametrizadas y respuestas `201`/`422` sin trazas internas. Debe entregar el endpoint, esquema, cambios de persistencia y respuestas de ejemplo a QA.
- **QA:** comprobar payload válido, unicidad y persistencia del `id`, estado `open`, límites y formatos inválidos, título vacío o con espacios, respuesta `422`, ausencia de trazas internas y privacidad de datos.
- **Security:** revisar validación completa, consultas parametrizadas, ausencia de PII/secretos, datos de demostración seguros, errores sin trazas internas y exposición privada del servicio.
- **Aprobación humana:** aprobar antes de desarrollar el formato del `id`, si se almacena el `title` recortado, el esquema SQLite y la matriz de pruebas; aprobar al cierre cobertura, seguridad y actualización de estado.

### US-02 - Consultar incidencias (#7)

- **Planner:** comprobar `GET /tickets` y `GET /tickets/{id}`, respuestas `200`/`404`, casos con lista existente y vacía, formato del `id`, representación de errores y cualquier decisión pendiente sobre paginación, filtros u ordenación.
- **Developer:** implementar ambos endpoints y consultas SQLite parametrizadas. Debe devolver la lista o el ticket correspondiente con `200`, `404` para id inexistente y errores sin trazas internas. Debe entregar rutas, esquema de respuesta y evidencias de persistencia a QA.
- **QA:** comprobar lista con tickets, lista vacía, id existente, id inexistente, coherencia del modelo devuelto y ausencia de trazas internas.
- **Security:** revisar consultas parametrizadas, validación segura del parámetro `id`, formatos inválidos o maliciosos, ausencia de PII/secretos/trazas internas y exposición exclusivamente local.
- **Aprobación humana:** aprobar antes de desarrollar el formato del `id` y cualquier decisión sobre paginación, filtros u ordenación; aprobar al cierre los cuatro criterios verificables y la revisión Security.

### US-03 - Cambiar el estado de una incidencia (#8)

- **Planner:** comprobar `PATCH /tickets/{id}/status`, los estados válidos, las respuestas `200`/`404`/`422`, las reglas de transición, el comportamiento ante el mismo estado y el esquema de auditoría con ticket, estado anterior, estado nuevo y fecha/hora.
- **Developer:** implementar validación de entrada y existencia del ticket, actualización del estado, registro transaccional de auditoría y respuestas sin trazas internas. Debe entregar el endpoint, esquema de auditoría, evidencias de actualización y ejemplos de respuestas a QA.
- **QA:** comprobar actualización válida con `200`, entrada completa de auditoría, estado inválido con `422`, id inexistente con `404`, consistencia de persistencia y ausencia de trazas internas.
- **Security:** revisar validación de `id` y `status`, consultas parametrizadas, atomicidad de actualización y auditoría, integridad de la tabla de auditoría y ausencia de datos sensibles o trazas internas.
- **Aprobación humana:** aprobar antes de desarrollar todas las transiciones válidas, el tratamiento del mismo estado, el formato/zona horaria del timestamp y la atomicidad; aprobar al cierre integridad de auditoría, cobertura QA y revisión Security.

### Corrección de hallazgos de Security

- Developer corregirá fallos de implementación; Planner corregirá problemas de especificación o alcance.
- Después de cualquier corrección, QA repetirá los casos afectados y los adyacentes de la misma ruta o consulta.
- Security repetirá la revisión del vector encontrado y las comprobaciones relacionadas.
- La persona deberá aprobar nuevamente el traspaso antes de cerrar la historia corregida.

### Decisiones pendientes

- Framework/stack definitivo no confirmado.
- Formato y tipo del `id` no definidos.
- Falta confirmar si el `title` almacenado se conserva recortado.
- Falta aclarar si una `description` formada solo por espacios debe ser inválida.
- Paginación, filtros y ordenación no definidos para US-02.
- Reglas de transición y tratamiento del mismo estado no definidos para US-03.
- Formato/zona horaria del timestamp de auditoría pendiente.
- Esquema SQLite, ubicación de datos y formato definitivo de errores pendientes.
- Implementación y ejecución de pruebas pendientes.
