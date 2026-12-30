# StudyFlow — Smart Study Schedule Optimizer

StudyFlow is a C++20 academic planning application. It helps students organize subjects and tasks, prioritize coursework, generate study sessions around weekly availability, detect timetable conflicts, and attempt to reschedule missed sessions.

## Features

- Subject and task management through a browser interface.
- SQLite persistence for subject and task records.
- Rule-based task priority calculation.
- A custom Max Heap for priority ordering.
- Priority-based greedy schedule generation.
- Study-session conflict detection and availability validation.
- Rescheduling logic for eligible missed and unlocked sessions.
- Calendar display using FullCalendar.
- Dashboard visualizations using Chart.js.

> StudyFlow uses explicitly implemented scheduling rules and algorithms; it is not a machine-learning model and does not guarantee a globally optimal timetable. Some dashboard analytics currently use static demonstration values. Task completion/reopen state is currently stored in browser localStorage rather than SQLite.

## Technology Stack

- **Backend:** C++20, Crow
- **Database:** SQLite
- **JSON:** nlohmann/json and Crow JSON
- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Calendar:** FullCalendar
- **Charts:** Chart.js
- **Build:** CMake, vcpkg, MSVC

## Project Structure

```text
StudyFlow/
├── backend/
│   ├── include/       # Header files and class interfaces
│   └── src/           # C++ implementations and Crow API
├── frontend/
│   ├── css/           # Stylesheets
│   ├── js/            # Frontend application logic
│   └── index.html
├── .vscode/
├── CMakeLists.txt
└── vcpkg.json
```

## Prerequisites

- Windows with Visual Studio Build Tools / MSVC C++ compiler
- CMake 3.25 or newer
- vcpkg
- A modern web browser
- VS Code Live Server extension (or another static HTTP server) for the frontend

## Build the Backend

Install the vcpkg dependencies:

```powershell
vcpkg install
```

Configure CMake with your local vcpkg toolchain file (adjust the path to your installation):

```powershell
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE="C:/dev/vcpkg/scripts/buildsystems/vcpkg.cmake"
cmake --build build --config Debug
```

Run the backend from the project root:

```powershell
.\build\Debug\studyflow.exe
```

The Crow backend listens on port **18080**. Running from the project root allows the SQLite database file to be created in the expected working directory.

## Run the Frontend

Open `frontend/index.html` using VS Code Live Server. The frontend is configured to call:

```text
http://127.0.0.1:18080/api
```

The backend and frontend run separately. Live Server typically uses port 5500.

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Backend health check |
| GET | `/api/subjects` | List subjects |
| POST | `/api/subjects` | Create a subject |
| POST | `/api/subjects/{id}` | Update a subject |
| DELETE | `/api/subjects/{id}` | Delete a subject |
| GET | `/api/tasks` | List tasks |
| POST | `/api/tasks` | Create a task |
| POST | `/api/tasks/{id}` | Task action route used by the current frontend |
| GET | `/api/schedule` | Retrieve generated study sessions |

Check `backend/src/main.cpp` for the exact request-body fields and action values supported by the current implementation.

## Core DSA Concepts

- `vector` for dynamic collections of subjects, tasks and study sessions.
- Linear search and ID-based indexing in the managers.
- `unordered_map` for task-ID keyed deadline-day information.
- A custom Max Heap for retrieving the highest-priority task.
- Greedy allocation for schedule generation.
- Interval comparisons for conflict detection.
- Bounded candidate-slot search for rescheduling missed sessions.

## Team

- **Muhammad Burhan Khan** — 25108254
- **Syed Rabi Ahmed Rizvi** — 25108271

SZABIST Karachi · BS Artificial Intelligence · BS AI 3-D

## Repository Notes

Build outputs, compiler caches, dependency installations and local SQLite database files should not be committed. The repository `.gitignore` excludes these machine-specific artifacts.