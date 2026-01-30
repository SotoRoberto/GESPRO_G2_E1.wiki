# API REST

## GET /tasks
Devuelve la lista completa de tareas.

## POST /tasks
Crea una nueva tarea.

Campos:
- title (obligatorio)
- description (opcional)
- estimated_time (opcional)
- status (opcional)

## PATCH /tasks/{id}
Actualiza una tarea existente.

Permite:
- Cambiar estado
- Agregar comentarios
- Registrar tiempo real
