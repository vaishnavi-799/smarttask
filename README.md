
# Smart Enterprise Work Management Platform

A web-based enterprise work management platform designed to organize projects, manage tasks, assign responsibilities, track progress, and improve team collaboration.

The application follows a modular backend structure using **Node.js, Express.js, MongoDB, and Mongoose**, with a frontend developed using **HTML, CSS, and JavaScript**.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Architecture](#project-architecture)
- [MVC Architecture](#mvc-architecture)
- [Project Folder Structure](#project-folder-structure)
- [Backend File Explanation](#backend-file-explanation)
- [Frontend File Explanation](#frontend-file-explanation)
- [Authentication and Authorization](#authentication-and-authorization)
- [Database Models](#database-models)
- [REST API and CRUD Operations](#rest-api-and-crud-operations)
- [Complete Request Flow](#complete-request-flow)
- [Code Examples](#code-examples)
- [Environment Configuration](#environment-configuration)
- [Installation and Setup](#installation-and-setup)
- [Important Concepts](#important-concepts)
- [Project Observations](#project-observations)
- [Interview Preparation](#interview-preparation)

---

## Project Overview

The Smart Enterprise Work Management Platform is a project and task management application that helps users manage their work in a structured manner.

Users can create projects, manage tasks, assign tasks, track task status, view dashboard metrics, and maintain their profile.

The application uses a frontend-backend architecture.

The frontend communicates with the backend through REST APIs. The backend processes requests, performs authentication and authorization, interacts with MongoDB through Mongoose, and returns JSON responses.

### Main Objectives

- Organize projects and tasks.
- Manage task assignments and priorities.
- Track task progress and completion.
- Provide dashboard metrics.
- Maintain user authentication.
- Support structured backend development.
- Improve collaboration and work management.

---

## Features

- User registration and login
- JWT-based authentication
- Password hashing using bcrypt
- Project creation and management
- Task creation and management
- Task assignment
- Task status and priority management
- User profile management
- Dashboard metrics
- Recent activity tracking
- MongoDB database integration
- REST API-based communication
- Modular backend architecture

---

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML | Structure of frontend pages |
| CSS | Styling and layout |
| JavaScript | Frontend functionality |
| Node.js | JavaScript runtime for backend |
| Express.js | Backend web framework |
| MongoDB | NoSQL database |
| Mongoose | MongoDB object modeling |
| JWT | Authentication |
| bcrypt | Password hashing |
| dotenv | Environment configuration |
| CORS | Cross-origin request handling |
| Fetch API | Frontend-backend communication |

---

## Project Architecture

The project follows a frontend-backend architecture.

```text
                 USER
                  |
                  v
       FRONTEND APPLICATION
       HTML + CSS + JavaScript
                  |
                  v
            frontend/api.js
          Fetch API Requests
                  |
                  v
          EXPRESS BACKEND
           server.js
                  |
                  v
             ROUTES
       authRoutes.js
       projectRoutes.js
       taskRoutes.js
       userRoutes.js
                  |
                  v
            MIDDLEWARE
         authMiddleware.js
                  |
                  v
            CONTROLLERS
       authController.js
       projectController.js
       taskController.js
       userController.js
       dashboardController.js
                  |
                  v
              MODELS
       User.js
       Project.js
       Task.js
       Activity.js
                  |
                  v
              MONGODB
```

### Architecture Explanation

1. The user interacts with the frontend.
2. The frontend sends an HTTP request through `api.js`.
3. Express receives the request in `server.js`.
4. The request is forwarded to the appropriate route.
5. Middleware checks authentication when required.
6. The controller executes business logic.
7. The model interacts with MongoDB.
8. The backend returns a JSON response.
9. The frontend displays the result.

---

## MVC Architecture

MVC stands for **Model-View-Controller**.

It is a software architectural pattern that separates an application into three major components.

### 1. Model

The Model represents the application's data and database operations.

In this project, Mongoose models interact with MongoDB.

Examples:

- `User.js`
- `Project.js`
- `Task.js`
- `Activity.js`

Example:

```javascript
const Task = require("../models/Task");

const task = await Task.create({
    title: "Complete API",
    status: "Pending",
    priority: "High"
});
```

### 2. View

The View represents the user interface.

In this project, the frontend HTML pages act as the View.

Examples:

- `login.html`
- `register.html`
- `dashboard.html`
- `projects.html`
- `tasks.html`
- `profile.html`

The View displays information received from the backend.

### 3. Controller

The Controller handles application logic and processes requests.

Examples:

- `authController.js`
- `projectController.js`
- `taskController.js`
- `userController.js`
- `dashboardController.js`

Example:

```javascript
const projects = await Project.find({
    createdBy: req.user._id
});

res.json(projects);
```

### MVC Flow

```text
User
 |
 v
View
 |
 v
Route
 |
 v
Controller
 |
 v
Model
 |
 v
Database
 |
 v
Controller
 |
 v
View
```

### Advantages of MVC

- Separation of concerns
- Easier maintenance
- Code reusability
- Better organization
- Easier testing
- Improved scalability

---

## Project Folder Structure

```text
Smart-Enterprise-Work-Management-Platform/
|
|-- backend/
|   |
|   |-- server.js
|   |-- .env
|   |
|   |-- config/
|   |   |-- db.js
|   |
|   |-- controllers/
|   |   |-- authController.js
|   |   |-- projectController.js
|   |   |-- taskController.js
|   |   |-- userController.js
|   |   |-- dashboardController.js
|   |
|   |-- middleware/
|   |   |-- authMiddleware.js
|   |
|   |-- models/
|   |   |-- User.js
|   |   |-- Project.js
|   |   |-- Task.js
|   |   |-- Activity.js
|   |
|   |-- routes/
|   |   |-- authRoutes.js
|   |   |-- projectRoutes.js
|   |   |-- taskRoutes.js
|   |   |-- userRoutes.js
|   |
|   |-- utils/
|       |-- asyncHandler.js
|       |-- generateToken.js
|
|-- frontend/
|   |
|   |-- api.js
|   |-- login.html
|   |-- register.html
|   |-- dashboard.html
|   |-- projects.html
|   |-- tasks.html
|   |-- task-details.html
|   |-- profile.html
|
|-- README.md
```

---

# Backend File Explanation

## 1. backend/server.js

### Definition

`server.js` is the main entry point of the backend application.

It initializes Express, connects the database, registers middleware, mounts routes, and starts the server.

### Example

```javascript
const express = require("express");
const cors = require("cors");
require("dotenv").config();

const connectDB = require("./config/db");

connectDB();

const app = express();

app.use(cors());
app.use(express.json());

app.use("/api/tasks", require("./routes/taskRoutes"));
app.use("/api/auth", require("./routes/authRoutes"));
app.use("/api/projects", require("./routes/projectRoutes"));
app.use("/api/users", require("./routes/userRoutes"));

app.listen(process.env.PORT, () => {
    console.log(`Server running on ${process.env.PORT}`);
});
```

### Important Concepts

| Code | Meaning |
|---|---|
| `require("express")` | Imports Express |
| `require("cors")` | Imports CORS middleware |
| `dotenv.config()` | Loads environment variables |
| `connectDB()` | Connects to MongoDB |
| `express()` | Creates the Express application |
| `express.json()` | Parses JSON request bodies |
| `app.use()` | Registers middleware or routes |
| `app.listen()` | Starts the server |

### Interview Answer

Server.js is the main entry point of my Express backend. It initializes middleware, connects MongoDB, mounts route modules, and starts the server.

---

## 2. backend/.env

### Definition

The `.env` file stores environment variables and configuration values.

### Example

```env
PORT=5000
JWT_SECRET=your_secret_value
MONGO_URI=your_mongodb_connection_string
```

### Accessing Environment Variables

```javascript
process.env.PORT
process.env.JWT_SECRET
process.env.MONGO_URI
```

### Why Use Environment Variables?

- Avoid hardcoding credentials.
- Separate configuration from source code.
- Support different environments.
- Improve security when secrets are properly managed.

### Interview Answer

I use environment variables to separate configuration and sensitive credentials from application code.

**Security:** Never publish actual database credentials or JWT secrets. If exposed, rotate them immediately.

---

## 3. backend/config/db.js

### Definition

This file contains the MongoDB connection logic.

### Example

```javascript
const mongoose = require("mongoose");

const connectDB = async () => {
    await mongoose.connect(process.env.MONGO_URI);
    console.log("MongoDB connected");
};

module.exports = connectDB;
```

### Explanation

- `mongoose.connect()` establishes the database connection.
- `MONGO_URI` contains the database connection string.
- `module.exports` makes the function available to other files.

### Interview Answer

I keep MongoDB connection logic in a separate configuration file to maintain a clean and modular backend structure.

---

# Controller Files

## What Is a Controller?

A controller handles the business logic of an API request.

It receives request data, performs operations, interacts with models, and sends responses.

### Request Flow

```text
Route
  |
  v
Controller
  |
  v
Model
  |
  v
Database
  |
  v
Response
```

---

## 4. backend/controllers/authController.js

### Definition

The authentication controller handles user registration and login.

### Registration

```javascript
const hash = await bcrypt.hash(password, 10);

const user = await User.create({
    name,
    email,
    password: hash
});
```

### Explanation

1. The user submits registration details.
2. bcrypt hashes the password.
3. The User model creates the database document.
4. The backend returns a response.

### Login

```javascript
const user = await User.findOne({ email });

const match = await bcrypt.compare(
    password,
    user.password
);
```

### JWT Generation

```javascript
const token = jwt.sign(
    { id: user._id },
    process.env.JWT_SECRET,
    { expiresIn: "1d" }
);
```

### Important Concepts

- `bcrypt.hash()` hashes passwords.
- `bcrypt.compare()` verifies passwords.
- `User.findOne()` searches for a user.
- `jwt.sign()` creates a signed JWT.
- `expiresIn` defines token validity.

### Interview Answer

My authentication controller handles registration and login. During registration, I hash passwords using bcrypt. During login, I verify the password and generate a JWT for authenticated requests.

---

## 5. backend/controllers/projectController.js

### Definition

This controller handles project CRUD operations.

CRUD stands for:

- Create
- Read
- Update
- Delete

### Get Projects

```javascript
const projects = await Project.find({
    createdBy: req.user._id
});

res.json(projects);
```

### Explanation

- `Project.find()` retrieves project documents.
- `createdBy` filters projects by the authenticated user.
- `req.user._id` identifies the logged-in user.
- `res.json()` returns JSON data.

### Update Project

```javascript
Object.assign(project, req.body);

const updatedProject = await project.save();
```

### Delete Project

```javascript
await project.deleteOne();

res.json({
    message: "Project removed successfully"
});
```

### Activity Tracking

The project controller also creates Activity records for project changes.

### Interview Answer

The project controller implements project CRUD operations using Mongoose. It also restricts project retrieval based on the authenticated user's ID.

---

## 6. backend/controllers/taskController.js

### Definition

This controller manages task-related operations.

A task may contain:

- Title
- Description
- Status
- Priority
- Project
- Assignee
- Comments

### Mongoose Populate Example

```javascript
const tasks = await Task.find()
    .populate("project")
    .populate("assignee");
```

### What Is populate()?

MongoDB documents can store references to other documents.

Mongoose `populate()` retrieves the referenced document information.

### Interview Answer

The task controller manages task creation, retrieval, updating, and deletion. Mongoose populate helps retrieve related project and user information.

---

## 7. backend/controllers/userController.js

### Definition

This controller manages user information and profile operations.

### Excluding Passwords

```javascript
const users = await User.find()
    .select("-password");

res.json(users);
```

### Explanation

- `User.find()` retrieves user documents.
- `.select("-password")` excludes the password field.
- `res.json()` sends the response.

### User Tasks

```javascript
const tasks = await Task.find({
    assignee: userId
});
```

### User Projects

```javascript
const projects = await Project.find({
    members: userId
});
```

### Interview Answer

The user controller retrieves profile information and related tasks and projects. It excludes password fields from responses.

---

## 8. backend/controllers/dashboardController.js

### Definition

This controller provides dashboard metrics and recent activity.

### Example

```javascript
const totalTasks = await Task.countDocuments();
```

### Common Dashboard Metrics

- Total tasks
- Completed tasks
- Pending tasks
- Total projects
- Recent activity

### Interview Answer

The dashboard controller provides summary metrics and recent activity to help users understand their work progress.

---

# Middleware Files

## What Is Middleware?

Middleware is a function that executes during the request-response cycle.

It can:

- Check authentication.
- Validate data.
- Modify request objects.
- Handle errors.
- Pass control to the next function.

---

## 9. backend/middleware/authMiddleware.js

### Definition

This middleware protects private API routes using JWT authentication.

### Example

```javascript
const protect = async (req, res, next) => {
    let token;

    if (
        req.headers.authorization &&
        req.headers.authorization.startsWith("Bearer")
    ) {
        token = req.headers.authorization.split(" ")[1];

        const decoded = jwt.verify(
            token,
            process.env.JWT_SECRET
        );

        req.user = await User.findById(decoded.id)
            .select("-password");

        next();
    } else {
        return res.status(401).json({
            message: "No token"
        });
    }
};
```

### Important Concepts

| Code | Meaning |
|---|---|
| `req.headers.authorization` | Reads authorization header |
| `Bearer` | Token authorization scheme |
| `split(" ")[1]` | Extracts the token |
| `jwt.verify()` | Verifies JWT signature and expiry |
| `User.findById()` | Retrieves authenticated user |
| `req.user` | Stores authenticated user |
| `next()` | Passes control to next middleware |
| `401` | Unauthorized |

### Example Request

```http
GET /api/projects
Authorization: Bearer YOUR_JWT_TOKEN
```

### Interview Answer

Auth middleware verifies the JWT, retrieves the authenticated user, attaches the user to `req.user`, and calls `next()` to continue the request.

---

# Model Files

## 10. backend/models/

### Definition

A Mongoose model represents a MongoDB collection and provides methods to interact with its documents.

A schema defines the structure and validation rules of a document.

### Example

```javascript
const mongoose = require("mongoose");

const taskSchema = new mongoose.Schema({
    title: String,
    status: String,
    priority: String
});

module.exports = mongoose.model("Task", taskSchema);
```

### Project Models

| Model | Purpose |
|---|---|
| User.js | User and account information |
| Project.js | Project information |
| Task.js | Task information |
| Activity.js | Activity and audit history |

### Model Usage

```javascript
const Task = require("../models/Task");

const task = await Task.create({
    title: "Complete API",
    status: "Pending",
    priority: "High"
});
```

### Interview Answer

I use Mongoose models to define and interact with MongoDB collections. Controllers use these models to perform database operations.

---

# Route Files

## What Is a Route?

A route defines which controller function handles a particular HTTP method and URL.

---

## 11. backend/routes/projectRoutes.js

### Definition

This file defines project API endpoints.

### Example

```javascript
const router = require("express").Router();

const controller = require("../controllers/projectController");

const { protect } = require("../middleware/authMiddleware");

router.use(protect);

router.get("/", controller.getProjects);
router.post("/", controller.createProject);
router.put("/:id", controller.updateProject);
router.delete("/:id", controller.deleteProject);

module.exports = router;
```

### Explanation

- `express.Router()` creates a router.
- `router.use(protect)` applies authentication.
- `router.get()` handles GET requests.
- `router.post()` handles POST requests.
- `router.put()` handles PUT requests.
- `router.delete()` handles DELETE requests.

### Complete Endpoints

| Method | Endpoint |
|---|---|
| GET | `/api/projects` |
| POST | `/api/projects` |
| PUT | `/api/projects/:id` |
| DELETE | `/api/projects/:id` |

### Interview Answer

I use Express Router to organize project APIs into a separate route module. Routes map HTTP requests to controller functions.

---

## 12. backend/routes/userRoutes.js

### Definition

This file defines API endpoints related to users and profiles.

### Example

```javascript
const {
    getUsers,
    getUserProfile
} = require("../controllers/userController");

const {
    protect
} = require("../middleware/authMiddleware");

const router = express.Router();
```

### Responsibility

- Import user controller functions.
- Apply authentication where required.
- Map user endpoints to controller functions.

### Interview Answer

User routes define the endpoints for retrieving users and profile information. The controller handles the actual logic.

---

## 13. backend/routes/authRoutes.js

### Definition

This file defines authentication endpoints.

### Example

```javascript
router.post("/register", register);
router.post("/login", login);
```

### Complete Endpoints

| Method | Endpoint |
|---|---|
| POST | `/api/auth/register` |
| POST | `/api/auth/login` |

### Registration Request Example

```json
{
    "name": "Vaishnavi",
    "email": "vaishnavi@example.com",
    "password": "example-password"
}
```

### Interview Answer

Authentication routes connect registration and login endpoints to the authentication controller.

---

## 14. backend/routes/taskRoutes.js

### Definition

This file maps task API endpoints to task controller functions.

### Example Endpoints

| Method | Endpoint |
|---|---|
| GET | `/api/tasks` |
| POST | `/api/tasks` |
| PUT | `/api/tasks/:id` |
| DELETE | `/api/tasks/:id` |

### Interview Answer

Task routes define the API endpoints, while the task controller performs the business logic.

---

# Utility Files

## 15. backend/utils/asyncHandler.js

### Definition

A utility is a reusable helper function.

`asyncHandler` handles errors from asynchronous controller functions.

### Example

```javascript
const asyncHandler = (fn) => {
    return (req, res, next) => {
        Promise.resolve(fn(req, res, next))
            .catch(next);
    };
};

module.exports = asyncHandler;
```

### Without asyncHandler

```javascript
try {
    const projects = await Project.find();
    res.json(projects);
} catch (error) {
    next(error);
}
```

### With asyncHandler

```javascript
const getProjects = asyncHandler(async (req, res) => {
    const projects = await Project.find();
    res.json(projects);
});
```

### Interview Answer

asyncHandler is a reusable wrapper for asynchronous controller functions. It forwards rejected promises to Express error handling and reduces repetitive error-handling code.

---

## 16. backend/utils/generateToken.js

### Definition

This utility generates JWT tokens.

### Example

```javascript
const generateToken = (id) => {
    return jwt.sign(
        { id },
        process.env.JWT_SECRET,
        {
            expiresIn: "30d"
        }
    );
};
```

### Explanation

- `id` represents the user identifier.
- `jwt.sign()` creates a signed token.
- `JWT_SECRET` signs the token.
- `expiresIn` defines token validity.

### Interview Answer

I use a reusable JWT utility to generate authentication tokens using the user's ID and a secret stored in environment variables.

---

# Frontend File Explanation

## 17. frontend/api.js

### Definition

This file centralizes frontend-backend communication.

It provides reusable API functions and attaches the JWT to authenticated requests.

### Example

```javascript
async function apiRequest(endpoint, options = {}) {
    const token = localStorage.getItem("token");

    const response = await fetch(API_URL + endpoint, {
        headers: {
            "Content-Type": "application/json",
            Authorization: `Bearer ${token}`
        },
        ...options
    });

    const data = await response.json();

    if (!response.ok) {
        throw new Error(data.message || "API Error");
    }

    return data;
}
```

### Get Projects

```javascript
async function getProjects() {
    return await apiRequest("/projects");
}
```

### Create Project

```javascript
async function createProject(project) {
    return await apiRequest("/projects", {
        method: "POST",
        body: JSON.stringify(project)
    });
}
```

### Important Concepts

- `fetch()` sends HTTP requests.
- `async` defines an asynchronous function.
- `await` waits for a promise.
- `localStorage` stores the token in the browser.
- `Authorization` sends the JWT.
- `response.ok` checks HTTP success.
- `JSON.stringify()` converts JavaScript objects to JSON.

### Interview Answer

api.js is my frontend API client. It centralizes fetch requests, attaches the JWT, handles API errors, and provides reusable functions for project and task operations.

---

## 18. frontend/login.html

### Definition

This page provides the login interface.

### Login Workflow

1. User enters email and password.
2. Frontend sends credentials to the login API.
3. Backend verifies the credentials.
4. Backend generates a JWT.
5. Frontend stores the token.
6. The token is used for protected API requests.

### Example

```javascript
fetch("/api/auth/login", {
    method: "POST",
    headers: {
        "Content-Type": "application/json"
    },
    body: JSON.stringify({
        email: email,
        password: password
    })
});
```

---

## 19. frontend/register.html

### Definition

This page allows a new user to register.

### Example

```javascript
const userData = {
    name: name,
    email: email,
    password: password
};
```

The frontend sends the registration data to:

```http
POST /api/auth/register
```

The backend authentication controller hashes the password and creates the user.

---

## 20. frontend/dashboard.html

### Definition

The dashboard provides an overview of the user's projects and tasks.

### Example

```javascript
async function updateDashboardViews() {
    taskData = await getTasks();

    const completedCount = taskData.filter(
        t => t.status === "Completed"
    ).length;

    const totalTasks = taskData.length;

    const projects = await getProjects();

    const totalProjects = projects.length;
}
```

### Explanation

- `getTasks()` retrieves task data.
- `filter()` selects completed tasks.
- `length` counts tasks.
- `getProjects()` retrieves projects.

### Example Data

```javascript
[
    { status: "Completed" },
    { status: "Pending" },
    { status: "Completed" }
]
```

Result:

```javascript
completedCount = 2;
totalTasks = 3;
```

---

## 21. frontend/projects.html

### Definition

This page displays and manages projects.

### API Functions

```javascript
getProjects();
createProject(project);
deleteProject(id);
```

The frontend displays projects and sends user actions to the backend.

---

## 22. frontend/tasks.html

### Definition

This page displays and manages tasks.

### API Functions

```javascript
getTasks();
createTask(task);
updateTask(id, data);
deleteTask(id);
```

### Example Workflow

When a user changes a task status from Pending to Completed:

1. Frontend sends a PUT request.
2. Task route receives the request.
3. Task controller updates the document.
4. Mongoose saves the change.
5. Frontend refreshes the task display.

---

## 23. frontend/task-details.html

### Definition

This page displays detailed information about a selected task.

### Task Information

- Task title
- Description
- Status
- Priority
- Project
- Assignee
- Comments

The page helps users view task information in detail.

---

## 24. frontend/profile.html

### Definition

This page displays the logged-in user's profile and related work.

### Example

```javascript
async function loadProfileData() {
    const token = localStorage.getItem("token");

    const headers = {
        "Authorization": `Bearer ${token}`,
        "Content-Type": "application/json"
    };
}
```

### Empty Task Message

```javascript
if (tasks.length === 0) {
    taskContainer.innerHTML = `
        <p>No active tasks</p>
    `;
}
```

### Interview Answer

The profile page retrieves authenticated user information and displays the user's projects and assigned tasks.

---

# Authentication and Authorization

## Authentication

Authentication verifies the identity of a user.

Example: Login using email and password.

## Authorization

Authorization determines what an authenticated user is allowed to access.

Example: A user should access only the projects they are permitted to manage.

### JWT Authentication Flow

```text
User Login
    |
    v
Auth Controller
    |
    v
Password Verification
    |
    v
JWT Generation
    |
    v
Frontend Stores Token
    |
    v
Frontend Sends Bearer Token
    |
    v
Auth Middleware
    |
    v
JWT Verification
    |
    v
Authenticated Controller
```

---

# Database Models

## User Model

Represents user account information.

## Project Model

Represents project details and ownership.

## Task Model

Represents task information, status, priority, project, and assignee.

## Activity Model

Represents activity history and changes.

### MongoDB and Mongoose

MongoDB is a NoSQL database that stores documents.

Mongoose is an object modeling library that provides schemas, models, validation, and database query methods.

---

# REST API and CRUD Operations

REST stands for Representational State Transfer.

A REST API allows the frontend and backend to communicate through HTTP requests.

### CRUD Mapping

| CRUD | HTTP Method | Purpose |
|---|---|---|
| Create | POST | Create a resource |
| Read | GET | Retrieve a resource |
| Update | PUT | Update a resource |
| Delete | DELETE | Delete a resource |

### Example Project API

```http
GET    /api/projects
POST   /api/projects
PUT    /api/projects/:id
DELETE /api/projects/:id
```

### Example Task API

```http
GET    /api/tasks
POST   /api/tasks
PUT    /api/tasks/:id
DELETE /api/tasks/:id
```

---

# Complete Request Flow

## Example: User Opens the Projects Page

```text
1. projects.html
   |
   v
2. api.js
   |
   v
3. server.js
   |
   v
4. projectRoutes.js
   |
   v
5. authMiddleware.js
   |
   v
6. projectController.js
   |
   v
7. Project.js
   |
   v
8. MongoDB
   |
   v
9. JSON Response
   |
   v
10. Frontend Displays Projects
```

### Explanation

1. The user opens the projects page.
2. The frontend calls `getProjects()`.
3. api.js sends a GET request with the JWT.
4. server.js receives the request.
5. projectRoutes.js maps the endpoint.
6. authMiddleware.js verifies authentication.
7. projectController.js retrieves the projects.
8. The Project model queries MongoDB.
9. The backend returns JSON.
10. The frontend displays the projects.

---

# Environment Configuration

Create a `.env` file inside the backend directory.

```env
PORT=5000
JWT_SECRET=your_secret_value
MONGO_URI=your_mongodb_connection_string
```

Do not commit real environment credentials to GitHub.

Add the following to `.gitignore`:

```gitignore
node_modules/
.env
```

---

# Installation and Setup

## 1. Clone the Repository

```bash
git clone https://github.com/vaishnavi-799/Smart-Enterprise-Work-Management-Platform.git
```

## 2. Navigate to the Project

```bash
cd Smart-Enterprise-Work-Management-Platform
```

## 3. Install Backend Dependencies

```bash
cd backend
npm install
```

## 4. Configure Environment Variables

Create the `.env` file and configure:

```env
PORT=5000
JWT_SECRET=your_secret_value
MONGO_URI=your_mongodb_connection_string
```

## 5. Start the Backend

```bash
npm start
```

If the project uses a development script:

```bash
npm run dev
```

Use the script defined in your backend `package.json`.

## 6. Open the Frontend

Open the frontend HTML pages using your configured local server or frontend development setup.

---

# Important Concepts

| Concept | Definition |
|---|---|
| Node.js | JavaScript runtime for backend development |
| Express.js | Framework for building web servers and APIs |
| MongoDB | NoSQL document database |
| Mongoose | MongoDB object modeling library |
| REST API | API architecture using HTTP methods and resources |
| JWT | Signed token used for authentication |
| bcrypt | Password hashing library |
| Middleware | Function executed during the request-response cycle |
| Controller | Handles request business logic |
| Model | Represents data and database operations |
| Route | Maps HTTP methods and URLs to handlers |
| CRUD | Create, Read, Update, Delete |
| CORS | Controls cross-origin browser requests |
| dotenv | Loads environment variables |
| async/await | Syntax for working with asynchronous operations |
| populate() | Retrieves referenced documents using Mongoose |
| countDocuments() | Counts documents matching a query |
| localStorage | Browser storage used by the frontend |
| fetch() | Browser API for making HTTP requests |

---

# Project Observations

The following points were reported in the project analysis notes and should be verified against the actual source files before making changes.

| File | Observation |
|---|---|
| authController.js | Check whether registration returns a user document containing the password hash |
| userRoutes.js | Check whether controller functions are duplicated inside the route file |
| frontend/api.js | Check whether backend-style export code appears in the frontend API file |
| generateToken.js | Check whether token expiry differs from the login controller |
| .env | Check whether sensitive credentials were committed to GitHub |

### Security Recommendations

- Never return password hashes in API responses.
- Keep secrets in environment variables.
- Use authentication middleware for protected routes.
- Validate request data.
- Restrict database queries to authorized users.
- Rotate exposed database credentials and JWT secrets.
- Keep `.env` out of version control.

---

# Interview Preparation

## Explain Your Project in an Interview

My project is a Smart Enterprise Work Management Platform developed to manage projects and tasks efficiently.

The frontend is built using HTML, CSS, and JavaScript. The backend uses Node.js and Express.js to provide REST APIs, while MongoDB stores application data through Mongoose.

I implemented modular backend architecture using routes, controllers, models, middleware, and utility functions.

The application supports user registration and login using bcrypt password hashing and JWT authentication. Users can manage projects and tasks, view dashboard metrics, and access their profile.

The architecture improves code organization, maintainability, and separation of responsibilities.

## Explain the Backend Architecture

My backend follows a modular MVC-inspired architecture.

- `server.js` initializes the application.
- Routes define API endpoints.
- Middleware handles authentication.
- Controllers implement business logic.
- Models interact with MongoDB.
- Utilities provide reusable functions.
- The frontend communicates with the backend through REST APIs.

## Important Interview Questions

1. What is MVC architecture?
2. What is the difference between a route and a controller?
3. What is middleware in Express?
4. What is JWT authentication?
5. Why do we hash passwords?
6. What is the difference between authentication and authorization?
7. What is Mongoose?
8. What is a schema and a model?
9. What is the purpose of populate()?
10. What is the purpose of asyncHandler?
11. What are REST APIs?
12. What are CRUD operations?
13. How does the frontend communicate with the backend?
14. How does your project authenticate users?
15. How does your project store and retrieve data from MongoDB?

---

## Conclusion

The Smart Enterprise Work Management Platform demonstrates practical implementation of:

- Full-stack web development
- REST API development
- MVC-inspired architecture
- MongoDB database integration
- Authentication and authorization
- Modular backend design
- Frontend-backend communication
- Project and task management

The separation of routes, controllers, models, middleware, and utilities makes the application easier to understand, maintain, and extend.

---

**Repository:**  
https://github.com/vaishnavi-799/Smart-Enterprise-Work-Management-Platform
