# Task Board - Day 002

## Lyrcon Solutions Full Stack Internship

**Assignment:** Persist Tasks in SQLite  
**Date:** 29 December 2026

## Project Overview

This project is a full-stack Task Management Application
developed using React, Node.js, Express and SQLite.

It extends the Day 001 assignment by implementing
database transactions, task versioning and conflict detection.

## Technologies Used

- React.js
- Vite
- Node.js v24.24.0
- Express.js
- SQLite using node:sqlite

## Features

- Create tasks
- View saved tasks
- Update task status
- Delete tasks
- Reverse task list
- SQLite database persistence
- Prepared SQL statements
- Atomic transactions
- Optimistic concurrency control
- HTTP 409 conflict detection
- Input validation

## Database Structure

The tasks table contains:

- id: Unique task identifier
- title: Required task title
- status: To do, In progress or Done
- created_at: Creation timestamp
- version: Incremented after each successful update

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /tasks | Retrieve tasks |
| POST | /tasks | Create a task |
| PATCH | /tasks/:id | Update task status |
| DELETE | /tasks/:id | Delete a task |

## Installation

Requirements:
- Node.js 24.16.0 or later
- npm

### Backend

Open a terminal:

```bash
cd server
npm install
node start.js
```

Backend URL:

http://localhost:3001/tasks

### Frontend

Open another terminal in the React application folder:

```bash
npm install
npm run dev
```

Open the URL displayed by Vite.

## Running Tests

From the server folder:

```bash
node --test store.test.js
```

To demonstrate the duplicate-title bug:

```bash
node duplicate-title-test.js
```

## Database Configuration

- Journal mode: WAL
- Synchronous setting: FULL
- Busy timeout: 2000 milliseconds
- Prepared statements for SQL operations

## Concurrency Protection

Each task has a version number.

A PATCH request must provide the current version.

Successful updates increment the version.

Outdated requests receive HTTP 409 Conflict,
preventing lost updates.

## Security

- Prepared statements protect SQL values.
- Input validation rejects blank titles.
- CHECK constraints restrict task statuses.
- The backend listens on localhost.

## Author

[Viraj Vasava]

Full Stack Intern  
Lyrcon Solutions
