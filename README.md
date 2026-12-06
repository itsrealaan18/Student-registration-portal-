# Student Management Portal

A complete frontend-only Student Management Portal built with HTML5, CSS3 and JavaScript ES6+. No backend, framework or database is required.

## Pages
- Home
- Dashboard
- Student Registration
- Manage Students
- About Us
- Contact Us

## Features
- Responsive common navigation and footer
- Student registration with validation
- Unique Student ID checking
- CRUD operations
- Search by name or Student ID
- Department/year filtering
- Name/date sorting
- Dynamic dashboard statistics
- Latest five registrations
- Persistent data with localStorage
- Contact form validation
- Mobile navigation

## Run
Open `index.html` directly in a modern browser. For the best experience, use VS Code Live Server or any local static server.

## Storage
Student data is stored in browser localStorage under:
`studentManagementPortal_students`

Data is serialized with `JSON.stringify()` and retrieved with `JSON.parse()`.

## Test Data
You can register fictional students such as:
- STU001 — Aarav Patel — Computer Science — Year 1
- STU002 — Diya Shah — Information Science — Year 2

## Important
This is a demonstration project. Institution information and student records are fictional.
