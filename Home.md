# Gestor de Tareas

Este proyecto es una aplicación web para la gestión de tareas mediante un tablero tipo Kanban (TODO, IN_PROGRESS, DONE).

El sistema permite:
- Crear tareas con título, descripción y tiempo estimado
- Mover tareas entre estados
- Registrar comentarios y tiempo real al finalizar una tarea
- Limitar el número de tareas en progreso

El proyecto está dividido en:
- Backend: API REST desarrollada con FastAPI
- Frontend: Interfaz web en HTML, CSS y JavaScript puro


## Tecnologías utilizadas

- Python 3
- FastAPI
- Pydantic
- HTML5
- CSS3
- JavaScript (Fetch API)


## Estructura general

- Backend: gestiona la lógica del sistema, validaciones y persistencia
- Frontend: consume la API y presenta el tablero interactivo
