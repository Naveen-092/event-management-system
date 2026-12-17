# 🎟️ Gather – Event Management System

**A Java-based web application for creating, managing, and registering for events.**

Gather is a web-based Event Management System designed to simplify the organization and management of seminars, workshops, conferences, and technical programs. It provides a centralized platform where administrators can manage events and attendees can discover events, register for them, and manage their registrations.

Built using **Java 17, Jakarta Servlets, JSP, JDBC, MySQL, and Apache Tomcat 10.1**, the application follows a structured, layered architecture and provides separate functionalities for administrators and attendees.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [Application Architecture](#-application-architecture)
- [Project Structure](#-project-structure)
- [Database Design](#-database-design)
- [Prerequisites](#-prerequisites)
- [Installation and Setup](#-installation-and-setup)
- [Running the Application](#-running-the-application)
- [Application URLs](#-application-urls)
- [Security Features](#-security-features)
- [Future Enhancements](#-future-enhancements)
- [Contributing](#-contributing)
- [Author](#-author)

---

## 🚀 Project Overview

Managing events manually can be time-consuming, especially when handling multiple events, attendee registrations, and participant records.

Gather addresses these challenges by providing an organized digital platform with two primary user roles.

### 👨‍💼 Admin

- Secure administrator authentication.
- Create and publish new events.
- Edit and update existing event details.
- Delete events.
- Search and filter events.
- View attendee registration details.
- Monitor event registrations.

### 👤 Attendee

- Create an attendee account.
- Sign in securely.
- Browse available events.
- Search for events.
- Register for events.
- View registration history.
- Cancel event registrations.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| User Authentication | Separate authentication for administrators and attendees. |
| Event Management | Create, update, search, filter, and delete events. |
| Event Discovery | Browse available seminars, workshops, and conferences. |
| Event Registration | Allow attendees to register for events. |
| Registration Management | View and manage attendee registrations. |
| Capacity Management | Prevent registrations beyond event capacity. |
| Duplicate Prevention | Prevent the same attendee from registering multiple times for an event. |
| Registration History | Allow attendees to view their registered events. |
| Registration Cancellation | Allow attendees to cancel their registrations. |
| Admin Dashboard | Provide administrators with event and registration management functionality. |

---

## 🛠️ Technology Stack

The application uses a Java-based web development stack.

| Category | Technologies |
|---|---|
| Programming Language | Java 17 |
| Frontend | HTML5, CSS3, JSP |
| Server-Side Rendering | JavaServer Pages (JSP), JSTL |
| Backend | Jakarta Servlets |
| Database Connectivity | JDBC |
| Database | MySQL 8+ |
| Application Server | Apache Tomcat 10.1 |
| Password Hashing | jBCrypt |
| Development Environment | Eclipse IDE for Enterprise Java and Web Developers |
| Build Management | Eclipse Dynamic Web Project (No Maven) |

### Application Libraries

The required application libraries are included in `WEB-INF/lib`.

- MySQL Connector/J 9.1.0
- Protocol Buffers Java 4.26.1
- Jakarta JSTL API 3.0.0
- Jakarta JSTL Implementation 3.0.1
- jBCrypt 0.4

Servlet, JSP, and Expression Language APIs are provided by Apache Tomcat.

---

## 🏗️ Application Architecture

Gather follows a layered architecture that separates presentation, request handling, business operations, and database access.

### Architecture Flow

```text
             USER
               |
               v
       PRESENTATION LAYER
          JSP / HTML / CSS
               |
               v
        CONTROLLER LAYER
        Jakarta Servlets
               |
               v
           DAO LAYER
         Database Access
               |
               v
             JDBC
               |
               v
        MYSQL DATABASE
```

### Architecture Components

**1. Presentation Layer**
- JSP pages render dynamic application content.
- HTML and CSS provide the user interface.
- JSTL simplifies JSP page rendering.

**2. Controller Layer**
- Jakarta Servlets handle incoming HTTP requests.
- Process user actions and coordinate application operations.
- Manage authentication and application navigation.

**3. DAO Layer**
- Handles database interactions.
- Executes SQL queries using JDBC.
- Separates database operations from request-handling logic.

**4. Model Layer**
- Represents application entities.
- Maintains structured application data.

**5. Database Layer**
- MySQL stores administrator, event, attendee, and registration information.

---

## 📂 Project Structure

```text
event-management-system/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/eventmanager/
│       │       ├── config/
│       │       ├── dao/
│       │       ├── model/
│       │       ├── servlet/
│       │       └── util/
│       │
│       └── webapp/
│           ├── assets/
│           │   ├── css/
│           │   ├── js/
│           │   └── images/
│           │
│           ├── WEB-INF/
│           │   ├── views/
│           │   ├── lib/
│           │   └── web.xml
│           │
│           └── META-INF/
│
├── database/
│   └── schema.sql
│
├── build/
│   └── classes/
│
└── README.md
```

**Note:** The `build/classes/` directory contains compiled Java classes generated by Eclipse.

---

## 🗄️ Database Design

Gather uses MySQL to store and manage application data.

The database contains four primary tables:

| Table | Purpose |
|---|---|
| Admins | Stores administrator account information. |
| Events | Stores event details, schedules, venues, capacity, and status. |
| Attendees | Stores attendee account information. |
| Registrations | Maintains attendee-to-event registration records. |

### Database Relationships

```text
        ADMINS
           |
           |
        EVENTS
           |
           | 1
           |
           | *
      REGISTRATIONS
           | *
           |
           | 1
           |
        ATTENDEES
```

**Relationships:**
- One attendee can have multiple registrations.
- One event can have multiple registrations.
- Each registration belongs to one attendee and one event.

### Database Configuration

The application uses the following default database name:

```sql
event_manager
```

The complete database schema is available in:

```text
database/schema.sql
```

---

## ⚙️ Prerequisites

Before running the application, ensure that you have installed:

1. **JDK 17** – Java Development Kit.
2. **Eclipse IDE for Enterprise Java and Web Developers** – Includes Web Tools Platform.
3. **Apache Tomcat 10.1** – Web application server.
4. **MySQL 8 or later** – Relational database management system.

**Important:** This project is an Eclipse Dynamic Web Project and does not require Maven.

---

## 📥 Installation and Setup

Follow these steps to configure the project locally.

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/event-management-system.git
```

Navigate into the project directory:

```bash
cd event-management-system
```

### Step 2: Configure MySQL Database

1. Start your MySQL server.
2. Open MySQL Workbench or MySQL Command Line.
3. Execute the SQL script:

```sql
SOURCE path/to/event-management-system/database/schema.sql;
```

This creates the required database and tables.

### Step 3: Import the Project into Eclipse

1. Open Eclipse IDE.
2. Navigate to **File → Import**.
3. Select **General → Existing Projects into Workspace**.
4. Browse to the cloned project directory.
5. Select the project and click Finish.

### Step 4: Configure Apache Tomcat

1. Open the Servers view in Eclipse.
2. Add an Apache Tomcat 10.1 server.
3. Select the installed Tomcat directory.
4. Open project properties.
5. Navigate to **Targeted Runtimes**.
6. Select Apache Tomcat 10.1 and apply the changes.

### Step 5: Configure Environment Variables

Configure the following environment variables in the Tomcat server launch configuration.

```env
DB_URL=jdbc:mysql://localhost:3306/event_manager?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true

DB_USER=root

DB_PASSWORD=your-mysql-password

ADMIN_EMAIL=admin@example.com

ADMIN_PASSWORD=Choose-a-strong-password
```

**Important:**
- Replace `your-mysql-password` with your actual MySQL password.
- Configure your own administrator email and password.
- On application startup, the application creates the configured administrator account if it does not already exist.
- For local-only first-time setup, the fallback administrator credentials are `admin@example.com` / `ChangeMe123!`.
- Set your own credentials before starting the application.

Never commit actual database or administrator credentials to GitHub.

---

## ▶️ Running the Application

After completing the configuration:

1. Right-click the project in Eclipse.
2. Select **Run As → Run on Server**.
3. Choose Apache Tomcat 10.1.
4. Click Finish.
5. Wait for the server to start successfully.

Open your browser and navigate to:

```text
http://localhost:8080/event-management-system/
```

The Gather homepage should now be accessible.

### Admin Login

Navigate to:

```text
http://localhost:8080/event-management-system/login
```

Use the administrator credentials configured through the Tomcat environment variables.

---

## 🔗 Application URLs

| Page | URL |
|---|---|
| Home Page | `/` |
| Admin Login | `/login` |
| Event Management | Admin event management section |
| Attendee Registration | Attendee registration page |
| My Events | Attendee registration history |

The exact routes for individual management pages depend on the application's servlet mappings.

---

## 🔐 Security Features

Security and data validation are important parts of Gather.

The application implements the following mechanisms:

**1. BCrypt Password Hashing**

Passwords are hashed using BCrypt before being stored in the database.

**2. PreparedStatements**

JDBC PreparedStatements are used for parameterized SQL queries to help prevent SQL injection.

**3. Session-Based Authentication**

User sessions maintain authentication state across requests.

**4. Authorization**

Protected pages and operations are restricted according to the authenticated user's role.

**5. CSRF Protection**

CSRF protection is implemented for form submissions to help prevent unauthorized cross-site requests.

**6. Server-Side Validation**

Input validation is performed on the server to ensure submitted data meets application requirements.

**7. Registration Validation**

The application prevents duplicate registrations and enforces event capacity limits.

**Deployment recommendation:** Use HTTPS when deploying the application outside localhost. Keep database credentials and administrator passwords outside source control.

---

## 🚀 Future Enhancements

Some possible improvements for future versions include:

- Online payment gateway integration.
- Automated email notifications and reminders.
- QR-code-based event tickets.
- Event analytics and reporting dashboard.
- Mobile-friendly application enhancements.
- Event feedback and rating system.

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

To contribute:

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push the branch to your fork.
5. Open a Pull Request.

---

## 👨‍💻 Author

**Bomma Naveen**

Computer Science and Engineering

- GitHub: [Naveen-092](https://github.com/Naveen-092)

---

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.

**Gather – Making Event Management Simpler!**