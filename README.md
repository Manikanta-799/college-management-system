# college-management-system
A menu-driven College Management System developed using Java. It manages student records, staff details, fee payments, salary records, and semester marks using Java collections and file handling.
# College Management System

A menu-driven **College Management System developed using Core Java**. This application helps manage student information, staff information, fee payments, salary records, and academic marks through a simple console-based interface.

The project uses Java object-oriented programming concepts, collections, and file handling to store and manage college records.

## Project Overview

The College Management System is designed to simplify basic administrative activities in a college. It provides separate login options for administrators, staff members, and students.

The administrator can manage student and staff records, process fee payments, maintain salary details, and manage semester marks. Students and staff can log in to view their respective information.

## Main Features

### 1. Administrator Module
- Administrator login.
- Access to student management.
- Access to staff management.
- Fee management.
- Marks management.

### 2. Student Management
- Add new student records.
- Modify existing student details.
- Delete student records.
- Display all students.
- Search students using student ID.
- Search students by branch.
- Search students by academic year.
- Store and retrieve student records.

### 3. Staff Management
- Add new staff members.
- Display all staff records.
- Search staff using employee ID.
- Search staff by designation.
- Make salary payments.
- View salary payment history.
- Calculate monthly salary expenses.

### 4. Fee Management
- Make student fee payments.
- Manage bus fees.
- Manage library fees.
- Manage laboratory fees.
- Manage examination fees.
- View payment history.
- Search payments using transaction ID.
- Search payments by date.
- Display individual student dues.
- Display all student dues.

### 5. Marks Management
- Add semester marks.
- Maintain marks for six subjects and two laboratory subjects.
- Display marks using student ID.
- Display marks semester-wise.
- Calculate the number of backlogs.
- Identify subjects with marks below 50.

### 6. Staff Login
- Staff login using employee credentials.
- View personal details.
- View salary payment history.

### 7. Student Login
- Student login.
- View personal details.
- View semester marks.
- View fee payment history.
- View pending fee dues.

## Technologies Used

| Technology | Purpose |
|---|---|
| Java | Application development |
| Core Java | Main programming concepts |
| OOP | Classes, objects, encapsulation |
| LinkedList | Managing records |
| Scanner | User input |
| File Handling | Saving and loading data |
| VS Code | Development environment |

## Java Concepts Implemented

- Classes and Objects
- Constructors
- Encapsulation
- Methods
- Conditional Statements
- Loops
- Arrays
- LinkedList Collection
- Searching
- File Handling
- Exception Handling
- Menu-driven Programming

## Project Structure

```text
College-Management-System/
│
├── CollegeManagementSystem.java
├── README.md
│
└── data/
    ├── students.txt
    ├── staff.txt
    ├── payments.txt
    ├── marks.txt
    └── salaries.txt
```

The data files are created and managed by the application when records are saved.

## Application Menu

```text
========================================
       COLLEGE MANAGEMENT SYSTEM
========================================
1. Administrator Login
2. Staff Login
3. Student Login
4. Exit
========================================
Enter your choice:
```

### Administrator Dashboard

```text
========================================
       ADMINISTRATOR DASHBOARD
========================================
1. Student Management
2. Staff Management
3. Fee Management
4. Marks Management
5. Back to Main Menu
========================================
```

## Installation and Execution

### Requirements
- Java Development Kit (JDK 8 or above).
- Visual Studio Code or any Java-supported IDE.
- Java compiler and terminal.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Manikanta-799/college-management-system.git
```

### Step 2: Open the Project

```bash
cd college-management-system
```

### Step 3: Compile the Program

```bash
javac CollegeManagementSystem.java
```

### Step 4: Run the Application

```bash
java CollegeManagementSystem
```

**Important:** Run the main class `CollegeManagementSystem`, not an inner class such as `Staff` or `Student`.

## Login Credentials

### Administrator

```text
Username: Admin
Password: Admin123
```

Staff and student accounts use their respective registered credentials.

## Data Storage

The application uses text files to store records.

- Student details are stored in student records.
- Staff details are stored in staff records.
- Fee payments are stored in payment records.
- Semester marks are stored in marks records.
- Salary transactions are stored in salary records.

The application loads saved records when it starts and saves changes when requested.

## Project Limitations

- The application uses a console-based interface.
- Data is stored in local text files rather than a database.
- Passwords are stored as plain text in this educational implementation.
- The application is intended for academic demonstration and learning purposes.
- Fee dues are based on the amounts configured in the program.

## Future Enhancements

- Develop a graphical interface using Java Swing or JavaFX.
- Integrate a database such as MySQL or PostgreSQL.
- Add password encryption and improved authentication.
- Generate student fee receipts.
- Generate academic performance reports.
- Add attendance management.
- Add timetable management.
- Add administrator reports and dashboards.

## Learning Outcomes

Through this project, we gain practical experience in Java programming, object-oriented design, data structures, collections, searching, and file handling.

## Author

**Manikanta**

GitHub: [Manikanta-799](https://github.com/Manikanta-799)

## Project Type

Academic Project | Java Console Application

---

**Note:** This project is developed for educational purposes to demonstrate the implementation of a basic College Management System using Core Java.
