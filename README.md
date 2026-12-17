# Flask TODO App

A small, beginner-friendly task manager built with Python, Flask, TinyDB, and a single Jinja template. The app lets you add tasks, edit their titles, mark them complete, and delete them. Tasks are stored locally in `db.json`, so they are available again after the server restarts.

## Features

- Add and view tasks from the home page.
- Edit a task title using the edit popup.
- Mark an unfinished task complete. Completed tasks are shown with a strike-through and a green background.
- Delete a task.
- Persist task records in a local TinyDB JSON file.
- Display the current date and time in the browser.

## Project layout

```text
.
├── app.py                 # Flask application and task routes
├── db.json                # TinyDB data file (created if it does not exist)
├── requirements.txt       # Python dependencies
├── templates/
│   └── index.html         # Page markup, styling, and browser-side JavaScript
└── screenshot/            # Screenshots used in this README
```

## Requirements

- Python 3
- `pip` (usually installed with Python)

The versions in `requirements.txt` are pinned. Flask serves the application, TinyDB stores tasks, and the other listed packages are Flask dependencies or included environment dependencies.

## Setup

Open a terminal in the project directory and create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Install the project dependencies:

```bash
python -m pip install -r requirements.txt
```

## Run the web application

From the project directory, with the virtual environment active, run:

```bash
python app.py
```

Flask starts in debug mode and prints its local address in the terminal. Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in a browser. Stop the development server with `Ctrl+C`.

The app opens `db.json` relative to the current working directory. Run `python app.py` from the project directory to use the data file included with this project. If the file is absent, TinyDB creates it when the app first accesses the database.

## How the components work

### Flask application (`app.py`)

`app.py` creates the Flask app and a TinyDB connection to `db.json`. Each task is a record containing:

| Field | Purpose |
| --- | --- |
| `id` | Integer identifier used by task actions |
| `title` | Task text displayed and edited in the page |
| `complete` | Boolean indicating whether the task is complete |

The routes implement the task operations:

| Route | Method | Behavior |
| --- | --- | --- |
| `/` | `GET` | Reads all task records and renders `templates/index.html` with `todo_list`. |
| `/add` | `POST` | Reads the submitted `title`, creates a task with a random integer ID and `complete: false`, then redirects to `/`. |
| `/update` | `POST` | Reads the task ID and new title from the edit form, updates the matching record, then redirects to `/`. |
| `/complete/<todo_id>` | `GET` | Sets the matching task's `complete` field to `true`, then redirects to `/`. |
| `/delete/<todo_id>` | `GET` | Removes the matching task, then redirects to `/`. |

The add and update forms use POST requests; complete and delete are links that make GET requests. After each operation, the browser returns to the task list.

### TinyDB data (`db.json`)

TinyDB stores the task records as JSON on disk. This keeps the project self-contained and avoids requiring a separate database server. The checked-in file contains example task data. Back up the file if you want to preserve tasks independently of the project.

### Page template (`templates/index.html`)

Flask renders the Jinja template and loops over `todo_list` to display each task. Incomplete tasks have a check action, an edit action, and a delete action. Completed tasks display with strike-through styling and keep the edit and delete actions. The template includes its CSS and JavaScript directly in the page; W3.CSS and Font Awesome are loaded from external CDNs for layout and icons.

The edit popup fills in the selected task's title and ID in a form. Submitting it sends those values to `/update`. JavaScript also updates the displayed date and time once per second.

## Using the app

1. Enter a task in the “Add Your Task Here” field and submit with the **+** button.
2. Select the check icon on an incomplete task to mark it complete.
3. Select the pencil icon to change a title, then submit the popup form.
4. Select the trash icon to remove a task.

## Notes

- This is a simple local learning project, not a production deployment configuration. `app.py` enables Flask debug mode for development.
- Task IDs are generated with a random number between 0 and 1000. For larger or multi-user use, IDs should be generated without collisions and requests should include appropriate validation and protection.
- The app currently accepts task titles as submitted, and the complete action only sets completion to `true`; there is no action to mark a task incomplete again.
- The template fetches W3.CSS and Font Awesome from the internet, so those styles and icons may not load when offline.

## Screenshot

![TODO app home page](screenshot/Home.png)

