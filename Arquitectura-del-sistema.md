# Arquitectura del sistema

La arquitectura del sistema se diseñó de forma deliberadamente simple para facilitar el desarrollo iterativo durante sprints cortos.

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
