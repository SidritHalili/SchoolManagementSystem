# Ekattor School Management System

A comprehensive school management system built with CodeIgniter, designed to manage students, teachers, parents, administrators, and various school operations efficiently.

## Features

- **Multi-Role Access Control**
  - Superadmin
  - Admin (Headmaster)
  - Teacher
  - Student
  - Parent
  - Librarian
  - Accountant

- **Core Modules**
  - Student Management
  - Teacher Management
  - Parent Management
  - Class & Section Management
  - Subject Management
  - Attendance Tracking
  - Examination & Grading System
  - Syllabus Management
  - Routine/Schedule Management
  - Invoice & Payment Management
  - Library Management
  - Event Calendar
  - Noticeboard
  - Expense Management
  - Online Admission
  - Website Settings

## Getting Started

### Prerequisites

- PHP >= 7.2
- MySQL/MariaDB
- Apache/Nginx Web Server
- Composer (optional)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/ekattor-school-management.git
   cd ekattor-school-management
   ```

2. **Database Configuration**
   - Create a new MySQL database
   - Import the database schema (if available)
   - Update database credentials in `application/config/database.php`

3. **Base URL Configuration**
   - Update the base URL in `application/config/config.php` if needed

4. **Permissions**
   - Ensure the following directories are writable:
     - `application/cache`
     - `application/logs`
     - `uploads` (if exists)

5. **Access the Application**
   - Open your browser and navigate to your configured URL

## Default Login Credentials

Use the following credentials to access different user roles:

| Role | Email | Password |
|------|-------|----------|
| **Superadmin** | admin@oxyde.dev | schoolsystem |
| **Admin (Headmaster)** | headmaster@gmail.com | schoolsystem |
| **Teacher** | asimajeti@gmail.com | schoolsystem |
| **Student** | johndoe@gmail.com | schoolsystem |
| **Parent** | janedoe@gmail.com | schoolsystem |

> **Important:** Change these default passwords immediately after first login in a production environment.

## Project Structure

```
app/
├── application/
│   ├── config/         # Configuration files
│   ├── controllers/    # Application controllers
│   ├── models/         # Database models
│   ├── views/          # View templates
│   │   ├── backend/    # Admin panel views
│   │   └── frontend/   # Public-facing views
│   ├── helpers/        # Helper functions
│   ├── libraries/      # Custom libraries
│   ├── language/       # Multi-language support
│   └── cache/          # Cache files
├── assets/             # Static assets (CSS, JS, images)
├── system/             # CodeIgniter core files
└── index.php           # Application entry point
```

## Technology Stack

- **Framework:** CodeIgniter 3.x
- **Backend:** PHP
- **Database:** MySQL/MariaDB
- **Frontend:** HTML5, CSS3, JavaScript, jQuery
- **UI Framework:** Bootstrap
- **Additional Libraries:** 
  - Toastr (notifications)
  - Various CodeIgniter libraries

## Features by Role

### Superadmin
- Complete system control
- Manage all users and roles
- School settings configuration
- Payment gateway management
- Addon management
- System settings

### Admin (Headmaster)
- Manage teachers, students, and parents
- Class and section management
- Exam and grading system
- Attendance management
- Invoice and fee management
- Academic reports

### Teacher
- View assigned classes and subjects
- Mark attendance
- Enter exam marks
- View student information
- Access syllabus and routine
- Communicate with parents

### Student
- View class schedule/routine
- Check attendance records
- View exam marks and grades
- Access syllabus
- View invoices and payments
- Library book management

### Parent
- Monitor child's performance
- View attendance records
- Check exam results
- Track fee payments
- View school events
- Communicate with teachers

## Configuration

### Database Setup
Edit `application/config/database.php`:
```php
$db['default'] = array(
    'hostname' => 'localhost',
    'username' => 'your_username',
    'password' => 'your_password',
    'database' => 'your_database',
    // ...
);
```

### Email Configuration
Configure email settings in `application/config/email.php` for sending notifications and password resets.

## Troubleshooting

### Common Issues

1. **Blank Page/500 Error**
   - Check `application/logs` for error details
   - Verify PHP version compatibility
   - Ensure proper file permissions

2. **Database Connection Error**
   - Verify database credentials
   - Check if MySQL service is running
   - Ensure database exists

3. **Assets Not Loading**
   - Check base URL configuration
   - Verify file paths in config
   - Clear browser cache

## Security Notes

- Change all default passwords immediately
- Keep CodeIgniter and PHP updated
- Use HTTPS in production
- Regularly backup your database
- Implement proper file upload validation
- Enable CSRF protection in CodeIgniter config

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

Please refer to your license agreement for usage terms.

## Support

For support and queries:
- Check the documentation
- Review existing issues
- Contact system administrator

## Updates

Keep your system updated by:
- Regularly checking for security patches
- Backing up before any updates
- Testing updates in a staging environment first

---

**Note:** This is a school management system. Ensure compliance with local data protection regulations when handling student and staff information.
