# CareLab Diagnostic Lab Booking System

Procedural PHP, PDO, MySQL, plain HTML/CSS and vanilla JavaScript college project.

## XAMPP setup
1. Copy the folder into C:\xampp\htdocs\diagnostic_lab.
2. Start Apache and MySQL in XAMPP.
3. Import database/diagnostic_lab.sql using phpMyAdmin. It creates the database and inserts categories, 25 tests, five packages and demo accounts.
4. Update includes/config.php if your MySQL credentials differ.
5. Open http://localhost/diagnostic_lab/.
6. Keep uploads/reports writable by Apache for PDF uploads.

## Demo credentials
All seeded accounts use password: password
- Admin: admin@lab.com
- Patients: aarav@example.com and anaya@example.com
Use a unique password for any new account.

## Features mapped to requirements
- Responsive shared navigation, cards, tables and custom CSS.
- JavaScript form validation, phone and password checks, booking date validation, test search, selected test total and delete confirmation.
- PHP sessions, role checks, CSRF tokens, PDO prepared statements, flash messages and server-side validation.
- Remember email cookie (never a password) and recently viewed tests cookie.
- Admin PDF upload validates extension, MIME and 5 MB limit, stores a random name. Report downloads check user ownership.
- MySQL CRUD for users, bookings, tests, packages, reports and contact messages.

## Pages
Home, login, register, about/contact, tests, test details, packages, book test, my bookings, my reports, profile, logout, download report, and admin dashboard plus test/package/booking/user/report/message management.

## Manual checklist
- Import SQL and browse tests and packages.
- Register/sign in and create a booking.
- Reschedule/cancel a pending booking and update profile/password.
- Sign in as admin, change status, upload a small PDF.
- Sign in as the owner and download the report; try another user to confirm access is denied.
- Submit a contact message and review/delete it in admin.
- Try invalid email/phone, weak/mismatched password, past booking date and invalid upload.

This educational sample is not a clinical service. Configure HTTPS, private credentials and production file controls before any public deployment.
