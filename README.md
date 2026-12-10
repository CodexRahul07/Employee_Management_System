# 🏢 Employee Management System

## 📌 Overview
The **Employee Management System** is a desktop-based enterprise application developed using **Java (Swing & AWT)** and **MySQL**. Designed with a modular architecture and integrated via **Java Database Connectivity (JDBC)**, the system automates human resource record management by providing a structured graphical interface to perform full **CRUD (Create, Read, Update, Delete)** operations reliably.

---

## 🏗️ System Architecture & Modules
The application follows a clean separation of concerns across distinct functional modules:

1. **Splash & Initialization Module (`Splash.java`):** Manages application startup and visual initialization.
2. **Authentication Module (`Login.java`):** Validates administrative credentials against the relational database to restrict unauthorized access.
3. **Database Connectivity Layer (`Conn.java`):** Establishes and manages the JDBC connection pipeline between the Java frontend and the MySQL backend.
4. **Centralized Dashboard (`Home.java`):** Serves as the primary navigation hub linking all core operational modules.
5. **Employee Onboarding (`AddEmployee.java`):** Facilitates new employee registration with automated unique ID generation and structured input handling.
6. **Data Retrieval & Reporting (`ViewEmployee.java`):** Queries employee records, renders tabular views, supports ID-based filtering, and enables direct document printing.
7. **Record Modification (`UpdateEmployee.java`):** Retrieves existing employee attributes and commits updates to the database.
8. **Record Deletion (`RemoveEmployee.java`):** Provides record verification prior to permanent removal from the database.

---

## ✨ Key Technical Features
* **Relational Database Integration:** Persistent data storage and retrieval using MySQL with normalized schema design.
* **Dynamic Data Rendering:** Utilizes the `rs2xml` library to map SQL `ResultSet` objects directly onto Swing `JTable` components.
* **Event-Driven GUI:** Built using Java Swing and AWT event listeners (`ActionListener`) for responsive user interactions.
* **Interactive Date Selection:** Integrates `JCalendar` for standardized Date of Birth input formatting.
* **Print Functionality:** Built-in support for printing tabular employee reports directly from the interface.

---

## 🛠️ Technology Stack
* **Core Language:** Java (JDK 8 or higher)
* **GUI Frameworks:** Java Swing, Abstract Window Toolkit (AWT)
* **Database Management System:** MySQL
* **Database API:** JDBC (Java Database Connectivity)
* **Dependencies & Libraries:**
  * `mysql-connector-j-8.0.33.jar` (MySQL JDBC Type-4 Driver)
  * `jcalendar-tz-1.3.3-4.jar` (Date Picker Component)
  * `rs2xml.jar` (ResultSet to TableModel Utility)

---

## 📂 Repository Structure
```text
Employee_Management_System/
├── Employee-Management/       # Core Java source files and business logic
│   ├── Splash.java
│   ├── Login.java
│   ├── Conn.java
│   ├── Home.java
│   ├── AddEmployee.java
│   ├── ViewEmployee.java
│   ├── UpdateEmployee.java
│   └── RemoveEmployee.java
├── icons/                     # Static graphical assets and UI icons
└── README.md                  # Technical documentation
```

---

## 🗄️ Database Configuration
Execute the following Data Definition Language (DDL) and Data Manipulation Language (DML) statements in **MySQL** prior to launching the application:

```sql
CREATE DATABASE IF NOT EXISTS employeemanagementsy;
USE employeemanagementsy;

-- Administrative Authentication Table
CREATE TABLE login (
    username VARCHAR(20) NOT NULL,
    password VARCHAR(20) NOT NULL
);

INSERT INTO login (username, password) VALUES ('Rahul', 'Rahul@123');

-- Employee Master Table
CREATE TABLE employee (
    name VARCHAR(40),
    fname VARCHAR(40),
    dob VARCHAR(40),
    salary VARCHAR(40),
    address VARCHAR(100),
    phone VARCHAR(20),
    email VARCHAR(40),
    education VARCHAR(40),
    designation VARCHAR(40),
    aadhar VARCHAR(25),
    empId VARCHAR(20) PRIMARY KEY
);
```

---

## 🚀 Installation & Execution
1. **Clone the Repository:**
   ```bash
   git clone https://github.com
   ```
2. **IDE Setup:** Import the project directory into **Apache NetBeans**, **IntelliJ IDEA**, or **Eclipse**.
3. **Configure Build Path:** Add `mysql-connector-j-8.0.33.jar`, `jcalendar-tz-1.3.3-4.jar`, and `rs2xml.jar` to the project's **Libraries / Classpath**.
4. **Database Credentials:** Verify and update the local MySQL connection URL, username, and password in `Conn.java`.
5. **Run Application:** Execute `Splash.java` as the main entry point.

---

## 👨‍💻 Author
**Rahul**  
GitHub: [@CodexRahul07](https://github.com)
