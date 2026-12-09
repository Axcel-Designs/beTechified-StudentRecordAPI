# Group 2 – Student Record API

A RESTful API built with **Node.js and Express.js** for managing student records. The API provides endpoints to create, retrieve, update, and delete student information using standard CRUD (Create, Read, Update, Delete) operations.

This project is the capstone project for Group 2, demonstrating our understanding of backend development, REST API architecture, HTTP methods, API testing, and collaborative software development.

## Project Overview

The Student Record API is designed to provide a simple and efficient way to manage student information. It allows users or connected applications to perform basic operations on student records through HTTP requests.

### Project Objectives

- Build a RESTful API using Express.js.
- Implement CRUD operations for student records.
- Understand how HTTP methods work in API development.
- Organize API routes and handle requests and responses.
- Test API endpoints using Postman.
- Practise teamwork, project planning, and collaborative development using Git and GitHub.

## Technologies Used

| Technology | Purpose |
| --- | --- |
| Node.js | JavaScript runtime environment |
| Express.js | Backend framework for building the API |
| JavaScript | Programming language |
| Postman | API testing and documentation |
| Git | Version control |
| GitHub | Source code hosting and collaboration |

## Features

- Add a new student record.
- Retrieve all student records.
- Retrieve a single student by ID.
- Update an existing student record.
- Delete a student record.
- Handle invalid requests and missing student records.
- Return appropriate HTTP status codes and JSON responses.

## API Endpoints

The API supports the following endpoints:

| HTTP Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/students` | Retrieve all students |
| GET | `/api/students/:id` | Retrieve a student by ID |
| POST | `/api/students` | Add a new student |
| PUT | `/api/students/:id` | Update a student's information |
| DELETE | `/api/students/:id` | Delete a student record |

### Example Student Object

```json
{
  "id": 1,
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "age": 22,
  "course": "Computer Science"
}
```

### 1. Create a Student

**Request:**

```http
POST /api/students
```

**Request Body:**

```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "age": 22,
  "course": "Computer Science"
}
```

### 2. Get All Students

**Request:**

```http
GET /api/students
```

Returns a list of all registered students.

### 3. Get a Single Student

**Request:**

```http
GET /api/students/1
```

Returns the student whose ID matches the supplied ID.

### 4. Update a Student

**Request:**

```http
PUT /api/students/1
```

**Request Body:**

```json
{
  "firstName": "John",
  "lastName": "Smith",
  "email": "john.smith@example.com",
  "age": 23,
  "course": "Software Engineering"
}
```

### 5. Delete a Student

**Request:**

```http
DELETE /api/students/1
```

Removes the student record matching the supplied ID.

## Getting Started

Follow these instructions to run the project locally.

### Prerequisites

Ensure you have the following installed:

- [Node.js](https://nodejs.org/)
- npm (comes with Node.js)
- [Git](https://git-scm.com/)
- [Postman](https://www.postman.com/)

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Axcel-Designs/beTechified-StudentRecordAPI.git
```

**2. Navigate into the project directory**

```bash
cd beTechified-StudentRecordAPI
```

**3. Install dependencies**

```bash
npm install
```

**4. Start the development server**

```bash
npm run dev
```

Or, if the project does not have a development script:

```bash
npm start
```

**5. Access the API**

```text
http://localhost:3000
```

The actual port will depend on the configuration in the project.

## Testing with Postman

All API endpoints can be tested using Postman.

To test the API:

1. Start the Express.js server.
2. Open Postman.
3. Enter the API endpoint.
4. Select the appropriate HTTP method.
5. Add the required JSON request body for POST and PUT requests.
6. Send the request.
7. Examine the response and HTTP status code.

The Postman collection will be included in this repository for easy access and testing.

**Postman Collection:** `Coming Soon`

## Project Structure

The project may follow this folder structure:

