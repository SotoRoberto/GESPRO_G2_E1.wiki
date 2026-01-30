# Gestor de Tareas

Este proyecto se desarrolló como una práctica académica enfocada en la aplicación de la metodología Scrum, utilizando GitHub Projects y un tablero Kanban para la gestión del trabajo en equipo. Consiste en una aplicación web para la gestión de tareas mediante un tablero tipo Kanban (TODO, IN_PROGRESS, DONE). Se empleó GPT para la realización del código.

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
