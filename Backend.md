# Backend

El backend está desarrollado con FastAPI y se encarga de la lógica del negocio.

## Modelos de datos

Se utilizan modelos de Pydantic para validación automática:

- Task
- TaskCreate
- TaskUpdate

Los estados posibles de una tarea son:
- TODO
- IN_PROGRESS
- DONE

## Persistencia

Las tareas se almacenan en memoria y se guardan en un archivo `tasks.json` para mantener los datos entre ejecuciones.

## Reglas de negocio

- No se permiten títulos vacíos
- El tiempo estimado y real no puede ser negativo
- Máximo 5 tareas en estado IN_PROGRESS
