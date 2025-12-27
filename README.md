# School Management System

A comprehensive school management system with separate admin and teacher logins, built with React and Node.js.

## Features

### Admin Features
- Add, edit, and delete teachers
- Generate unique teacher login codes automatically
- Add, edit, and delete students
- Manage subjects and classes
- Assign subjects to teachers for specific classes
- View and print overall results for each student in a class

### Teacher Features
- Login with generated teacher code
- View assigned subjects and classes
- View students in assigned classes
- Record marks for students (with term selection: First, Second, Third Term)
- View and print subject averages for students in assigned classes

## Installation

1. Install backend dependencies:
```bash
npm install
```

2. Install frontend dependencies:
```bash
cd client
npm install
cd ..
```

Or install all at once:
```bash
npm run install-all
```

## Running the Application

### Development Mode (runs both server and client)
```bash
npm run dev
```

### Run separately:

Backend server:
```bash
npm run server
```

Frontend client:
```bash
npm run client
```

The application will be available at:
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

## Default Admin Credentials

- Username: `admin`
- Password: `admin123`

## Database

The system uses SQLite database (`database.sqlite`) which is automatically created on first run.

## Project Structure

```
school-management-system/
├── server/
│   ├── config/
│   │   └── database.js       # Database configuration
│   ├── middleware/
│   │   └── auth.js           # Authentication middleware
│   ├── routes/
│   │   ├── auth.js           # Authentication routes
│   │   ├── admin.js          # Admin routes
│   │   ├── teacher.js        # Teacher routes
│   │   ├── students.js       # Student routes
│   │   ├── marks.js          # Marks routes
│   │   └── results.js        # Results routes
│   └── index.js              # Server entry point
├── client/
│   ├── src/
│   │   ├── components/       # React components
│   │   ├── context/          # React context
│   │   ├── services/         # API services
│   │   └── ...
│   └── ...
└── package.json
```

## API Endpoints

### Authentication
- `POST /api/auth/login` - Login (admin or teacher)

### Admin Routes (require admin authentication)
- `GET /api/admin/teachers` - Get all teachers
- `POST /api/admin/teachers` - Add teacher
- `PUT /api/admin/teachers/:id` - Update teacher
- `DELETE /api/admin/teachers/:id` - Delete teacher
- `GET /api/admin/students` - Get all students
- `POST /api/admin/students` - Add student
- `PUT /api/admin/students/:id` - Update student
- `DELETE /api/admin/students/:id` - Delete student
- `GET /api/admin/subjects` - Get all subjects
- `POST /api/admin/subjects` - Add subject
- `GET /api/admin/classes` - Get all classes
- `POST /api/admin/classes` - Add class
- `GET /api/admin/assignments` - Get all assignments
- `POST /api/admin/assign-subject` - Assign subject to teacher
- `DELETE /api/admin/assignments/:id` - Remove assignment
- `GET /api/results/admin/:className` - Get overall results for class

### Teacher Routes (require teacher authentication)
- `GET /api/teacher/assignments` - Get teacher's assignments
- `GET /api/teacher/classes/:className/students` - Get students in class
- `POST /api/marks` - Record mark
- `GET /api/marks/class/:className/subject/:subjectId` - Get marks
- `GET /api/results/teacher/:className/:subjectId` - Get teacher's subject results

## Technologies Used

- **Backend**: Node.js, Express, SQLite
- **Frontend**: React, React Router
- **Authentication**: JWT (JSON Web Tokens)
- **Styling**: CSS3

## Notes

- Teacher codes are automatically generated when a teacher is added
- Teachers can only see and manage marks for their assigned subjects and classes
- Marks can be recorded for three terms: First Term, Second Term, Third Term
- Results can be printed using the browser's print functionality
- The system prevents duplicate marks for the same student, subject, class, and term combination

