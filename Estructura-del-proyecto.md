# Estructura del proyecto

El repositorio está organizado de forma modular, separando claramente el backend, el frontend y la documentación, con el objetivo de facilitar el desarrollo, la comprensión y el trabajo en equipo durante los sprints.

## Estructura general

```
/
├── backend/
│ ├── app.py
│ ├── requirements.txt
│ ├── task.json
│ ├── tasks.json
│ └── pycache/
├── frontend/
│ ├── index.html
│ ├── script.js
│ └── style.css
├── docs/
│ └── docs.doc
├── README.md
└── .gitignore
```


## Descripción de carpetas y archivos

### backend/
Contiene la lógica del servidor y la API REST desarrollada con FastAPI.

- `app.py`: Archivo principal del backend. Define los modelos de datos, los endpoints de la API, las reglas de negocio (como el límite de tareas en IN_PROGRESS) y la persistencia básica de las tareas.
- `requirements.txt`: Lista de dependencias necesarias para ejecutar el backend.
- `tasks.json`: Archivo utilizado para almacenar de forma persistente las tareas creadas.
- `task.json`: Archivo auxiliar relacionado con pruebas o estructura de datos.
- `__pycache__/`: Carpeta generada automáticamente por Python para archivos compilados.

### frontend/
Contiene la interfaz web del sistema.

- `index.html`: Estructura principal de la aplicación web.
- `script.js`: Lógica del frontend, comunicación con la API mediante Fetch y gestión del tablero Kanban.
- `style.css`: Estilos visuales de la aplicación.

### docs/
Carpeta destinada a la documentación adicional del proyecto.

- `docs.doc`: Documento complementario con información relacionada con el desarrollo del proyecto.

### Archivos raíz

- `README.md`: Documento principal con la descripción general del proyecto y las instrucciones de ejecución.
- `.gitignore`: Archivo de configuración para excluir archivos innecesarios del control de versiones.
