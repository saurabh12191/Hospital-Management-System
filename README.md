# 🏥 Hospital Management System

A console-based Hospital Management System developed using **Java and MySQL**. This project helps manage hospital-related information through a Java application connected to a MySQL database using JDBC.

## 🚀 Features

- **Patient Management:** Manage patient information and records.
- **Doctor Management:** Manage doctor-related information.

## 🛠️ Technologies Used

- Java
- MySQL
- JDBC (Java Database Connectivity)
- IntelliJ IDEA
- Git & GitHub

## 📂 Project Structure

```text
Hospital-Management-System/
│
├── src/
│   └── HospitalManagmentSystem/
│       ├── HOSPITALMANAGMENTSYSTEM.java
│       ├── Patient.java
│       └── Doctor.java
│
├── README.md
└── .gitignore
```

## ⚙️ Prerequisites

Before running this project, make sure you have:

- Java JDK installed
- MySQL Server installed
- IntelliJ IDEA
- MySQL Connector/J

## 🔧 Database Configuration

1. Create a MySQL database for the project.
2. Create the required tables.
3. Configure the following environment variables:

| Variable | Description |
|---|---|
| `DB_URL` | MySQL database connection URL |
| `DB_USERNAME` | MySQL username |
| `DB_PASSWORD` | MySQL password |

Example database URL:

```text
jdbc:mysql://localhost:3306/your_database_name
```

**Note:** Replace the database name with your actual database name. Never commit database passwords or private credentials to GitHub.

## ▶️ How to Run

1. Clone the repository:

```bash
git clone https://github.com/saurabh12191/Hospital-Management-System.git
```

2. Open the project in IntelliJ IDEA.
3. Add MySQL Connector/J to project libraries.
4. Configure your database and environment variables.
5. Run `HOSPITALMANAGMENTSYSTEM.java`.

## 👨‍💻 Author

**Saurabh Kumar**

- GitHub: [@saurabh12191](https://github.com/saurabh12191)

---

⭐ If you find this project useful, consider giving it a star!