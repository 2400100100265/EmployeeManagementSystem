

A **Java Console-Based Employee Leave Management System** built using **Object-Oriented Programming (OOP)** and Java Collections. This application enables organizations to manage employees, process leave requests, approve or reject leaves based on available leave balance, and view employee records through a simple menu-driven interface.

---

## ✨ Features

- 👤 Add New Employees
- 📝 Apply for Leave
- 📋 View All Leave Requests
- ✅ Approve or Reject Leave Requests
- 📊 Automatically Update Leave Balance
- 👥 View Employee Details
- 🖥️ Interactive Console Menu
- ⚡ Built Using Java Collections

---

## 🛠️ Technologies Used

- Java
- Object-Oriented Programming (OOP)
- Java Collections Framework
  - HashMap
  - ArrayList
- Scanner Class
- Console-Based User Interface

---

## 📂 Project Structure

```
EmployeeLeaveManagementSystem/
│
├── EmployeeLeaveManagementSystem.java
└── README.md
```

### Classes

- **Employee** – Stores employee information such as ID, name, and leave balance.
- **LeaveRequest** – Represents a leave request with request ID, employee details, leave days, and approval status.
- **EmployeeLeaveManagementSystem** – Contains the application logic and menu-driven interface.

---

## 🚀 How to Run

### Prerequisites

- Java JDK 8 or later
- Any Java IDE (IntelliJ IDEA, Eclipse, VS Code) or terminal

### Steps

1. Clone the repository:

```bash
git clone https://github.com/your-username/EmployeeLeaveManagementSystem.git
```

2. Navigate to the project folder:

```bash
cd EmployeeLeaveManagementSystem
```

3. Compile the program:

```bash
javac EmployeeLeaveManagementSystem.java
```

4. Run the application:

```bash
java EmployeeLeaveManagementSystem
```

---

## 📋 Menu Options

```
===== Employee Leave Management System =====

1. Add Employee
2. Apply Leave
3. View Leave Requests
4. Approve/Reject Leave
5. View Employees
6. Exit
```

---

## 📸 Sample Output

```
===== Employee Leave Management System =====

1. Add Employee
2. Apply Leave
3. View Leave Requests
4. Approve/Reject Leave
5. View Employees
6. Exit

Enter Your Choice: 1

Enter Employee ID: 101
Enter Employee Name: Alice Johnson
Enter Leave Balance: 20

Employee Added Successfully!
```

### Applying for Leave

```
Enter Employee ID: 101
Enter Number of Leave Days: 5

Leave Request Submitted Successfully!
```

### Approving Leave

```
Enter Request ID to Approve: 1

Leave Approved!
Remaining Leave Balance: 15
```

---

## 🧠 Key Concepts Demonstrated

- Object-Oriented Programming
- Classes and Objects
- Constructors
- Encapsulation
- Menu-Driven Programming
- HashMap for Employee Management
- ArrayList for Leave Requests
- Conditional Logic
- Input Handling with Scanner

---

## 🚀 Future Enhancements

- Employee Login System
- Admin Authentication
- Leave Types (Casual, Sick, Earned)
- Leave History for Each Employee
- Search Employee by ID
- Delete or Update Employee Details
- Persistent Data Storage (File Handling or Database)
- GUI using Java Swing or JavaFX
- Spring Boot REST API Version

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature-name
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push your branch.

```bash
git push origin feature-name
```

5. Open a Pull Request.

---

## 📄 License

This project is licensed under the **MIT License**. Feel free to use, modify, and distribute it for learning and personal projects.

---

## 👨‍💻 Author

MADHVENDRA PANDEY
