# Django To-Do List

Aplicación simple de tareas con Django:

- Crear, editar y eliminar tareas
- Marcar tareas completas/incompletas
- Login/logout de usuarios
- Front básico con HTML/CSS

## Stack

Python 3.x | Django | HTML/CSS

## Ejecutar

```bash
git clone https://github.com/Ivanfndz5/django-todo-list.git
cd django-todo-list
python -m venv venv
source venv/bin/activate   # Linux/macOS
venv\Scripts\activate      # Windows
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
