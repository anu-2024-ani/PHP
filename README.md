# 📚 Library Management System (LibraryHub)

A web-based Library Management System developed using PHP and MySQL to simplify and manage library operations through a digital platform.

The project is designed for students, librarians and administrators, providing features such as book management, borrowing, reservations, fine calculation, notifications and digital learning resources.

> **Project Status:** Work in Progress 🚧  
> This project is currently being developed and improved. Some features and functionalities may be refined or added in future updates.

## ✨ Features

### 👨‍🎓 Student Panel
- Browse and search available books.
- View book details and availability.
- Submit borrowing requests.
- Reserve books.
- Renew issued books.
- View borrowing history and due dates.
- Track fines and notifications.
- Add books to favourites.
- Access digital study materials.
- Request new books.
- Use the built-in help assistant and study tutor.

### 👨‍💼 Admin & Librarian Panel
- Manage the book catalogue.
- Manage book categories and inventory.
- Issue and return books.
- Manage borrowing requests and reservations.
- Approve or reject student registration requests.
- Manage users.
- Calculate overdue fines.
- Generate notifications.
- Publish announcements.
- View library reports and statistics.
- Manage digital resources.
- Review feedback and contact messages.
- Configure library settings.

### 🤖 Additional Features
- Built-in help assistant with offline FAQ support.
- Optional online AI assistant using OpenRouter.
- Study tutor.
- User profile and preference management.

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| PHP        | Backend development |
| MySQL      | Database management |
| HTML       | Website structure |
| CSS        | Styling and interface |
| JavaScript | Client-side functionality |
| PDO        | Database connectivity |
| Git & GitHub | Version control and project hosting |

## 📂 Project Structure
```text
library-management-system/
│
├── admin/             # Admin and librarian modules
├── student/           # Student dashboard and features
├── auth/              # Login and registration
├── ajax/              # AJAX functionality
├── assets/
│   └── css/           # Stylesheets
├── config/            # Configuration and database connection
├── database/          # SQL schema and demo data
├── includes/          # Shared PHP files and functions
├── uploads/           # Uploaded digital resources
├── docs/              # Project documentation
│
├── index.php          # Main entry point
├── about.php          # About page
├── contact.php        # Contact page
├── feedback.php       # Feedback page
├── README.md
└── LICENSE
```
## ⚙️ Requirements

To run this project locally, you need:

- PHP 8.0 or above
- MySQL 5.7+ or MariaDB 10.3+
- Apache Web Server
- PHP PDO MySQL extension
- XAMPP, WAMP or a similar local development environment

## 🚀 Installation and Setup

**Step 1: Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

**Step 2: Move the project**

Place the project folder inside your XAMPP `htdocs` directory.

**Step 3: Start the server**

Open XAMPP and start:
- Apache
- MySQL

**Step 4: Create the database**

Open phpMyAdmin and import:

1. `database/schema.sql`
2. `database/seed.sql` (optional, for demo data)

**Step 5: Configure the database**

Copy:

`config/local.example.php`

to:

`config/local.php`

Update the database credentials according to your local environment.

**Step 6: Run the project**

Open your browser and visit:

```text
http://localhost/library-management-system
```

## 🗄️ Database

The project uses MySQL for storing and managing:

- User accounts and roles
- Books and categories
- Physical book copies
- Borrowing and return records
- Reservations and requests
- Notifications and announcements
- Favourites and user preferences
- Feedback and contact messages
- Digital resources

The database schema and optional demo data are available in the `database/` directory.

## 🔮 Future Improvements

This project is a work in progress. Planned improvements include:

- Refining existing functionality.
- Improving the user interface and user experience.
- Adding more features and enhancements.
- Improving security and application performance.
- Expanding the AI assistant functionality.

## 🔐 Security

Please refer to [SECURITY.md](SECURITY.md) for security information and known limitations.

**Important:** Do not upload database passwords, API keys or personal configuration files to GitHub. The local configuration file is excluded through `.gitignore`.

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

**Thank you for visiting this repository!**
