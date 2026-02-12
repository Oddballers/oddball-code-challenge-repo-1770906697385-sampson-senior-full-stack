# oddball-code-challenge-repo-1770906697385-sampson-senior-full-stack

# Coding Challenge

## Problem Description
Bryce, this challenge is designed for a senior full stack position, and it aims to test your capabilities at a senior level. You will be tasked with creating a small application that provides a simple API and a front-end interface for managing tasks. 

## Requirements
- Develop a RESTful API to manage tasks (CRUD operations).
- Create a simple front-end application using React to interact with the API.
- Implement validation for task creation and updates.
- Use a JSON file to simulate a database for storing tasks.
- Ensure the application is styled with basic CSS for usability.

## Technical Specifications  
- A back-end implemented in Node.js with Express.
- Front-end using React.
- The application should handle errors gracefully.
- Ensure the application is well-structured and maintainable.

## Starter Files

### File 1: server.js
```javascript
const express = require('express');
const bodyParser = require('body-parser');
const fs = require('fs');
const app = express();
const PORT = 3000;

app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: true }));

let tasks = [];

// Load tasks from tasks.json
fs.readFile('tasks.json', (err, data) => {
    if (err) throw err;
    tasks = JSON.parse(data);
});

// Get all tasks
app.get('/api/tasks', (req, res) => {
    res.status(200).json(tasks);
});

// Create a new task
app.post('/api/tasks', (req, res) => {
    const task = req.body;
    tasks.push(task);
    res.status(201).send(task);
});

// Update a task
app.put('/api/tasks/:id', (req, res) => {
    const { id } = req.params;
    const index = tasks.findIndex(t => t.id === id);
    if (index !== -1) {
        tasks[index] = req.body;
        res.status(200).send(tasks[index]);
    } else {
        res.status(404).send('Task not found');
    }
});

// Delete a task
app.delete('/api/tasks/:id', (req, res) => {
    const { id } = req.params;
    tasks = tasks.filter(t => t.id !== id);
    res.status(204).send();
});

// Save tasks to tasks.json
setInterval(() => {
    fs.writeFile('tasks.json', JSON.stringify(tasks), (err) => {
        if (err) throw err;
    });
}, 5000);

app.listen(PORT, () => {
    console.log(`Server running on http://localhost:${PORT}`);
});
```

### File 2: App.js  
```javascript
import React, { useState, useEffect } from 'react';
import './App.css';

function App() {
    const [tasks, setTasks] = useState([]);
    const [taskInput, setTaskInput] = useState('');

    useEffect(() => {
        fetch('/api/tasks')
            .then(response => response.json())
            .then(data => setTasks(data));
    }, []);

    const addTask = () => {
        const newTask = { id: Date.now().toString(), name: taskInput };
        fetch('/api/tasks', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(newTask)
        })
        .then(response => response.json())
        .then(data => {
            setTasks([...tasks, data]);
            setTaskInput('');
        });
    };

    return (
        <div className="App">
            <h1>Task Manager</h1>
            <input 
                type="text" 
                value={taskInput} 
                onChange={(e) => setTaskInput(e.target.value)} 
                placeholder="Add a new task" 
            />
            <button onClick={addTask}>Add Task</button>
            <ul>
                {tasks.map(task => (
                    <li key={task.id}>{task.name}</li>
                ))}
            </ul>
        </div>
    );
}

export default App;
```

### File 3: tasks.json
```json
[
    { "id": "1", "name": "Example Task 1" },
    { "id": "2", "name": "Example Task 2" }
]
```

## Sample Data
The `tasks.json` file already contains two example tasks as shown above.

## Evaluation Criteria
- Code quality and maintainability.
- Proper use of RESTful API principles.
- Functionality of the front-end application.
- Error handling and user experience.

## Submission Instructions
Please submit your completed challenge as a zip file containing the following:
- `server.js`
- `App.js`
- `tasks.json`
- Any additional files you created (e.g., CSS files).
Make sure to include instructions on how to run your application.