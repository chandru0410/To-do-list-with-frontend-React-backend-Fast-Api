# To-do-list-with-frontend-React-backend-Fast-Api
#*****NOTE - Add app.js in Frontend Folder src\App.js**

You want a small full-stack web app with:

Frontend → React

Backend → FastAPI

No other frameworks/libraries (just minimal setup)

Here’s a simple example: a To-Do List App (add & list tasks).

🖥 Backend (FastAPI) → main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

# allow React frontend to access backend
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# In-memory "database"
tasks = []

@app.get("/tasks")
def get_tasks():
    return tasks

@app.post("/tasks")
def add_task(task: dict):
    tasks.append(task)
    return {"message": "Task added", "task": task}


Run it:

uvicorn main:app --reload

🌐 Frontend (React) → App.js
import React, { useState, useEffect } from "react";

function App() {
  const [tasks, setTasks] = useState([]);
  const [task, setTask] = useState("");

  // Fetch tasks from backend
  useEffect(() => {
    fetch("http://localhost:8000/tasks")
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

  // Add new task
  const addTask = async () => {
    if (!task) return;
    const res = await fetch("http://localhost:8000/tasks", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ text: task }),
    });
    const data = await res.json();
    setTasks([...tasks, data.task]);
    setTask("");
  };

  return (
    <div style={{ padding: "20px" }}>
      <h2>Simple To-Do App</h2>
      <input
        type="text"
        value={task}
        onChange={e => setTask(e.target.value)}
        placeholder="Enter task"
      />
      <button onClick={addTask}>Add</button>

      <ul>
        {tasks.map((t, index) => (
          <li key={index}>{t.text}</li>
        ))}
      </ul>
    </div>
  );
}

export default App;


Run it:

npm start


✅ Now you have a minimal full-stack app:

Backend: FastAPI serving REST API

Frontend: React fetching & posting data

No extra DB (just in-memory list)

Do you want me to also make a README + project folder structure for this app so you can run it easily?

You said:
I need the steps from the staring i am using vs code cmd 
ChatGPT said:

Perfect 👍 Let’s go step by step from scratch in VS Code using Command Prompt.

We’ll create a simple full-stack app (React + FastAPI).

🔹 Step 1: Create Project Folders

Open Command Prompt and run:

mkdir todo-fullstack
cd todo-fullstack


Inside this folder we’ll keep backend and frontend separately.

mkdir backend frontend

🔹 Step 2: Setup Backend (FastAPI)

Go into backend:

cd backend


Create a virtual environment:

python -m venv venv


Activate it:

venv\Scripts\activate


Install FastAPI + Uvicorn:

pip install fastapi uvicorn


Create a file main.py:

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

# Allow frontend (React) to connect
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

tasks = []

@app.get("/tasks")
def get_tasks():
    return tasks

@app.post("/tasks")
def add_task(task: dict):
    tasks.append(task)
    return {"message": "Task added", "task": task}


Run the backend server:

uvicorn main:app --reload


✅ Your API is live at http://127.0.0.1:8000

Test in browser → http://127.0.0.1:8000/tasks (should return [])

🔹 Step 3: Setup Frontend (React)

Open a new terminal in VS Code (keep backend running in old one).

Go to frontend folder:

cd frontend


Create React app:

npx create-react-app .


(Wait, it will install everything.)

Open src/App.js and replace with:

import React, { useState, useEffect } from "react";

function App() {
  const [tasks, setTasks] = useState([]);
  const [task, setTask] = useState("");

  useEffect(() => {
    fetch("http://127.0.0.1:8000/tasks")
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

  const addTask = async () => {
    if (!task) return;
    const res = await fetch("http://127.0.0.1:8000/tasks", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ text: task }),
    });
    const data = await res.json();
    setTasks([...tasks, data.task]);
    setTask("");
  };

  return (
    <div style={{ padding: "20px" }}>
      <h2>Simple To-Do App</h2>
      <input
        type="text"
        value={task}
        onChange={e => setTask(e.target.value)}
        placeholder="Enter task"
      />
      <button onClick={addTask}>Add</button>

      <ul>
        {tasks.map((t, i) => (
          <li key={i}>{t.text}</li>
        ))}
      </ul>
    </div>
  );
}

export default App;


Run React:

npm start


✅ Your frontend opens at http://localhost:3000
It will connect to backend API and show tasks.

🔹 Step 4: Test

Type a task in input → click Add → it appears in the list.

Refresh → still works (but data resets when backend restarts because we didn’t use a database yet).