```text
beTechified-StudentRecordAPI/
│
├── controllers/
│   └── studentController.js
│
├── routes/
│   └── studentRoutes.js
│
├── data/
│   └── students.js
│
├── app.js
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

The actual structure may vary depending on the team's implementation.

## Team Collaboration and Contributions

This project is a collaborative capstone project developed by Group 2. Each team member contributes according to their assigned responsibilities, skills, and areas of interest.

We recognize that meaningful contributions to software development go beyond writing code. Therefore, contributions may include development, API testing, research, documentation, debugging, project coordination, and presentation preparation.

### Contributors

The following section acknowledges members who contributed to the planning, development, testing, documentation, and presentation of this project.

| S/N | Team Member | Role / Area of Contribution | GitHub |
| --- | --- | --- | --- |
| 1 | Acha K. Excel | Backend Development / API Implementation | @github-axceldesigns |
<!-- | 2 | Member Name | API Testing / Postman Documentation | N/A | -->
<!-- | 3 | Member Name | Research / Technical Documentation | N/A | -->
<!-- | 4 | Member Name | Project Presentation / Slides | N/A | -->
<!-- | 5 | Member Name | Debugging / Testing / Quality Assurance | @github-username | -->
<!-- | 6 | Member Name | Project Coordination / Demonstration | N/A | -->

*Replace the sample entries with the actual names and contributions of Group 2 members.*

### Contribution Categories

Team members may contribute in one or more of the following areas:

- **Backend Development:** Implementing API endpoints, writing server-side logic, and handling CRUD operations.
- **API Testing:** Testing endpoints, checking responses, identifying errors, and preparing the Postman collection.
- **Research:** Researching REST API concepts, Express.js, HTTP methods, and backend development practices.
- **Documentation:** Writing and maintaining the README and other project documentation.
- **Quality Assurance:** Debugging, identifying issues, and verifying that the API works as expected.
- **Presentation:** Preparing slides, explaining technical concepts, and organizing the project demonstration.
- **Project Coordination:** Organizing tasks, monitoring progress, and coordinating team activities.

### GitHub Contribution Guidelines

To ensure smooth collaboration and proper version control, Group 2 will use a **branch-based Git workflow**.

Every member assigned a development or repository task should work on their own individual branch rather than making changes directly to the `main` branch.

The `main` branch will contain the stable and reviewed version of the project.

#### 1. Clone the Repository

Clone the project repository to your local machine:

```bash
git clone https://github.com/Axcel-Designs/beTechified-StudentRecordAPI.git
```

Navigate into the project directory:

```bash
cd beTechified-StudentRecordAPI
```

#### 2. Get the Latest Changes

Before creating your branch, ensure you have the latest version of the project:

```bash
git pull origin main
```

#### 3. Create Your Individual Branch

Each member should create a branch based on their name and assigned task.

**Branch naming convention:**

```text
member-name/task-name
```

**Examples:**

```bash
git checkout -b member-name/student-routes
```

```bash
git checkout -b member-name/student-controller
```

```bash
git checkout -b member-name/api-testing
```

```bash
git checkout -b member-name/documentation
```

Use your own name or GitHub username in place of `member-name`.

#### 4. Work on Your Assigned Task

Make changes only related to your assigned responsibility.

Before committing, ensure your work is properly tested and does not introduce unnecessary changes.

#### 5. Commit Your Changes

Stage your changes:

```bash
git add .
```

Commit using a meaningful commit message:

```bash
git commit -m "feat: implement student CRUD operations"
```

Examples of commit messages:

```bash
git commit -m "feat: add student API routes"
```

```bash
git commit -m "fix: resolve student retrieval error"
```

```bash
git commit -m "docs: update project documentation"
```

```bash
git commit -m "test: add student API test cases"
```

#### 6. Push Your Branch to GitHub

Push your individual branch to the remote repository:

```bash
git push -u origin your-branch-name
```

For example:

```bash
git push -u origin member-name/student-routes
```

**Important:** Always push to your individual branch, not directly to `main`.

#### 7. Create a Pull Request

After pushing your branch:

1. Open the Group 2 GitHub repository.
2. Click **Compare & pull request**.
3. Set the base branch to `main`.
4. Select your individual branch as the compare branch.
5. Provide a descriptive title and summary of your work.
6. Click **Create pull request**.
7. Wait for the repository owner or assigned reviewer to review your changes.
8. Once approved, your changes can be merged into `main`.

#### 8. Keep Your Branch Updated

Before continuing work, synchronize your branch with the latest changes from `main`:

```bash
git switch main
git pull origin main
git switch your-branch-name
git merge main
```

Resolve any merge conflicts before pushing your updated branch.

### Collaboration Rules

To maintain an organized repository, all members are expected to follow these guidelines:

- Each coding contributor should use an individual branch.
- Do not push directly to the `main` branch.
- Do not work on another member's branch without permission.
- Use meaningful commit messages.
- Work on assigned tasks and avoid unnecessary changes to other members' work.
- Test your changes before creating a Pull Request.
- All Pull Requests should be reviewed before merging into `main`.
- Communicate with the group when you encounter issues or need assistance.

**Our Goal:** To practise real-world collaborative software development using Git, GitHub, individual branches, commits, and Pull Requests.

## Expected Deliverables

The following deliverables are expected upon completion of the capstone project:

- [ ] Functional Express.js API implementing CRUD operations.
- [ ] GitHub repository containing the project source code.
- [ ] Postman collection for testing all API endpoints.
- [ ] PowerPoint or Google Slides presentation explaining the project.
- [ ] Live demonstration through localhost or a deployed API.
- [ ] Project documentation.

## Live Demo

**Local Development:** `http://localhost:3000`

**Deployment URL:** Coming Soon

## Team Information

**Group:** Group 2

**Project Title:** Student Record API

**Project Type:** Backend Development Capstone Project

**Framework:** Express.js

**Runtime:** Node.js

## Acknowledgement

We acknowledge the collective effort, collaboration, and contributions of all Group 2 members in planning, developing, testing, documenting, and presenting this project.

This capstone project represents our practical application of backend development concepts and our commitment to learning through teamwork.

---

**Developed by Group 2 | Student Record API | 2026**
