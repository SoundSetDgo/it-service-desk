# Plan

## Objetivo

Entregar las especificaciones verificables de una API local para gestionar incidencias, sin implementar código en esta etapa.

## Historias

1. **US-01:** alta de tickets.
2. **US-02:** consulta de tickets.
3. **US-03:** cambio de estado y auditoría.

## Dependencias

- La infraestructura base ya está disponible.
- US-02 depende del modelo y persistencia definidos por US-01.
- US-03 depende de la existencia y persistencia de tickets.
- Todas las historias deben respetar SEC-01.

## Decisiones

- SQLite será el almacenamiento local.
- Las consultas de base de datos deben ser parametrizadas.
- Los estados válidos son los definidos en la especificación.
- La API no tendrá autenticación y solo debe usarse con puerto privado.
- Swagger `/docs` será la interfaz de demostración.
- Las respuestas no incluirán trazas internas.

## Estrategia de implementación

1. Definir el modelo persistente y las estructuras de entrada/salida.
2. Implementar US-01 y validar sus casos positivos y negativos.
3. Implementar US-02 reutilizando el modelo creado.
4. Implementar US-03 con actualización de estado y registro de auditoría.
5. Verificar los criterios de aceptación y la política SEC-01.

## Estrategia de prueba

- Usar una base SQLite temporal para las pruebas.
- Cubrir casos positivos y negativos de cada historia.
- Verificar estados HTTP, forma mínima de las respuestas y persistencia.
- Verificar que entradas inválidas no alteren datos.
- Verificar que una transición válida produzca una entrada de auditoría.
- Confirmar ausencia de PII, secretos y trazas en respuestas.

## Criterios de finalización

- Las tres historias tienen criterios verificables en `specs/spec.md`.
- Las tareas se pueden ejecutar de forma independiente y ordenada.
- La implementación y las pruebas pueden demostrar el contrato HTTP.
- No quedan requisitos de infraestructura fuera del alcance local descrito.
