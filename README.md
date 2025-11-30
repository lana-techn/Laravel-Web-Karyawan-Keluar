# Maulana Employee Leave Management System

A comprehensive, role-based employee leave management system built with Laravel 11, Tailwind CSS, and Alpine JS. This application streamlines the leave request process, approval workflow, and leave balance management for organizations.

---

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Requirements](#requirements)
- [Installation](#installation)
- [Database Setup](#database-setup)
- [Configuration](#configuration)
- [Usage](#usage)
- [User Roles & Permissions](#user-roles--permissions)
- [Project Structure](#project-structure)
- [Key Features](#key-features)
- [File Attachments](#file-attachments)
- [Screenshots](#screenshots)
- [API Endpoints](#api-endpoints)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## 🎯 Features

### Core Functionality
- **Leave Management**: Create, edit, and manage employee leave requests
- **Multiple Leave Types**: Support for Izin (Permission), Sakit (Sick Leave), Lembur (Overtime), and Cuti (Annual Leave)
- **Status Tracking**: Real-time tracking of leave requests (Pending, Approved, Rejected)
- **Leave Balance Management**: Track and manage employee leave balances by type
- **File Attachments**: Support for document uploads (medical certificates, etc.)
- **Department & Position Management**: Organize employees by department and position
- **User Management**: Complete user administration with role-based access control
- **Reporting**: Comprehensive leave reports and analytics
- **Dashboard Analytics**: Visual representation of leave data with monthly trends

### Admin Features
- Approve/Reject leave requests
- Manage employee leave balances
- Generate leave reports
- User and role management
- Department and position configuration
- Permission management

### Employee Features
- Submit leave requests
- Upload supporting documents
- View leave balance
- Track request status
- View leave history

---

## 💻 Tech Stack

### Backend
- **Framework**: Laravel 11.9
- **PHP**: ^8.2
- **Database**: MySQL/MariaDB
- **Authentication**: Laravel Breeze
- **Authorization**: Spatie Laravel Permission
- **ORM**: Eloquent

### Frontend
- **CSS Framework**: Tailwind CSS 3.1
- **JavaScript Library**: Alpine JS 3.4
- **Build Tool**: Vite 5.0
- **Form Styling**: Tailwind CSS Forms

### Development Tools
- **Package Manager**: Composer (PHP), npm (Node.js)
- **Testing**: PHPUnit 11.0
- **Code Quality**: Laravel Pint
- **Faker**: FakerPHP for database seeding

---

## 📋 Requirements

- **PHP**: 8.2 or higher
- **Composer**: Latest version
- **Node.js**: 16+ with npm
- **MySQL**: 5.7+ or MariaDB 10.3+
- **Web Server**: Apache (XAMPP) or Nginx

---

## 🚀 Installation

### 1. Clone or Download the Project

```bash
cd /Applications/XAMPP/xamppfiles/htdocs
# Project is already placed here
```

### 2. Install PHP Dependencies

```bash
composer install
```

### 3. Install Node Dependencies

```bash
npm install
```

### 4. Generate Application Key

```bash
php artisan key:generate
```

### 5. Create `.env` File

```bash
cp .env.example .env
```

Configure your database credentials in `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=maulana_leave_app
DB_USERNAME=root
DB_PASSWORD=
```

---

## 🗄️ Database Setup

### 1. Create Database

```bash
# Using MySQL CLI
mysql -u root -p -e "CREATE DATABASE maulana_leave_app CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

Or use phpMyAdmin to create the database.

### 2. Run Migrations

```bash
php artisan migrate
```

### 3. Seed Database with Sample Data

```bash
php artisan db:seed
```

This will create:
- **Super Admin** user with credentials:
  - Username: `superadmin`
  - Password: `password`
  - Email: `superadmin@example.com`

- **Regular Users**:
  - Username: `user` / Password: `password`
  - Username: `guest` / Password: `password`
  - Username: `staff` / Password: `password`

### 4. (Optional) Import Existing Database

If you have the SQL backup file:

```bash
mysql -u root -p maulana_leave_app < laravelleavemanage.sql
```

---

## ⚙️ Configuration

### 1. Build Frontend Assets

```bash
# Development
npm run dev

# Production
npm run build
```

### 2. Run Local Development Server

```bash
php artisan serve
```

The application will be available at `http://127.0.0.1:8000`

### 3. Storage Configuration

Create storage link for file uploads:

```bash
php artisan storage:link
```

---

## 📖 Usage

### Login

1. Navigate to `http://localhost/Maulana%20Employee%20Leave%20App/public`
2. Log in with one of the default credentials
3. Access the dashboard

### Creating a Leave Request

1. Go to **Leaves** → **Create Leave**
2. Select leave type (Izin, Sakit, Lembur, or Cuti)
3. Fill in the details:
   - From date
   - To date
   - Description/Reason
   - (Optional) Upload supporting documents
4. Submit the request

### Approving/Rejecting Leaves (Admin)

1. Navigate to **Leaves** → **Pending** (or specific leave type)
2. Click on a leave request to view details
3. Approve or Reject the request
4. Add comments if needed

### Managing Leave Balance

1. Go to **Users**
2. Select an employee
3. View and manage their leave balance by type
4. Add or deduct leave balance as needed

---

## 🔐 User Roles & Permissions

### Available Roles

| Role | Permissions |
|------|------------|
| **Super Admin** | Full access to all features |
| **Admin** | Leave approval, User management, Reporting |
| **Manager** | Approve leaves for their department |
| **Employee** | Submit leaves, View own balance |
| **Guest** | View-only access |

### Permissions System

- Create/Read/Update/Delete permissions for:
  - Departments
  - Positions
  - Users
  - Leaves
  - Roles
  - Permissions
  - Leave Balances
  - Reports

---

## 📁 Project Structure

```
Maulana Employee Leave App/
├── app/
│   ├── Http/
│   │   ├── Controllers/           # Application controllers
│   │   │   ├── LeaveController.php
│   │   │   ├── UsersController.php
│   │   │   ├── DepartmentController.php
│   │   │   ├── PositionController.php
│   │   │   ├── RoleController.php
│   │   │   ├── PermissionController.php
│   │   │   ├── ReportController.php
│   │   │   └── ProfileController.php
│   │   └── Requests/               # Form validation requests
│   ├── Models/                     # Eloquent models
│   │   ├── User.php
│   │   ├── Leave.php
│   │   ├── UserLeave.php
│   │   ├── LeaveAttachment.php
│   │   ├── Department.php
│   │   └── Position.php
│   └── Providers/
├── database/
│   ├── migrations/                 # Database migrations
│   ├── seeders/                    # Database seeders
│   └── factories/                  # Model factories
├── resources/
│   ├── css/                        # Tailwind CSS
│   ├── js/                         # Alpine JS
│   └── views/
│       ├── pages/                  # Page templates
│       ├── components/             # Reusable components
│       ├── layouts/                # Layout templates
│       └── auth/                   # Authentication views
├── routes/
│   ├── web.php                     # Web routes
│   ├── auth.php                    # Authentication routes
│   └── console.php                 # Console routes
├── storage/
│   └── app/                        # File uploads
├── public/
│   └── build/                      # Compiled assets
├── tests/                          # Test files
├── config/                         # Configuration files
└── vendor/                         # Composer packages
```

---

## 🎨 Key Features

### 1. Leave Request Management
- Submit leave requests with multiple types
- Upload supporting documents
- Real-time status updates
- Request history tracking

### 2. Leave Balance System
- Automatic tracking of leave balance by type
- Deduct balance on approval
- Add balance for new periods
- View detailed balance history

### 3. Approval Workflow
- Admin approval panel
- Detailed request information
- Comment/feedback functionality
- Notification system

### 4. Reporting & Analytics
- Monthly leave statistics
- Employee leave history
- Department-wise reports
- Export functionality

### 5. User Management
- Complete user CRUD operations
- Employee information management
- Department and position assignment
- User status management (Active/Inactive)

### 6. Role-Based Access Control
- Spatie Permission integration
- Custom role and permission management
- Fine-grained access control
- Middleware protection

---

## 📎 File Attachments

### Supported File Types
- PDF (.pdf)
- Images (.jpg, .jpeg, .png)
- Documents (.doc, .docx)
- Spreadsheets (.xls, .xlsx)

### Upload Functionality
- Attach medical certificates with sick leave
- Upload supporting documents for requests
- File size limits: 10MB per file
- Multiple attachments per request

---

## 📸 Screenshots

### Dashboard
The main dashboard displays:
- Pending leave requests by type (Izin, Sakit, Lembur, Cuti)
- Monthly leave trends chart
- Quick statistics

### Leave Management
- List view of all leave requests
- Filter by status (Pending, Approved, Rejected)
- Filter by leave type
- Detailed leave request view
- Approval/Rejection interface

### User Management
- Employee directory
- User information and roles
- Leave balance per employee
- User status management

### Department & Position Management
- Department listing and CRUD operations
- Position management
- Department-position relationships

### Reporting
- Leave statistics and analytics
- Export reports
- Monthly/yearly summaries
- Department-wise breakdown

### Profile Management
- User profile update
- Password change
- Personal information management

---

## 🔌 API Endpoints

### Leave Routes
```
GET    /dashboard/leaves/{type?}/{status?}        # List leaves
POST   /dashboard/leaves/store                    # Create leave
GET    /dashboard/leaves/{id}                     # Show leave details
POST   /dashboard/leaves/edit/{id}                # Edit page
POST   /dashboard/leaves/update/{id}              # Update leave
PUT    /dashboard/leaves/update-status/           # Update leave status
```

### User Routes
```
GET    /dashboard/users                           # List users
POST   /dashboard/users                           # Create user
GET    /dashboard/users/{id}                      # Show user
POST   /dashboard/users/{id}/edit                 # Edit user
DELETE /dashboard/users/{id}                      # Delete user
POST   /dashboard/users/{user_id}/edit/leave/store # Add leave balance
```

### Department Routes
```
GET    /dashboard/departments                     # List departments
POST   /dashboard/departments                     # Create department
GET    /dashboard/departments/{id}                # Show department
POST   /dashboard/departments/{id}/edit           # Edit department
DELETE /dashboard/departments/{id}                # Delete department
```

### Position Routes
```
GET    /dashboard/positions                       # List positions
POST   /dashboard/positions                       # Create position
GET    /dashboard/positions/{id}                  # Show position
POST   /dashboard/positions/{id}/edit             # Edit position
DELETE /dashboard/positions/{id}                  # Delete position
```

### Report Routes
```
GET    /dashboard/report                          # View reports
```

### Authentication Routes
- `POST /login` - User login
- `POST /register` - User registration
- `POST /logout` - User logout
- `POST /forgot-password` - Password reset request
- `POST /reset-password` - Reset password

---

## 🐛 Troubleshooting

### Common Issues

#### 1. **Database Connection Error**
```
Error: SQLSTATE[HY000] [2002] No such file or directory
```
**Solution**: Ensure MySQL is running and correct credentials are in `.env`

#### 2. **Permission Denied on Storage**
```
Error: Permission denied writing to logs directory
```
**Solution**: 
```bash
chmod -R 775 storage bootstrap/cache
```

#### 3. **Missing Assets**
```bash
npm install
npm run dev
```

#### 4. **Class Not Found**
```bash
composer dump-autoload
```

#### 5. **Migrations Fail**
```bash
# Reset and re-run
php artisan migrate:refresh --seed
```

#### 6. **XAMPP Issues**
- Ensure Apache and MySQL are running
- Check if port 80/3306 are not in use
- Verify `.htaccess` file exists in `public/` directory

---

## 📝 Environment Variables

Key `.env` configurations:

```env
APP_NAME="Maulana Employee Leave App"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost/Maulana%20Employee%20Leave%20App

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=maulana_leave_app
DB_USERNAME=root
DB_PASSWORD=

MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=465
MAIL_USERNAME=your_username
MAIL_PASSWORD=your_password
MAIL_FROM_ADDRESS=noreply@example.com
```

---

## 🤝 Contributing

To contribute to this project:

1. Create a feature branch
2. Commit your changes
3. Push to the branch
4. Create a Pull Request

---

## 📄 License

This project is open-sourced software licensed under the MIT license.

---

## 📞 Support

For issues, questions, or suggestions:

1. Check the troubleshooting section
2. Review the Laravel documentation
3. Check database migrations for schema details

---

## 📚 Additional Resources

- [Laravel Documentation](https://laravel.com/docs)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [Alpine.js](https://alpinejs.dev/)
- [Spatie Permission](https://spatie.be/docs/laravel-permission/v6/introduction)

---

**Last Updated**: November 2025  
**Version**: 1.0.0  
**Created for**: Maulana Organization
