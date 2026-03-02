# Todo API

A simple RESTful API to manage todos using Node.js and Express.

---

## 🚀 Features

- **Create todo** (`POST /todos`) – requires `task` field
- **Read all todos** (`GET /todos`)
- **Read a single todo** (`GET /todos/:id`)
- **Read completed todos** (`GET /todos/completed`)
- **Read active (not completed) todos** (`GET /todos/active`)
- **Validation**: Ensures `task` is a non-empty string
- **Auto ID** generation for todos
- Returns proper **HTTP status codes** (`201`, `400`, `404`)

---

## 🛠️ Installation

1. Clone the repository:

```bash
git clone https://github.com/NafisatB/week3-crud-api.git
cd week3-crud-api


📦 Endpoints & Testing with Postman
1️⃣ Get all todos

Endpoint:

GET /todos

Postman Steps:

Open Postman → Click New → Request

Name it Get All Todos

Method: GET

URL: http://localhost:3000/todos

Click Send → You should see an array of todos.

2️⃣ Get single todo by ID

Endpoint:

GET /todos/:id

Postman Steps:

Open Postman → New Request

Name it Get Todo by ID

Method: GET

URL example: http://localhost:3000/todos/1

Click Send → You should see the todo with ID 1.

If ID does not exist → Response: 404 { "message": "Todo not found" }

3️⃣ Create a new todo

Endpoint:

POST /todos

Postman Steps:

Open Postman → New Request

Name it Create Todo

Method: POST

URL: http://localhost:3000/todos

Click Body → raw → JSON

Add JSON body:

{
  "task": "Available on phone",
  "completed": false
}

Click Send → Response: 201 Created, returns the new todo object.

Validation Example:

{
  "Error": "Task field is required and must be a non-empty string"
}

Occurs when task is missing or empty.

4️⃣ Get completed todos

Endpoint:

GET /todos/completed

Postman Steps:

Method: GET

URL: http://localhost:3000/todos/completed

Click Send → Response shows all todos with "completed": true

If none → 404 { "Error": "No completed todos found" }

5️⃣ Get active (not completed) todos

Endpoint:

GET /todos/active

Postman Steps:

Method: GET

URL: http://localhost:3000/todos/active

Click Send → Response shows all todos with "completed": false

If none → 404 { "Error": "No active todo found" }

🔧 Notes

Ensure express.json() middleware is enabled:

app.use(express.json());

IDs are automatically generated.

.filter() returns empty arrays when no matches, optionally 404 is returned.

📚 Dependencies

Node.js

Express

⚡ Author

Nafisat Babamusa

