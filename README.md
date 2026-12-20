 
# Backend Engineering: Beginner to Advanced

> A practical, step-by-step guide to learning backend engineering, building APIs, managing databases, securing applications, testing services, and designing production-ready systems.

![Backend Engineering](https://img.shields.io/badge/Backend-Engineering-blue)
![Node.js](https://img.shields.io/badge/Node.js-Runtime-green)
![TypeScript](https://img.shields.io/badge/TypeScript-Language-blue)
![Express](https://img.shields.io/badge/Express-Framework-black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue)

---

## Table of Contents

1. [Introduction to Backend Engineering](#1-introduction-to-backend-engineering)
2. [How the Web Works](#2-how-the-web-works)
3. [HTTP and REST APIs](#3-http-and-rest-apis)
4. [Backend Development Environment](#4-backend-development-environment)
5. [JavaScript and TypeScript Fundamentals](#5-javascript-and-typescript-fundamentals)
6. [Node.js Fundamentals](#6-nodejs-fundamentals)
7. [Express.js Fundamentals](#7-expressjs-fundamentals)
8. [REST API Development](#8-rest-api-development)
9. [Input Validation and Error Handling](#9-input-validation-and-error-handling)
10. [Database Engineering](#10-database-engineering)
11. [SQL and PostgreSQL](#11-sql-and-postgresql)
12. [Backend Architecture](#12-backend-architecture)
13. [Authentication and Authorization](#13-authentication-and-authorization)
14. [Backend Security](#14-backend-security)
15. [Testing Backend Applications](#15-testing-backend-applications)
16. [Caching and Redis](#16-caching-and-redis)
17. [Background Jobs and Message Queues](#17-background-jobs-and-message-queues)
18. [Real-Time Backend Systems](#18-real-time-backend-systems)
19. [Docker and Containerization](#19-docker-and-containerization)
20. [Deployment and CI/CD](#20-deployment-and-cicd)
21. [Performance and Scalability](#21-performance-and-scalability)
22. [System Design](#22-system-design)
23. [Monitoring and Logging](#23-monitoring-and-logging)
24. [Advanced Backend Engineering Concepts](#24-advanced-backend-engineering-concepts)
25. [Practical Projects](#25-practical-projects)
26. [Backend Engineer Roadmap](#26-backend-engineer-roadmap)
27. [Best Practices](#27-best-practices)
28. [Glossary](#28-glossary)

---

# 1. Introduction to Backend Engineering

## 1.1 What Is Backend Engineering?

Backend engineering is the process of developing the server-side systems that power applications.

The backend handles:

- Business logic.
- Authentication and authorization.
- Database operations.
- API development.
- Data processing.
- Application security.
- File uploads.
- Background jobs.
- Communication between services.
- Application performance and scalability.

A backend usually runs on a server and communicates with frontend applications through APIs.

## 1.2 Frontend vs Backend

| Frontend | Backend |
|---|---|
| User interface | Server-side logic |
| Displays information | Processes information |
| Handles user interactions | Handles business operations |
| React, Vue, Angular | Node.js, Django, Spring Boot |
| Calls APIs | Provides APIs |
| Browser or mobile application | Server and database |

### Example: Login System

When a user logs in:

1. The frontend displays a login form.
2. The user enters an email and password.
3. The frontend sends the credentials to the backend.
4. The backend validates the input.
5. The backend finds the user in the database.
6. The backend verifies the password.
7. The backend creates an authenticated session or token.
8. The frontend receives the authentication result.

The backend is responsible for securely checking the credentials. The frontend must never be trusted to decide whether someone is authenticated.

## 1.3 Responsibilities of a Backend Engineer

A backend engineer should understand:

- Programming fundamentals.
- HTTP and networking.
- REST API design.
- Databases and SQL.
- Data structures and algorithms.
- Authentication and security.
- Testing and debugging.
- Application architecture.
- Deployment and DevOps.
- Performance and scalability.
- Distributed systems.

---

# 2. How the Web Works

## 2.1 Client-Server Architecture

The client is the application that requests information.

The server receives the request, processes it, and sends back a response.

```text
+------------------+
|      Client      |
|  Browser / App   |
+--------+---------+
         |
         | HTTP Request
         v
+------------------+
|      Server      |
|   Backend API    |
+--------+---------+
         |
         | SQL Query
         v
+------------------+
|     Database     |
|    PostgreSQL    |
+------------------+
         |
         | Query Result
         v
+------------------+
|      Server      |
| Processes Data   |
+--------+---------+
         |
         | HTTP Response
         v
+------------------+
|      Client      |
| Displays Result  |
+------------------+
```

### Explanation

- **Client:** Sends requests.
- **Server:** Executes application logic.
- **API:** Defines how applications communicate.
- **Database:** Stores persistent information.
- **Response:** Returns the requested result or an error.

## 2.2 What Is DNS?

DNS stands for Domain Name System.

It converts a domain name into an IP address.

Example:

```text
example.com
     |
     v
DNS Lookup
     |
     v
93.184.216.34
```

Computers use IP addresses to communicate over networks.

## 2.3 What Is an IP Address?

An IP address identifies a device or network interface on an IP network.

Examples:

```text
IPv4: 192.168.1.1

IPv6: 2001:db8::1
```

## 2.4 What Is a Port?

A port identifies a particular application or service on a computer.

Examples:

| Port | Common Usage |
|---|---|
| 80 | HTTP |
| 443 | HTTPS |
| 3000 | Common development server |
| 5432 | PostgreSQL |
| 6379 | Redis |
| 27017 | MongoDB |

These are common defaults, not mandatory port assignments.

## 2.5 What Is HTTPS?

HTTPS is HTTP protected by TLS encryption.

It helps protect data while it travels between a client and a server.

Use HTTPS for production applications, especially when transmitting passwords, authentication credentials, or personal information.

---

# 3. HTTP and REST APIs

## 3.1 What Is HTTP?

HTTP stands for Hypertext Transfer Protocol.

It defines how clients and servers exchange requests and responses.

A request commonly contains:

- HTTP method.
- URL.
- Headers.
- Optional body.

Example:

```http
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json

{
  "name": "John",
  "email": "john@example.com"
}
```

The server processes the request and returns a response.

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "123",
  "name": "John",
  "email": "john@example.com"
}
```

## 3.2 HTTP Methods

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve data | GET /users |
| POST | Create data | POST /users |
| PUT | Replace a resource | PUT /users/1 |
| PATCH | Partially update a resource | PATCH /users/1 |
| DELETE | Delete a resource | DELETE /users/1 |

### GET Example

```http
GET /api/users
```

Retrieve a list of users.

### POST Example

```http
POST /api/users
Content-Type: application/json

{
  "name": "Alex"
}
```

Create a user.

### PUT Example

```http
PUT /api/users/1
Content-Type: application/json

{
  "name": "Alex",
  "email": "alex@example.com"
}
```

Replace the resource representation.

### PATCH Example

```http
PATCH /api/users/1
Content-Type: application/json

{
  "name": "Alex Smith"
}
```

Update selected fields.

### DELETE Example

```http
DELETE /api/users/1
```

Delete the user.

## 3.3 HTTP Status Codes

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted for processing |
| 204 | No Content |
| 301 | Moved Permanently |
| 304 | Not Modified |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |

### Example

```javascript
res.status(200).json({
  message: "Users retrieved successfully"
});
```

## 3.4 What Is REST?

REST stands for Representational State Transfer.

It is an architectural style for designing network-based APIs.

REST APIs commonly use:

- Resources identified by URLs.
- Standard HTTP methods.
- Stateless requests.
- Consistent response formats.
- Appropriate HTTP status codes.

Example resource endpoints:

```text
GET     /api/v1/users
GET     /api/v1/users/:id
POST    /api/v1/users
PATCH   /api/v1/users/:id
DELETE  /api/v1/users/:id
```

## 3.5 What Is Statelessness?

A stateless API does not depend on hidden request-specific memory stored in a particular server instance.

Each request must contain enough information for the server to process it, including authentication information when required.

This makes it easier to distribute requests across multiple backend instances.

---

# 4. Backend Development Environment

## 4.1 Recommended Technologies

This guide uses the following technologies:

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| TypeScript | Static type checking |
| Express.js | Backend web framework |
| PostgreSQL | Relational database |
| SQL | Database query language |
| Zod | Input validation |
| Redis | Caching and temporary data |
| Docker | Containerization |
| Vitest | Testing |
| Git | Version control |

## 4.2 Install Required Tools

Install:

- Node.js.
- npm.
- Visual Studio Code.
- Git.
- PostgreSQL.
- Docker Desktop.
- Postman or Insomnia.

Check your installations:

```bash
node --version
npm --version
git --version
docker --version
```

## 4.3 Create a Backend Project

```bash
mkdir backend-engineering
cd backend-engineering

npm init -y
```

Install dependencies:

```bash
npm install express cors helmet dotenv pg zod
```

Install development dependencies:

```bash
npm install -D typescript tsx @types/node @types/express @types/cors @types/pg vitest
```

Initialize TypeScript:

```bash
npx tsc --init
```

## 4.4 package.json

Configure the project:

```json
{
  "name": "backend-engineering",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "build": "tsc -p tsconfig.json",
    "start": "node dist/server.js",
    "typecheck": "tsc --noEmit",
    "test": "vitest run"
  }
}
```

The installation commands above add the dependencies to this file.

## 4.5 tsconfig.json

Configure TypeScript:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "src",
    "outDir": "dist",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "noUncheckedIndexedAccess": true
  },
  "include": ["src/**/*.ts"],
  "exclude": ["node_modules", "dist"]
}
```

### Explanation

- `target`: JavaScript language version.
- `module`: Uses Node.js-compatible ES modules.
- `rootDir`: Source code directory.
- `outDir`: Compiled JavaScript directory.
- `strict`: Enables strict type checking.
- `esModuleInterop`: Improves compatibility with CommonJS packages.
- `noUncheckedIndexedAccess`: Makes indexed values safer to use.

---

# 5. JavaScript and TypeScript Fundamentals

Before learning backend frameworks, understand the programming language.

## 5.1 Variables

```typescript
let username: string = "Alex";

const age: number = 25;

let isActive: boolean = true;

console.log(username);
console.log(age);
console.log(isActive);
```

### Explanation

- `let` declares a variable that can be reassigned.
- `const` declares a variable that cannot be reassigned.
- `string` represents text.
- `number` represents numeric values.
- `boolean` represents `true` or `false`.

## 5.2 Functions

```typescript
function add(a: number, b: number): number {
  return a + b;
}

const result = add(10, 20);

console.log(result);
```

Output:

```text
30
```

A function receives input, performs an operation, and returns a result.

## 5.3 Arrow Functions

```typescript
const multiply = (a: number, b: number): number => {
  return a * b;
};

console.log(multiply(5, 4));
```

## 5.4 Objects

```typescript
type User = {
  id: number;
  name: string;
  email: string;
};

const user: User = {
  id: 1,
  name: "Alex",
  email: "alex@example.com"
};

console.log(user.name);
```

Objects are used frequently to represent application data.

## 5.5 Arrays

```typescript
const users: string[] = [
  "Alex",
  "John",
  "David"
];

users.push("Sarah");

console.log(users);
```

## 5.6 Classes

```typescript
class User {
  constructor(
    public name: string,
    public email: string
  ) {}

  introduce(): string {
    return `My name is ${this.name}`;
  }
}

const user = new User("Alex", "alex@example.com");

console.log(user.introduce());
```

Classes can organize related data and behavior.

## 5.7 Interfaces

```typescript
interface Product {
  id: number;
  name: string;
  price: number;
}

function displayProduct(product: Product): void {
  console.log(product.name);
  console.log(product.price);
}

const product: Product = {
  id: 1,
  name: "Laptop",
  price: 1200
};

displayProduct(product);
```

An interface describes the expected structure of an object.

## 5.8 Generics

```typescript
function getFirst<T>(items: T[]): T | undefined {
  return items[0];
}

const numbers = [10, 20, 30];
const names = ["Alex", "John", "David"];

console.log(getFirst(numbers));
console.log(getFirst(names));
```

Generics allow reusable code while preserving type information.

## 5.9 Optional Properties

```typescript
interface UserProfile {
  name: string;
  email: string;
  phone?: string;
}

const user: UserProfile = {
  name: "Alex",
  email: "alex@example.com"
};
```

The `?` means a property is optional.

## 5.10 Async and Await

Backend applications frequently wait for databases, files, and external APIs.

Use asynchronous functions for these operations.

```typescript
function wait(): Promise<string> {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("Operation completed");
    }, 1000);
  });
}

async function main(): Promise<void> {
  console.log("Starting");

  const result = await wait();

  console.log(result);
}

main().catch(console.error);
```

### Explanation

- `Promise` represents a future result.
- `async` declares an asynchronous function.
- `await` waits for a Promise to settle.
- `resolve` completes a Promise successfully.
- `setTimeout` schedules a callback.

### Why Is This Important?

Database queries and network requests should not block the entire application while waiting for results.

---

# 6. Node.js Fundamentals

## 6.1 What Is Node.js?

Node.js is a JavaScript runtime that allows JavaScript to run outside the browser.

It is commonly used to create:

- REST APIs.
- Authentication systems.
- Real-time applications.
- Microservices.
- Command-line tools.
- Backend services.
- WebSocket servers.

## 6.2 What Is npm?

npm is the package manager commonly used with Node.js.

It installs and manages third-party packages.

```bash
npm install express
```

Install a package.

```bash
npm install -D typescript
```

Install a development dependency.

```bash
npm uninstall express
```

Remove a package.

```bash
npm update
```

Update dependencies within their declared version ranges.

## 6.3 Node.js HTTP Server

You can create a server without Express.

Create `server.js`:

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
  res.writeHead(200, {
    "Content-Type": "application/json"
  });

  res.end(JSON.stringify({
    message: "Hello from Node.js"
  }));
});

server.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

Run:

```bash
node server.js
```

Open:

```text
http://localhost:3000
```

## 6.4 Node.js Event Loop

Node.js uses an event loop to coordinate asynchronous operations.

This allows a Node.js application to handle many I/O operations without creating a separate JavaScript thread for every request.

Example:

```javascript
console.log("First");

setTimeout(() => {
  console.log("Second");
}, 0);

console.log("Third");
```

Output:

```text
First
Third
Second
```

The timer callback runs after the current synchronous code finishes.

### Important Concepts

- Call stack.
- Event loop.
- Callback queue.
- Promises.
- Microtasks.
- Timers.
- Non-blocking I/O.

### Important Warning

Node.js can handle I/O-heavy workloads effectively, but CPU-heavy operations can block the event loop.

For expensive CPU operations, consider worker threads, separate processes, or background worker services.

---

# 7. Express.js Fundamentals

## 7.1 What Is Express.js?

Express is a web framework for Node.js.

It provides tools for:

- HTTP routing.
- Middleware.
- Request handling.
- Response handling.
- API development.
- Error management.

## 7.2 Create Your First Express Server

Create `src/server.ts`:

```typescript
import express from "express";

const app = express();

app.use(express.json());

app.get("/", (_req, res) => {
  res.json({
    message: "Backend API is running"
  });
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

Run:

```bash
npm run dev
```

## 7.3 Routes

Routes define how your server responds to URLs and HTTP methods.

```typescript
import { Router } from "express";

const router = Router();

router.get("/", (_req, res) => {
  res.json({
    message: "Get all users"
  });
});

router.post("/", (_req, res) => {
  res.json({
    message: "Create user"
  });
});

router.get("/:id", (req, res) => {
  res.json({
    userId: req.params.id
  });
});

export default router;
```

## 7.4 Middleware

Middleware is a function that can inspect or modify a request, send a response, or pass control to the next middleware.

Example:

```typescript
import express, { Request, Response, NextFunction } from "express";

const app = express();

function logger(
  req: Request,
  _res: Response,
  next: NextFunction
): void {
  console.log(`${req.method} ${req.url}`);

  next();
}

app.use(logger);

app.get("/", (_req, res) => {
  res.send("Hello World");
});

app.listen(3000);
```

### Explanation

- `req`: Incoming request.
- `res`: Outgoing response.
- `next`: Passes control to the next middleware.

Common middleware:

- Authentication.
- Request logging.
- Validation.
- Rate limiting.
- CORS.
- Security headers.
- Error handling.

## 7.5 Request Data

Express provides several ways to receive request information.

### URL Parameters

```typescript
app.get("/users/:id", (req, res) => {
  res.json({
    id: req.params.id
  });
});
```

Request:

```text
GET /users/123
```

Result:

```json
{
  "id": "123"
}
```

### Query Parameters

```typescript
app.get("/users", (req, res) => {
  res.json({
    search: req.query.search
  });
});
```

Request:

```text
GET /users?search=alex
```

### Request Body

```typescript
app.use(express.json());

app.post("/users", (req, res) => {
  res.json({
    received: req.body
  });
});
```

Request body:

```json
{
  "name": "Alex"
}
```

---

# 8. REST API Development

A good API should have predictable routes, consistent responses, and appropriate status codes.

## 8.1 CRUD Operations

CRUD means:

- Create.
- Read.
- Update.
- Delete.

Example user API:

| Operation | Method | Endpoint |
|---|---|---|
| Create user | POST | `/api/users` |
| Get users | GET | `/api/users` |
| Get one user | GET | `/api/users/:id` |
| Update user | PATCH | `/api/users/:id` |
| Delete user | DELETE | `/api/users/:id` |

## 8.2 Consistent Response Structure

Successful response:

```json
{
  "data": {
    "id": "123",
    "name": "Alex"
  }
}
```

Error response:

```json
{
  "error": {
    "message": "User not found"
  }
}
```

Pagination response:

```json
{
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "totalPages": 5
  }
}
```

Consistency makes APIs easier to use and maintain.

## 8.3 API Versioning

Version your APIs so that existing clients can continue using older contracts when breaking changes are introduced.

Example:

```text
/api/v1/users
/api/v2/users
```

Do not create a new version for every minor improvement. Version changes should be managed deliberately.

---

# 9. Input Validation and Error Handling

## 9.1 Why Validate Input?

Never trust data received from a client.

Users may send:

- Missing fields.
- Invalid email addresses.
- Unexpected data types.
- Empty strings.
- Extremely large values.
- Unexpected object properties.

Validation protects application logic and helps produce useful error messages.

## 9.2 Zod Validation

Create a schema:

```typescript
import { z } from "zod";

export const userSchema = z.object({
  name: z.string().trim().min(2).max(100),
  email: z.string().email(),
  age: z.number().int().min(18).optional()
});

export type UserInput = z.infer<typeof userSchema>;
```

Validate data:

```typescript
const result = userSchema.safeParse({
  name: "Alex",
  email: "alex@example.com",
  age: 25
});

if (!result.success) {
  console.log(result.error.issues);
} else {
  console.log(result.data);
}
```

### Explanation

- `z.string()`: Requires text.
- `trim()`: Removes surrounding whitespace.
- `min()`: Defines the minimum length or value.
- `max()`: Defines the maximum length or value.
- `email()`: Checks email format.
- `optional()`: Allows a missing field.
- `safeParse()`: Returns a success or failure result.

## 9.3 Centralized Error Handling

Instead of writing different error responses in every route, create one error handler.

Create `src/errors/app-error.ts`:

```typescript
export class AppError extends Error {
  constructor(
    public readonly statusCode: number,
    message: string
  ) {
    super(message);
    this.name = "AppError";
    Object.setPrototypeOf(this, new.target.prototype);
  }
}
```

Create `src/middleware/error-handler.ts`:

```typescript
import type { ErrorRequestHandler } from "express";
import { ZodError } from "zod";
import { AppError } from "../errors/app-error.js";

export const errorHandler: ErrorRequestHandler = (
  error,
  _req,
  res,
  _next
) => {
  if (error instanceof ZodError) {
    res.status(400).json({
      error: {
        message: "Validation failed",
        details: error.issues.map((issue) => ({
          path: issue.path.join("."),
          message: issue.message
        }))
      }
    });

    return;
  }

  if (error instanceof AppError) {
    res.status(error.statusCode).json({
      error: {
        message: error.message
      }
    });

    return;
  }

  console.error(error);

  res.status(500).json({
    error: {
      message: "Internal server error"
    }
  });
};
```

### Important

Never send database credentials, stack traces, internal paths, or confidential information to production clients.

---

# 10. Database Engineering

## 10.1 What Is a Database?

A database stores and organizes information so that an application can retrieve and update it.

Examples:

- User accounts.
- Products.
- Orders.
- Messages.
- Payments.
- Inventory.
- Transactions.

## 10.2 Types of Databases

### Relational Databases

Examples:

- PostgreSQL.
- MySQL.
- Microsoft SQL Server.
- SQLite.

They organize data into tables and use relationships.

### NoSQL Databases

Examples:

- MongoDB.
- Redis.
- Cassandra.
- DynamoDB.

They use different data models depending on the database.

## 10.3 What Is a Table?

A table stores records organized into rows and columns.

Example:

**users**

| id | name | email |
|---|---|---|
| 1 | Alex | alex@example.com |
| 2 | John | john@example.com |

- Row: One record.
- Column: One field.
- Primary key: Unique record identifier.
- Foreign key: Reference to another table.

## 10.4 Primary Key

A primary key uniquely identifies each record.

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL
);
```

## 10.5 Foreign Key

A foreign key connects related tables.

```sql
CREATE TABLE posts (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    user_id BIGINT NOT NULL,
    CONSTRAINT fk_posts_user
        FOREIGN KEY (user_id)
        REFERENCES users(id)
);
```

Each post belongs to a user.

## 10.6 Database Relationships

### One-to-One

One user has one profile.

```text
User 1 -------- 1 Profile
```

### One-to-Many

One user has many posts.

```text
User 1 -------- N Posts
```

### Many-to-Many

Many students can join many courses.

```text
Students N -------- N Courses
```

A junction table is commonly used to implement a many-to-many relationship.

```sql
CREATE TABLE student_courses (
    student_id BIGINT NOT NULL REFERENCES students(id),
    course_id BIGINT NOT NULL REFERENCES courses(id),
    PRIMARY KEY (student_id, course_id)
);
```

## 10.7 Database Normalization

Normalization organizes relational data to reduce unnecessary duplication and update problems.

Important concepts:

- First Normal Form (1NF).
- Second Normal Form (2NF).
- Third Normal Form (3NF).

For example, instead of storing repeated course information in every student record, place courses in their own table and connect them through a junction table.

Normalization is useful, but some systems intentionally denormalize data for performance.

---

# 11. SQL and PostgreSQL

## 11.1 Create a Database

```sql
CREATE DATABASE backend_db;
```

Connect to the database using your PostgreSQL client.

## 11.2 Create a Table

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## 11.3 Insert Data

```sql
INSERT INTO users (name, email)
VALUES ('Alex', 'alex@example.com');
```

## 11.4 Select Data

```sql
SELECT * FROM users;
```

Select specific columns:

```sql
SELECT id, name, email
FROM users;
```

## 11.5 Update Data

```sql
UPDATE users
SET name = 'Alex Smith'
WHERE id = '00000000-0000-0000-0000-000000000001';
```

Always use an appropriate `WHERE` condition when updating selected records.

## 11.6 Delete Data

```sql
DELETE FROM users
WHERE id = '00000000-0000-0000-0000-000000000001';
```

## 11.7 Filtering

```sql
SELECT *
FROM users
WHERE name = 'Alex';
```

Use multiple conditions:

```sql
SELECT *
FROM users
WHERE name = 'Alex'
AND email = 'alex@example.com';
```

## 11.8 Sorting

```sql
SELECT *
FROM users
ORDER BY created_at DESC;
```

- `ASC`: Ascending.
- `DESC`: Descending.

## 11.9 Pagination

```sql
SELECT *
FROM users
ORDER BY created_at DESC
LIMIT 10 OFFSET 20;
```

This returns up to ten rows after skipping the first twenty.

For very large datasets, keyset pagination can be more efficient than large offsets.

## 11.10 Joins

A JOIN combines related data from different tables.

```sql
SELECT
    users.name,
    posts.title
FROM users
INNER JOIN posts
    ON users.id = posts.user_id;
```

Common join types:

| Join | Purpose |
|---|---|
| INNER JOIN | Matching rows from both sides |
| LEFT JOIN | All left-side rows and matches |
| RIGHT JOIN | All right-side rows and matches |
| FULL JOIN | All rows from both sides |

## 11.11 Indexes

Indexes help databases locate records more efficiently.

```sql
CREATE INDEX idx_users_email
ON users(email);
```

Indexes can improve reads but add storage and write overhead.

Do not create indexes on every column. Index according to actual query patterns.

## 11.12 Transactions

Transactions allow related database operations to succeed or fail together.

Important SQL commands:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

To undo operations:

```sql
ROLLBACK;
```

### ACID Properties

| Property | Meaning |
|---|---|
| Atomicity | All operations succeed or none do |
| Consistency | Data follows defined rules |
| Isolation | Concurrent transactions are controlled |
| Durability | Committed data persists |

---

# 12. Backend Architecture

A backend project should be organized so that different responsibilities are separated.

## 12.1 Layered Architecture

A common architecture:

```text
Client
  |
  v
Routes
  |
  v
Middleware
  |
  v
Controller
  |
  v
Service
  |
  v
Repository
  |
  v
Database
```

### Routes

Define available endpoints.

### Middleware

Handles cross-cutting behavior such as validation, authentication, and logging.

### Controller

Handles HTTP requests and responses.

### Service

Contains business rules and application workflows.

### Repository

Handles database operations.

### Database

Stores persistent information.

## 12.2 Example Folder Structure

```text
src/
├── config/
│   └── env.ts
│
├── db/
│   └── pool.ts
│
├── errors/
│   └── app-error.ts
│
├── middleware/
│   ├── error-handler.ts
│   └── not-found.ts
│
├── modules/
│   └── tasks/
│       ├── task.controller.ts
│       ├── task.repository.ts
│       ├── task.routes.ts
│       ├── task.schemas.ts
│       └── task.service.ts
│
├── app.ts
└── server.ts

db/
└── schema.sql
```

## 12.3 Why Separate Controllers and Services?

Poor structure:

```typescript
app.post("/users", async (req, res) => {
  // Validation
  // Database query
  // Business rules
  // Error handling
  // Response
});
```

This becomes difficult to maintain as an application grows.

Better structure:

```typescript
// Controller
const user = await userService.createUser(input);

// Service
const user = await userRepository.create(input);

// Repository
const result = await pool.query(
  "INSERT INTO users (name) VALUES ($1) RETURNING *",
  [name]
);
```

Each layer has a clear responsibility.

---

# 13. Authentication and Authorization

## 13.1 What Is Authentication?

Authentication determines who a user is.

Examples:

- Email and password.
- One-time password.
- Social login.
- Passkeys.
- Multi-factor authentication.

## 13.2 What Is Authorization?

Authorization determines what an authenticated user is allowed to do.

Example:

```text
Admin:
- Create users
- Delete users
- View reports

Normal user:
- View own profile
- Update own profile
```

Authentication answers:

> Who are you?

Authorization answers:

> What are you allowed to do?

## 13.3 Password Hashing

Never store passwords as plain text.

Use a dedicated password-hashing algorithm such as Argon2id.

Install:

```bash
npm install argon2
```

Create `password.ts`:

```typescript
import argon2 from "argon2";

export async function hashPassword(
  password: string
): Promise<string> {
  return argon2.hash(password, {
    type: argon2.argon2id
  });
}

export async function verifyPassword(
  storedHash: string,
  password: string
): Promise<boolean> {
  return argon2.verify(storedHash, password);
}
```

Example:

```typescript
const password = "StrongPassword123!";

const hashedPassword = await hashPassword(password);

const isValid = await verifyPassword(
  hashedPassword,
  password
);

console.log(isValid);
```

The stored hash is not the original password.

## 13.4 Session-Based Authentication

The server stores a session record and sends the client a session identifier, commonly through a secure cookie.

Typical process:

```text
Login
  |
  v
Verify Credentials
  |
  v
Create Session
  |
  v
Set Secure Cookie
  |
  v
Client Sends Cookie
  |
  v
Server Validates Session
```

Sessions should expire and be invalidated when appropriate.

## 13.5 JWT Authentication

JWT stands for JSON Web Token.

A JWT can carry signed claims that a server verifies.

A token commonly contains:

- Subject identifier.
- Issuer.
- Expiration time.
- Other necessary claims.

Example structure:

```text
Header.Payload.Signature
```

Important security practices:

- Use strong signing keys.
- Verify the signature.
- Validate the issuer and audience when applicable.
- Check token expiration.
- Keep access tokens short-lived.
- Protect refresh tokens.
- Never store secrets inside the token payload.

A signed JWT is not automatically encrypted. Its payload may be readable.

## 13.6 Role-Based Access Control

RBAC means Role-Based Access Control.

Example:

```typescript
type Role = "ADMIN" | "USER";

interface AuthenticatedUser {
  id: string;
  role: Role;
}

function hasAdminAccess(user: AuthenticatedUser): boolean {
  return user.role === "ADMIN";
}
```

In a real Express application, authorization should be performed by middleware or service-level policies after authentication.

---

# 14. Backend Security

Security must be designed into the application.

## 14.1 SQL Injection

Unsafe code:

```typescript
const query =
  `SELECT * FROM users WHERE email = '${email}'`;
```

User-controlled input is inserted directly into SQL.

Safer code:

```typescript
const result = await pool.query(
  "SELECT * FROM users WHERE email = $1",
  [email]
);
```

Use parameterized queries.

## 14.2 CORS

CORS stands for Cross-Origin Resource Sharing.

It controls which browser origins can make certain cross-origin requests to your server.

```typescript
import cors from "cors";

app.use(cors({
  origin: ["http://localhost:5173"]
}));
```

Use an explicit list of permitted origins in production.

CORS is not an authentication or authorization mechanism.

## 14.3 Helmet

Helmet adds security-related HTTP headers.

```typescript
import helmet from "helmet";

app.use(helmet());
```

## 14.4 Rate Limiting

Rate limiting restricts how frequently a client can make requests.

Install:

```bash
npm install express-rate-limit
```

Example:

```typescript
import rateLimit from "express-rate-limit";

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 100,
  standardHeaders: "draft-8",
  legacyHeaders: false
});

app.use("/api", limiter);
```

This example applies a limit of 100 requests per 15-minute window per client key as configured by the middleware.

For distributed deployments, use an appropriate shared store so that limits are consistent across server instances.

## 14.5 Environment Variables

Never hardcode secrets.

Create `.env`:

```env
PORT=3000
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/backend_db
JWT_SECRET=replace_with_a_secure_secret
```

Load variables using:

```typescript
import "dotenv/config";

console.log(process.env.PORT);
```

Never commit real `.env` files to GitHub.

## 14.6 Security Checklist

- Validate all incoming input.
- Use parameterized SQL.
- Hash passwords securely.
- Use HTTPS in production.
- Protect cookies with appropriate flags.
- Implement authentication and authorization.
- Rate-limit sensitive endpoints.
- Restrict CORS origins.
- Store secrets outside source code.
- Keep dependencies updated.
- Avoid exposing internal errors.
- Apply least-privilege database permissions.
- Back up important data.
- Monitor suspicious activity.

---

# 15. Testing Backend Applications

Testing verifies that the application behaves as expected.

## 15.1 Types of Testing

| Test Type | Purpose |
|---|---|
| Unit Test | Test individual functions |
| Integration Test | Test components working together |
| API Test | Test HTTP endpoints |
| End-to-End Test | Test complete workflows |
| Load Test | Test behavior under traffic |
| Security Test | Find security weaknesses |

## 15.2 Unit Testing with Vitest

Create a test:

```typescript
import { describe, expect, it } from "vitest";

function add(a: number, b: number): number {
  return a + b;
}

describe("add", () => {
  it("adds two numbers", () => {
    expect(add(2, 3)).toBe(5);
  });
});
```

Run:

```bash
npm test
```

## 15.3 Integration Testing

An integration test checks that multiple components work together.

For example:

```text
HTTP Request
   |
   v
Express Route
   |
   v
Controller
   |
   v
Service
   |
   v
Repository
   |
   v
Test Database
```

Use a separate test database and clean it between tests.

## 15.4 API Testing

You can use:

- Postman.
- Insomnia.
- Supertest.
- REST Client.

Test:

- Successful requests.
- Missing fields.
- Invalid values.
- Unauthorized requests.
- Missing resources.
- Database failures.
- Duplicate records.

## 15.5 Example Unit Test for Validation

Create `tests/task-schemas.test.ts`:

```typescript
import { describe, expect, it } from "vitest";
import {
  createTaskSchema,
  updateTaskSchema
} from "../src/modules/tasks/task.schemas.js";

describe("Task schemas", () => {
  it("accepts a valid task", () => {
    const result = createTaskSchema.safeParse({
      title: "Learn backend engineering"
    });

    expect(result.success).toBe(true);
  });

  it("rejects an empty title", () => {
    const result = createTaskSchema.safeParse({
      title: "   "
    });

    expect(result.success).toBe(false);
  });

  it("rejects an empty update", () => {
    const result = updateTaskSchema.safeParse({});

    expect(result.success).toBe(false);
  });
});
```

---

# 16. Caching and Redis

## 16.1 What Is Caching?

Caching stores frequently accessed data temporarily so that applications can retrieve it faster.

Without caching:

```text
Client
  |
  v
Backend
  |
  v
Database
  |
  v
Response
```

With caching:

```text
Client
  |
  v
Backend
  |
  v
Redis Cache
  |
  +---- Cache Hit ----> Response
  |
  +---- Cache Miss ---> Database
                             |
                             v
                         Store Cache
```

## 16.2 What Is Redis?

Redis is an in-memory data store commonly used for:

- Caching.
- Session storage.
- Rate limiting.
- Temporary data.
- Distributed coordination.
- Queue-related infrastructure.

## 16.3 Redis Example

Install:

```bash
npm install redis
```

Create `redis-client.ts`:

```typescript
import { createClient } from "redis";

export const redis = createClient({
  url: process.env.REDIS_URL
});

redis.on("error", (error) => {
  console.error("Redis error:", error);
});

export async function connectRedis(): Promise<void> {
  if (!redis.isOpen) {
    await redis.connect();
  }
}
```

## 16.4 Store Cached Data

```typescript
await redis.set(
  "user:123",
  JSON.stringify({
    id: "123",
    name: "Alex"
  }),
  {
    EX: 60
  }
);
```

`EX: 60` means the key expires after 60 seconds.

## 16.5 Retrieve Cached Data

```typescript
const cached = await redis.get("user:123");

if (cached !== null) {
  const user = JSON.parse(cached);

  console.log(user);
}
```

## 16.6 Cache Invalidation

When the original data changes, cached data may become outdated.

For example:

```typescript
await redis.del("user:123");
```

Remove the cached value after updating the user.

Cache invalidation must be considered when designing any caching system.

---

# 17. Background Jobs and Message Queues

## 17.1 What Is a Background Job?

A background job is work performed outside the immediate request-response cycle.

Examples:

- Sending emails.
- Processing images.
- Generating reports.
- Sending notifications.
- Importing large files.
- Processing payments through external providers.

## 17.2 Why Use a Queue?

Without a queue:

```text
Client
  |
  v
Backend
  |
  +---- Save Data
  |
  +---- Send Email
  |
  +---- Generate Report
  |
  v
Response
```

The client may wait for all operations to finish.

With a background queue:

```text
Client
  |
  v
Backend
  |
  +---- Save Data
  |
  +---- Add Job to Queue
             |
             v
        Background Worker
             |
             v
        Process Job
```

The backend can return before the background task finishes.

## 17.3 BullMQ Example

BullMQ is a Node.js job queue library commonly used with Redis.

Install:

```bash
npm install bullmq
```

Create a queue:

```typescript
import { Queue } from "bullmq";

const connection = {
  host: "localhost",
  port: 6379
};

export const emailQueue = new Queue("email", {
  connection
});
```

Add a job:

```typescript
await emailQueue.add(
  "welcome-email",
  {
    userId: "123",
    email: "alex@example.com"
  },
  {
    attempts: 3,
    backoff: {
      type: "exponential",
      delay: 1000
    }
  }
);
```

Create a worker:

```typescript
import { Worker } from "bullmq";

const worker = new Worker(
  "email",
  async (job) => {
    console.log("Processing:", job.name);

    const { email } = job.data;

    // Call an email provider here.
    console.log(`Send email to ${email}`);
  },
  {
    connection
  }
);

worker.on("completed", (job) => {
  console.log(`Job ${job.id} completed`);
});

worker.on("failed", (job, error) => {
  console.error("Job failed:", job?.id, error);
});
```

Production workers should include appropriate retries, timeouts, monitoring, and idempotent job handling.

---

# 18. Real-Time Backend Systems

## 18.1 What Is Real-Time Communication?

Real-time communication allows a server to send information to connected clients without requiring each client to repeatedly request updates.

Common applications:

- Chat applications.
- Live notifications.
- Online gaming.
- Collaboration tools.
- Live dashboards.
- Delivery tracking.

## 18.2 WebSockets

WebSockets provide a persistent, bidirectional communication channel between a client and a server.

Traditional HTTP:

```text
Client ---- Request ----> Server
Client <--- Response ---- Server
```

WebSocket:

```text
Client <====== Persistent Connection ======> Server

Client <---------- Message ---------------- Server
Client ----------- Message ---------------> Server
```

## 18.3 WebSocket Concepts

Understand:

- Connection.
- Handshake.
- Events.
- Messages.
- Rooms.
- Reconnection.
- Heartbeats.
- Authentication.
- Connection cleanup.

## 18.4 Socket.IO Example

Install:

```bash
npm install socket.io socket.io-client
```

Backend:

```typescript
import { createServer } from "node:http";
import express from "express";
import { Server } from "socket.io";

const app = express();

const httpServer = createServer(app);

const io = new Server(httpServer, {
  cors: {
    origin: "http://localhost:5173"
  }
});

io.on("connection", (socket) => {
  console.log("User connected:", socket.id);

  socket.on("send-message", (message: string) => {
    io.emit("receive-message", message);
  });

  socket.on("disconnect", () => {
    console.log("User disconnected:", socket.id);
  });
});

httpServer.listen(3000, () => {
  console.log("Real-time server running");
});
```

Client:

```typescript
import { io } from "socket.io-client";

const socket = io("http://localhost:3000");

socket.on("connect", () => {
  console.log("Connected:", socket.id);
});

socket.emit("send-message", "Hello Server");

socket.on("receive-message", (message) => {
  console.log(message);
});
```

### Important

Socket.IO uses its own protocol and can use WebSocket as a transport. It is not interchangeable with a raw WebSocket implementation.

For a distributed real-time application, you must consider cross-instance message delivery, connection authentication, scaling, and shared presence data.

---

# 19. Docker and Containerization

## 19.1 What Is Docker?

Docker packages an application and its dependencies into a container.

A container provides a consistent application runtime across different environments.

## 19.2 Why Use Docker?

- Consistent environments.
- Easier deployment.
- Dependency isolation.
- Faster local setup.
- Reproducible builds.
- Easier collaboration.

## 19.3 Dockerfile

Create `Dockerfile`:

```dockerfile
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM node:22-alpine AS runtime

WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./

RUN npm ci --omit=dev && npm cache clean --force

COPY --from=build /app/dist ./dist

USER node

EXPOSE 3000

CMD ["node", "dist/server.js"]
```

This example expects a package lock file, generated by npm and committed to version control.

## 19.4 .dockerignore

```text
node_modules
dist
.env
.git
coverage
npm-debug.log
```

This prevents unnecessary local files from entering the Docker build context.

## 19.5 Docker Commands

Build:

```bash
docker build -t backend-api .
```

Run:

```bash
docker run -p 3000:3000 backend-api
```

List containers:

```bash
docker ps
```

Stop a container:

```bash
docker stop CONTAINER_ID
```

## 19.6 Docker Compose

Docker Compose helps manage multiple containers.

Create `docker-compose.yml`:

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: backend_guide
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./db/schema.sql:/docker-entrypoint-initdb.d/001-schema.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d backend_guide"]
      interval: 5s
      timeout: 5s
      retries: 10

  app:
    build: .
    environment:
      NODE_ENV: production
      PORT: 3000
      DATABASE_URL: postgresql://postgres:postgres@db:5432/backend_guide
      CORS_ORIGIN: http://localhost:5173
    ports:
      - "3000:3000"
    depends_on:
      db:
        condition: service_healthy

volumes:
  postgres_data:
```

Start:

```bash
docker compose up --build
```

Stop:

```bash
docker compose down
```

**Important:** This Compose example uses development credentials. Replace them with secure secrets before production use. The database initialization script runs when the database volume is first created. Changing that file does not automatically reapply it to an existing volume.

---

# 20. Deployment and CI/CD

## 20.1 What Is Deployment?

Deployment means making an application available in an environment where users or other services can access it.

Common deployment environments:

- Development.
- Testing.
- Staging.
- Production.

## 20.2 What Is CI/CD?

CI/CD stands for Continuous Integration and Continuous Delivery or Deployment.

A typical pipeline:

```text
Developer Pushes Code
        |
        v
GitHub Repository
        |
        v
Run Tests
        |
        v
Check TypeScript
        |
        v
Build Application
        |
        v
Deploy Application
        |
        v
Production
```

## 20.3 GitHub Actions

Create:

`.github/workflows/ci.yml`

```yaml
name: Backend CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Type Check
        run: npm run typecheck

      - name: Run Tests
        run: npm test

      - name: Build
        run: npm run build
```

This workflow checks the application when code is pushed or a pull request is opened against `main`.

A production deployment workflow should also handle secrets, environment approvals, migration execution, and rollback strategies.

## 20.4 Deployment Platforms

Examples:

- AWS.
- Microsoft Azure.
- Google Cloud.
- DigitalOcean.
- Render.
- Fly.io.

Learn at least one cloud platform well rather than trying to learn every platform at once.

---

# 21. Performance and Scalability

## 21.1 What Is Performance?

Performance describes how efficiently an application uses its resources and responds to requests.

Important measurements:

- Response time.
- Throughput.
- CPU usage.
- Memory usage.
- Database query time.
- Error rate.

## 21.2 What Is Latency?

Latency is the time taken for an operation or request to complete.

Example:

```text
Request Started
      |
      v
Database Query
      |
      v
Business Logic
      |
      v
Response Sent
```

If the database query takes too long, it can increase the total response time.

## 21.3 What Is Throughput?

Throughput measures how much work a system completes per unit of time.

Example:

```text
1,000 requests per second
```

## 21.4 Database Optimization

Common techniques:

- Add indexes based on queries.
- Avoid unnecessary queries.
- Use connection pooling.
- Retrieve only required columns.
- Use pagination.
- Analyze slow queries.
- Avoid N+1 query problems.

## 21.5 Connection Pooling

A connection pool maintains reusable database connections.

Instead of opening a new database connection for every request, the application borrows an existing connection from the pool.

Example:

```typescript
import { Pool } from "pg";

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000
});
```

The appropriate pool size depends on database capacity and the number of application instances.

## 21.6 Horizontal Scaling

Horizontal scaling means adding more application instances.

```text
             Load Balancer
             /     |     \
            /      |      \
           v       v       v
       Server 1 Server 2 Server 3
            \      |      /
             \     |     /
               Database
```

A horizontally scalable application should avoid relying on process-local state for information that must be shared across instances.

## 21.7 Vertical Scaling

Vertical scaling means increasing the resources of a machine.

Examples:

- More CPU.
- More RAM.
- Faster storage.

## 21.8 Load Balancing

A load balancer distributes incoming requests across available servers.

Common benefits:

- Better resource utilization.
- Higher availability.
- Improved ability to handle traffic.
- Easier horizontal scaling.

---

# 22. System Design

System design is the process of planning how different parts of an application work together.

## 22.1 Important System Design Components

Learn:

- Client-server architecture.
- Load balancers.
- API gateways.
- Databases.
- Caching.
- Message queues.
- Object storage.
- Replication.
- Partitioning.
- Microservices.
- Distributed transactions.
- Monitoring.

## 22.2 Design a URL Shortener

Requirements:

- Accept a long URL.
- Generate a short code.
- Store the relationship.
- Redirect users to the original URL.

Architecture:

```text
Client
  |
  v
API Gateway
  |
  v
URL Service
  |
  +-------> PostgreSQL
  |
  +-------> Redis
  |
  v
Redirect Response
```

Example database table:

```sql
CREATE TABLE short_urls (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    short_code VARCHAR(20) UNIQUE NOT NULL,
    original_url TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Create a short URL:

```text
POST /api/v1/urls

{
  "url": "https://example.com/articles/backend-engineering"
}
```

Example response:

```json
{
  "data": {
    "shortUrl": "https://short.example/abc123"
  }
}
```

Redirect:

```text
GET /abc123
```

The service looks up the short code and redirects the client.

Important design questions:

- How are short codes generated?
- How do you avoid duplicate codes?
- How do you handle high traffic?
- Can Redis cache popular URLs?
- How do you measure redirect activity?
- How do you prevent malicious URLs?

## 22.3 Microservices

Microservices divide an application into multiple independently deployable services.

Example:

```text
             API Gateway
                  |
       +----------+----------+
       |          |          |
       v          v          v
   User Service Order Service Payment Service
       |          |          |
       v          v          v
     Database   Database   Database
```

Advantages:

- Independent deployment.
- Service-specific scaling.
- Clear service ownership.

Disadvantages:

- More operational complexity.
- Network failures.
- Distributed tracing requirements.
- Data consistency challenges.
- More difficult local development.

Do not automatically choose microservices for every project. A well-structured modular monolith is often a better starting point.

## 22.4 Modular Monolith

A modular monolith is one deployable application organized into clearly separated modules.

Example:

```text
Application
├── Users Module
├── Authentication Module
├── Products Module
├── Orders Module
├── Payments Module
└── Notifications Module
```

It is often simpler to develop and maintain than multiple services while still encouraging good architectural boundaries.

---

# 23. Monitoring and Logging

## 23.1 What Is Logging?

Logging records what happens inside an application.

Example:

```typescript
console.log("Server started");
console.error("Database connection failed");
```

For production, use a structured logger rather than relying only on console statements.

Common tools include:

- Pino.
- Winston.

## 23.2 Log Levels

| Level | Purpose |
|---|---|
| Trace | Very detailed diagnostic information |
| Debug | Development diagnostics |
| Info | Normal application events |
| Warn | Something unexpected |
| Error | An operation failed |
| Fatal | Application cannot continue safely |

## 23.3 What Is Monitoring?

Monitoring collects information about the health and behavior of a running application.

Important metrics:

- Request count.
- Error count.
- Request latency.
- CPU usage.
- Memory usage.
- Database connections.
- Queue size.

## 23.4 Distributed Tracing

Distributed tracing follows one request as it travels through multiple services.

Example:

```text
Client Request
     |
     v
API Gateway
     |
     v
User Service
     |
     v
Order Service
     |
     v
Payment Service
```

A trace helps engineers understand where a request spent time and where a failure occurred.

Common observability tools include:

- OpenTelemetry.
- Prometheus.
- Grafana.
- Jaeger.

Never include passwords, access tokens, or other secrets in logs.

---

# 24. Advanced Backend Engineering Concepts

## 24.1 Database Replication

Replication copies data from one database server to another.

Common use cases:

- High availability.
- Read scaling.
- Disaster recovery.

Understand:

- Primary database.
- Replica database.
- Replication lag.
- Read consistency.
- Failover.

## 24.2 Database Sharding

Sharding divides data across multiple database nodes.

For example:

```text
Users 1 - 1,000,000
        |
        v
    Database A

Users 1,000,001 - 2,000,000
        |
        v
    Database B
```

Sharding can increase storage and workload capacity but makes queries and operations more complicated.

## 24.3 Idempotency

An operation is idempotent when repeating the same operation has the same intended effect as performing it once.

Example:

```http
PUT /api/users/123
```

Setting a user's address to the same value repeatedly should leave the resource in the same final state.

For payment or order-creation APIs, idempotency keys help prevent duplicate processing when clients retry requests.

## 24.4 Concurrency

Concurrency means multiple operations are in progress during overlapping periods.

Backend engineers must understand:

- Race conditions.
- Database locking.
- Transactions.
- Optimistic concurrency.
- Pessimistic concurrency.
- Deadlocks.

## 24.5 Race Condition Example

Imagine two requests attempt to purchase the last item.

```text
Request A reads stock = 1
Request B reads stock = 1

Request A purchases item
Request B purchases item

Final stock may become incorrect
```

A safer SQL update:

```sql
UPDATE products
SET stock = stock - 1
WHERE id = $1
AND stock > 0
RETURNING id, stock;
```

The application checks whether a row was returned.

If no row was returned, the product was unavailable.

This makes the stock check and update one database operation.

## 24.6 Database Locking

PostgreSQL supports row-level locking.

Example:

```sql
BEGIN;

SELECT *
FROM products
WHERE id = $1
FOR UPDATE;

UPDATE products
SET stock = stock - 1
WHERE id = $1
AND stock > 0;

COMMIT;
```

A transaction can hold locks while it works, preventing conflicting operations from modifying the locked row at the same time.

Use locking carefully because excessive locking can reduce concurrency.

## 24.7 Event-Driven Architecture

Event-driven architecture uses events to communicate that something happened.

Example:

```text
Order Created
     |
     v
Order Service
     |
     v
Publish OrderCreated Event
     |
     +------> Inventory Service
     |
     +------> Payment Service
     |
     +------> Notification Service
```

Learn:

- Event producers.
- Event consumers.
- Message brokers.
- Delivery guarantees.
- Retry handling.
- Duplicate events.
- Event ordering.

## 24.8 Eventual Consistency

In distributed systems, different services or replicas may not show exactly the same data at every moment.

They may converge to a consistent state after asynchronous updates finish.

This is called eventual consistency.

## 24.9 Saga Pattern

A saga manages a business transaction across multiple independent services through a sequence of local transactions.

If a later step fails, compensating operations may be executed to reverse earlier effects.

Example:

```text
Create Order
     |
     v
Reserve Inventory
     |
     v
Process Payment
     |
     v
Confirm Order
```

If payment fails, the system may release the reserved inventory and cancel the order.

## 24.10 Circuit Breaker

A circuit breaker helps prevent repeated calls to a service that is consistently failing.

Common states:

- Closed: Requests are allowed.
- Open: Requests are blocked temporarily.
- Half-open: A limited test request is allowed.

It helps reduce cascading failures across dependent services.

---

# 25. Practical Projects

Theory becomes useful when you build complete systems.

## Beginner Projects

### 1. User Management API

Features:

- Create user.
- Get users.
- Get user by ID.
- Update user.
- Delete user.
- PostgreSQL integration.

Technologies:

- Node.js.
- TypeScript.
- Express.
- PostgreSQL.

### 2. Notes API

Features:

- Create notes.
- Update notes.
- Delete notes.
- Search notes.
- Pagination.

### 3. Todo API

Features:

- Create tasks.
- Mark tasks complete.
- Filter tasks.
- Sort tasks.
- User ownership.

## Intermediate Projects

### 4. Authentication API

Features:

- Register.
- Login.
- Password hashing.
- Session or token authentication.
- Logout.
- Password reset.
- Role-based authorization.

### 5. E-Commerce Backend

Features:

- Users.
- Products.
- Categories.
- Shopping carts.
- Orders.
- Payments.
- Inventory.
- Order history.

### 6. File Upload API

Features:

- Upload files.
- Validate file type and size.
- Store files in object storage.
- Generate file URLs.
- Secure downloads.

### 7. Real-Time Chat Application

Features:

- User authentication.
- Conversations.
- Messages.
- WebSocket communication.
- Online presence.
- Message history.
- Read receipts.
- Notifications.

## Advanced Projects

### 8. Notification System

Features:

- Email notifications.
- Push notifications.
- Background jobs.
- Queues.
- Retry logic.
- Notification preferences.

### 9. URL Shortener

Features:

- Generate short URLs.
- Redirect.
- Track analytics.
- Redis cache.
- Expiration rules.

### 10. Distributed E-Commerce Platform

Features:

- API gateway.
- User service.
- Product service.
- Order service.
- Payment service.
- Message broker.
- Service monitoring.
- Distributed tracing.

---

# 26. Backend Engineer Roadmap

Follow this sequence instead of trying to learn everything at once.

## Level 1: Beginner

- [ ] Understand client-server architecture.
- [ ] Learn HTTP and HTTPS.
- [ ] Learn IP addresses, DNS, and ports.
- [ ] Learn JavaScript fundamentals.
- [ ] Learn TypeScript fundamentals.
- [ ] Understand Node.js.
- [ ] Learn npm.
- [ ] Build your first HTTP server.
- [ ] Learn Express.js.
- [ ] Understand routes and middleware.
- [ ] Build a basic REST API.

**Goal:** Build a working CRUD API.

## Level 2: Database and API Development

- [ ] Learn relational database concepts.
- [ ] Learn PostgreSQL.
- [ ] Learn SQL queries.
- [ ] Understand primary and foreign keys.
- [ ] Understand joins.
- [ ] Learn database normalization.
- [ ] Understand indexes.
- [ ] Learn transactions.
- [ ] Connect PostgreSQL to Node.js.
- [ ] Learn API validation.
- [ ] Implement centralized error handling.
- [ ] Implement pagination and filtering.

**Goal:** Build a complete API with database integration.

## Level 3: Intermediate

- [ ] Learn layered architecture.
- [ ] Understand controller-service-repository separation.
- [ ] Implement authentication.
- [ ] Implement authorization.
- [ ] Learn password hashing.
- [ ] Understand sessions and JWT.
- [ ] Learn API security.
- [ ] Write unit tests.
- [ ] Write integration tests.
- [ ] Learn Redis.
- [ ] Implement caching.
- [ ] Learn background jobs.
- [ ] Build a real-time application.

**Goal:** Build a secure application with tests and real-world functionality.

## Level 4: Advanced

- [ ] Learn Docker.
- [ ] Learn Docker Compose.
- [ ] Build CI pipelines.
- [ ] Deploy a production API.
- [ ] Learn load balancing.
- [ ] Understand horizontal scaling.
- [ ] Learn database replication.
- [ ] Understand concurrency.
- [ ] Learn message queues.
- [ ] Understand microservices.
- [ ] Learn event-driven architecture.
- [ ] Understand eventual consistency.
- [ ] Learn distributed tracing.
- [ ] Practice system design.

**Goal:** Design and operate reliable backend systems.

---

# 27. Best Practices

## 27.1 Code Quality

- Use clear naming.
- Use TypeScript strict mode.
- Keep functions focused.
- Avoid unnecessary duplication.
- Separate business logic from HTTP logic.
- Write reusable components.
- Document important decisions.
- Review code before merging.

## 27.2 API Design

- Use resource-based endpoints.
- Choose appropriate HTTP methods.
- Return meaningful status codes.
- Validate all incoming data.
- Implement pagination.
- Maintain consistent responses.
- Version breaking API changes.
- Document endpoints.

## 27.3 Database

- Design tables carefully.
- Use primary and foreign keys.
- Add appropriate constraints.
- Use parameterized queries.
- Use transactions for related operations.
- Index according to query patterns.
- Back up important data.
- Monitor slow queries.

## 27.4 Security

- Never store plain-text passwords.
- Never commit secrets.
- Validate all user input.
- Use HTTPS.
- Apply authorization checks.
- Use rate limiting.
- Protect sensitive endpoints.
- Keep dependencies updated.

## 27.5 Production Readiness

- Add structured logging.
- Monitor application health.
- Handle shutdown gracefully.
- Configure database connection pools.
- Create automated tests.
- Use CI/CD.
- Plan database migrations.
- Prepare backup and recovery procedures.
- Document deployment steps.

---

# 28. Glossary

| Term | Meaning |
|---|---|
| Backend | Server-side application logic |
| Frontend | User-facing application |
| API | Application Programming Interface |
| REST | Architectural style for network APIs |
| HTTP | Hypertext Transfer Protocol |
| HTTPS | HTTP secured with TLS |
| JSON | JavaScript Object Notation |
| DNS | Domain Name System |
| IP | Internet Protocol |
| TCP | Transmission Control Protocol |
| TLS | Transport Layer Security |
| CRUD | Create, Read, Update, Delete |
| SQL | Structured Query Language |
| ORM | Object-Relational Mapping |
| Database | Organized persistent data storage |
| Schema | Structure and rules for data |
| Index | Data structure that speeds up selected queries |
| Transaction | Group of database operations treated as a unit |
| Middleware | Function that processes a request in a pipeline |
| Authentication | Verifying identity |
| Authorization | Checking permissions |
| JWT | JSON Web Token |
| Session | Server-managed authenticated state |
| Cache | Temporary storage for faster retrieval |
| Redis | In-memory data store |
| Queue | Structure for holding work to be processed |
| Worker | Process that performs background jobs |
| WebSocket | Persistent bidirectional communication protocol |
| Docker | Containerization platform |
| CI/CD | Automated integration and delivery workflow |
| Load Balancer | Distributes requests across servers |
| Latency | Time taken by an operation |
| Throughput | Work completed per unit of time |
| Scalability | Ability to handle increased workload |
| Microservices | Independently deployable application services |
| Monolith | Application deployed as one main unit |
| Replication | Copying data between database servers |
| Sharding | Splitting data across database nodes |
| Idempotency | Repeating an operation without changing its intended effect |
| Observability | Understanding system behavior through telemetry |
| Distributed Tracing | Following requests across services |
| Eventual Consistency | Data converging to a consistent state over time |

---

# Final Learning Advice

Backend engineering is not only about writing API endpoints.

A professional backend engineer needs to understand how applications communicate, how databases work, how to protect information, how to test software, and how to keep services reliable under real-world traffic.

The best way to learn is to build projects in increasing levels of difficulty:

1. Start with a basic REST API.
2. Connect it to PostgreSQL.
3. Organize it using layered architecture.
4. Add authentication and authorization.
5. Add testing and validation.
6. Add Redis and background jobs.
7. Build a real-time application.
8. Containerize it with Docker.
9. Deploy it.
10. Learn system design and distributed systems.

**Build, test, debug, improve, and document every project.**

That is how you develop practical backend engineering skills.

---

## Recommended Official Documentation

Use official documentation as your primary reference when learning and building projects.

| Technology | Documentation |
|---|---|
| Node.js | https://nodejs.org/docs/latest/api/ |
| TypeScript | https://www.typescriptlang.org/docs/ |
| Express.js | https://expressjs.com/ |
| PostgreSQL | https://www.postgresql.org/docs/ |
| Redis | https://redis.io/docs/latest/ |
| Docker | https://docs.docker.com/ |
| Vitest | https://vitest.dev/ |
| Zod | https://zod.dev/ |
| Git | https://git-scm.com/doc |
| GitHub Actions | https://docs.github.com/en/actions |
| OpenTelemetry | https://opentelemetry.io/docs/ |

---

## Author

**Backend Engineering Learning Guide**

A beginner-to-advanced learning resource for software engineering students and developers.

