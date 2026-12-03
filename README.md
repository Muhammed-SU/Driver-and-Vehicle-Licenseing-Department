# Driver's License Application System (DVLD)

A comprehensive **Driver's License Application System (DVLD)** developed using C#, Windows Forms, and SQL Server. The application manages the driver's license workflow, from registering people and submitting license applications to conducting driving tests and managing issued licenses.

The project follows a **Three-Layer Architecture (Data Access, Business Logic, and Presentation Layer)** to ensure separation of concerns, maintainability, and organized code.

## Features

### 1. People Management
- Add new people.
- Update personal information.
- Delete people records.
- Search and manage people.

### 2. User Management
- Add new system users.
- Manage existing users.
- User authentication and login.
- Change passwords.
- Manage user accounts and permissions.

### 3. Application Management
- Manage different application types.
- Create and manage local driving license applications.
- Track application status.
- Manage application details and processing.

### 4. Driving Tests Management
- Schedule driving tests.
- Manage test appointments.
- Handle the different driving test stages:
  - Vision Test.
  - Written Test.
  - Street Test.
- Track test results and application progress.

### 5. License Management
- Issue new driving licenses.
- Manage different license classes.
- View license information and history.
- Renew expired driving licenses.
- Replace lost driving licenses.
- Replace damaged driving licenses.
- Manage international driving licenses.

### 6. Detained Licenses Management
- Detain driving licenses.
- Release detained licenses.
- Manage detention records.
- Track detention and release information.

## Screenshots

The following screenshots demonstrate the application's user interface and main functionalities.

### Authentication & Main Interface

| Login Screen | Main Screen |
|---|---|
| ![Login Screen](images/Login_Screen.png) | ![Main Screen](images/Main_Screen.png) |

### People Management

| Manage People | Add New Person |
|---|---|
| ![Manage People](images/ManagePeople.png) | ![Add New Person](images/addNewPerson.png) |

### User Management

| Manage Users | Add New User |
|---|---|
| ![Manage Users](images/ManageUsers.png) | ![Add New User](images/addNewUser.png) |

### Account Management

![Change Password](images/changePassword.png)

## Architecture

The application is built using a **Three-Layer Architecture**:

### 1. Data Access Layer (DAL)
- Handles database connectivity.
- Executes SQL queries and commands.
- Performs CRUD operations.
- Manages data retrieval and persistence.

### 2. Business Logic Layer (BLL)
- Contains application business rules.
- Processes and validates application data.
- Connects the presentation layer with the data access layer.
- Manages business operations.

### 3. Presentation Layer (UI)
- Built using Windows Forms.
- Provides an interactive graphical user interface.
- Handles user input and displays application data.
- Communicates with the Business Logic Layer.

## Database

The application uses a relational **SQL Server database consisting of 14 tables**.

The database manages:
- People and user information.
- License applications.
- Application types.
- License classes.
- Driving tests and appointments.
- Issued licenses.
- Detained licenses.
- Related application records.

## Technologies Used

- **Programming Language:** C#
- **Framework:** .NET Framework 4.7.2
- **User Interface:** Windows Forms
- **Database:** Microsoft SQL Server
- **Data Access:** ADO.NET
- **Architecture:** Three-Layer Architecture
- **IDE:** Visual Studio

## Getting Started

### Prerequisites
- Visual Studio.
- .NET Framework 4.7.2.
- Microsoft SQL Server.
- SQL Server Management Studio (SSMS).

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Muhammed-SU/Driver-and-Vehicle-Licenseing-Department.git
   ```

2. Open the solution file in Visual Studio.

3. Create or restore the SQL Server database using the provided database scripts.

4. Update the database connection string in the application configuration.

5. Build the solution.

6. Run the application.

## Learning Objectives

This project helped develop practical experience in:

- Object-Oriented Programming (OOP).
- Three-Layer Architecture.
- Database design and relational modeling.
- SQL Server and ADO.NET.
- CRUD operations.
- Windows Forms development.
- Separation of concerns.
- Implementing real-world business logic.

---

**Project Name:** Driver's License Application System (DVLD)

**Developed with:** C#, .NET Framework, Windows Forms & SQL Server.
