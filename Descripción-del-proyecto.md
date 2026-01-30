# Descripción del proyecto

El Gestor de Tareas es una aplicación web sencilla desarrollada con fines académicos, cuyo objetivo principal es aplicar la metodología Scrum y la gestión del trabajo mediante un tablero Kanban en GitHub.

El sistema implementa un flujo de trabajo basado en estados:
- TODO: tareas pendientes
- IN_PROGRESS: tareas en desarrollo
- DONE: tareas finalizadas

Se aplican reglas de negocio como:
- Un máximo de 5 tareas en estado IN_PROGRESS
- Validación de datos tanto en frontend como backend
- Registro de tiempo estimado y tiempo real

# Arquitectura del sistema

El sistema sigue una arquitectura cliente-servidor.

## Backend
- Implementado en FastAPI
- Expone una API REST
- Valida datos con Pydantic
- Persiste información en un archivo JSON

## Frontend
- Implementado con HTML, CSS y JavaScript
- Consume la API mediante Fetch
- Renderiza un tablero Kanban dinámico


## Comunicación

El frontend se comunica con el backend a través de peticiones HTTP:
- GET
- POST
- PATCH

La comunicación se realiza en formato JSON.
