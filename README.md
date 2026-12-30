# Task Management System
A small MERN application to create, edit, complete, filter and delete daily tasks.

## Features
- Create and edit tasks with title and description
- Mark pending or completed, filter and view counts
- Delete with confirmation
- Server-side validation and error responses

## Architecture
React (Vite) -> Express/Node REST API -> MongoDB (Mongoose).
Client source: client/src; API routes and schema: server/src.

## Requirements
Node.js 20.19+ or 22.12+, npm, and a running local MongoDB (or MongoDB Atlas URI).
Open the project root in VS Code. Install dependencies:
```sh
npm install
npm run install:all
```
Copy `server/.env.example` to `server/.env` and set MONGO_URI to your database connection string. Start MongoDB first. Then:
```sh
npm run dev
```
Open http://localhost:5173. API runs on port 5000. The Vite proxy forwards /api requests. Do not commit .env or database credentials.

## API
- GET /api/tasks
- POST /api/tasks (title, optional description, status)
- PATCH /api/tasks/:id (any of title, description, status)
- DELETE /api/tasks/:id

## Manual testing checklist
Run these checks and record actual results before submission:
1. Create a task, refresh and confirm persistence.
2. Edit title and description.
3. Complete a task and check both filters.
4. Delete a task and check the list.
5. Submit an empty title; test invalid API input and missing task IDs.

## Screenshots / demonstration
Add your own screenshots of the running application here before submission.

## Code0 usage (complete after using the extension)
The assessment requires the Code0 VS Code extension. Install it from:
https://marketplace.visualstudio.com/items?itemName=frigga.code0

Use it during development, and record 3–5 real activities. For each, describe the prompt, how it helped, what you independently verified and the outcome. Suggested activities (not claims of completed work):
1. Review the task schema and validation.
2. Review the REST routes and error handling.
3. Review the React form and filter.
4. Review test cases and fix an identified issue.

## Known limitations
Single-user local demo; no authentication or authorization. No automated test suite. Do not deploy publicly without adding security controls. Verify the app locally before submitting.
