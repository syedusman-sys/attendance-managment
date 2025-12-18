# School Attendance Management System

Multi-tenant school attendance management with separate client and server.

## Setup

### Server (Backend)
```bash
cd server
npm install
npm run seed    # Create sample data
npm run dev     # Development
npm start       # Production
```

### Client (Frontend)  
```bash
cd client
npm install
npm start       # Development
npm run build   # Production build
```

## Login Credentials

**Admin:**
- School ID: `DEMO_SCHOOL_001`
- Email: `admin@demo.com`
- Password: `password123`

**Teacher:**
- School ID: `DEMO_SCHOOL_001`
- Email: `teacher1@demo.com`
- Password: `password123`

## Features

- **Admin**: View all classes, bulk upload, full access
- **Teacher**: Take attendance for assigned class, current date only
- **Offline**: Works offline with sync when online
- **Export**: Print attendance reports

## Structure

```
client/         # React frontend
server/         # Node.js backend
```