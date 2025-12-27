# Setup Instructions

## Prerequisites

- Node.js (v14 or higher)
- npm (comes with Node.js)

## Installation Steps

1. **Install Backend Dependencies**
   ```bash
   npm install
   ```

2. **Install Frontend Dependencies**
   ```bash
   cd client
   npm install
   cd ..
   ```

   Or install both at once:
   ```bash
   npm run install-all
   ```

3. **Create Environment File** (Optional)
   Create a `.env` file in the root directory:
   ```
   PORT=5000
   JWT_SECRET=your-secret-key-change-this-in-production
   NODE_ENV=development
   ```

## Running the Application

### Option 1: Run Both Server and Client Together (Recommended for Development)
```bash
npm run dev
```

### Option 2: Run Separately

**Terminal 1 - Backend:**
```bash
npm run server
```

**Terminal 2 - Frontend:**
```bash
npm run client
```

## Access the Application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000

## Default Login Credentials

**Admin:**
- Username: `admin`
- Password: `admin123`

**Teacher:**
- Use the teacher code generated when a teacher is added by the admin

## First Steps

1. Login as admin using the default credentials
2. Add subjects (e.g., Mathematics, English, Science)
3. Add classes (e.g., Form 1, Form 2, Form 3)
4. Add teachers (you'll receive a teacher code for each)
5. Assign subjects to teachers for specific classes
6. Add students to classes
7. Teachers can then login with their codes and record marks

## Troubleshooting

### Port Already in Use
If port 5000 or 3000 is already in use:
- Change `PORT` in `.env` file for backend
- Change port in `client/package.json` scripts for frontend

### Database Issues
The database (`database.sqlite`) is created automatically on first run. If you need to reset:
- Delete `server/database.sqlite`
- Restart the server

### Module Not Found Errors
Make sure you've installed all dependencies:
```bash
npm install
cd client && npm install
```

