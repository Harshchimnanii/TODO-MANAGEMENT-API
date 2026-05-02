# Todo Management API

A simple REST API for managing todos with Express and MongoDB.

## Setup

```powershell
npm install
Copy-Item .env.example .env
npm run dev
```

Update `MONGO_URI` in `.env` if your MongoDB server uses a different address.

## Todo Fields

```json
{
  "title": "Submit assignment",
  "completed": false,
  "priority": "medium"
}
```

- `title` is required.
- `completed` defaults to `false`.
- `priority`, when provided, must be `low`, `medium`, or `high`.

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/todos` | Create a todo |
| GET | `/todos` | Get all todos |
| GET | `/todos/completed` | Get completed todos |
| GET | `/todos/:id` | Get a todo by id |
| PUT | `/todos/:id` | Update a todo |
| DELETE | `/todos/:id` | Delete a todo |

## Example Requests

You can also test these APIs in VS Code using Thunder Client:

1. Start the server with `npm run dev`.
2. Open Thunder Client and click `New Request`.
3. Select the method, such as `POST` or `GET`.
4. Enter a URL like `http://localhost:5000/todos`.
5. For `POST` and `PUT`, open `Body`, choose `JSON`, add the data, and click `Send`.

Recommended Thunder Client checking flow:

| Check | Method | URL | Body |
| --- | --- | --- | --- |
| Create a task | `POST` | `http://localhost:5000/todos` | `{ "title": "Complete assignment", "priority": "high" }` |
| Check all assigned tasks | `GET` | `http://localhost:5000/todos` | No body |
| Check one task | `GET` | `http://localhost:5000/todos/TODO_ID` | No body |
| Mark completed | `PUT` | `http://localhost:5000/todos/TODO_ID` | `{ "completed": true }` |
| Check completed tasks | `GET` | `http://localhost:5000/todos/completed` | No body |
| Update task details | `PUT` | `http://localhost:5000/todos/TODO_ID` | `{ "title": "Updated task", "priority": "medium" }` |
| Delete task | `DELETE` | `http://localhost:5000/todos/TODO_ID` | No body |

Use the `_id` returned from `POST /todos` in place of `TODO_ID`.

Create a todo:

```powershell
curl.exe -X POST http://localhost:5000/todos -H "Content-Type: application/json" -d "{\"title\":\"Complete MongoDB task\",\"priority\":\"high\"}"
```

Update a todo:

```powershell
curl.exe -X PUT http://localhost:5000/todos/TODO_ID -H "Content-Type: application/json" -d "{\"completed\":true}"
```
