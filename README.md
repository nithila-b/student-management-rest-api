# Student Management REST API

A RESTful API for managing student records using **Node.js, Express.js, and MySQL**.

## Features

- Add new student records
- View all students
- View student by ID
- Update student details
- Delete student records
- MySQL database integration
- REST API endpoints

## Technologies Used

- Node.js
- Express.js
- MySQL / MariaDB
- JavaScript
- Postman
- GitHub Codespaces

## Project Structure

```text
student-management-rest-api/
│
├── config/
│   └── db.js
├── routes/
│   └── students.js
├── database.sql
├── server.js
├── .env.example
├── package.json
└── README.md
```

## Installation

1. Clone the repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Install dependencies.

```bash
npm install
```

3. Configure your environment variables in `.env`.

```env
PORT=5000
DB_HOST=localhost
DB_USER=your_username
DB_PASSWORD=your_password
DB_NAME=student_management
```

4. Create the database using `database.sql`.

5. Start the server.

```bash
node server.js
```

Server runs on:

`http://localhost:5000`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/students | Get all students |
| GET | /api/students/:id | Get student by ID |
| POST | /api/students | Add a student |
| PUT | /api/students/:id | Update student |
| DELETE | /api/students/:id | Delete student |

## Sample JSON

```json
{
  "name": "Nithila",
  "email": "nithila@example.com",
  "phone": "9876543210",
  "course": "CSE"
}
```

## Testing

All CRUD operations can be tested using Postman or cURL.

## Database

Database Name: `student_management`

Table Name: `students`

## Author

**B. Nithila**

Computer Science and Engineering Student
