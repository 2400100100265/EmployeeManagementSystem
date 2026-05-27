 import java.util.*;

// Employee Leave Management System
public class EmployeeLeaveManagementSystem {

    // Employee Class
    static class Employee {
        int empId;
        String name;
        int leaveBalance;

        Employee(int empId, String name, int leaveBalance) {
            this.empId = empId;
            this.name = name;
            this.leaveBalance = leaveBalance;
        }
    }

    // Leave Request Class
    static class LeaveRequest {
        int requestId;
        int empId;
        String employeeName;
        int leaveDays;
        String status;

        LeaveRequest(int requestId, int empId, String employeeName, int leaveDays) {
            this.requestId = requestId;
            this.empId = empId;
            this.employeeName = employeeName;
            this.leaveDays = leaveDays;
            this.status = "Pending";
        }
    }

    static Scanner sc = new Scanner(System.in);

    static HashMap<Integer, Employee> employees = new HashMap<>();
    static ArrayList<LeaveRequest> leaveRequests = new ArrayList<>();

    static int requestCounter = 1;

    // Add Employee
    public static void addEmployee() {
        System.out.print("Enter Employee ID: ");
        int id = sc.nextInt();
        sc.nextLine();

        System.out.print("Enter Employee Name: ");
        String name = sc.nextLine();

        System.out.print("Enter Leave Balance: ");
        int balance = sc.nextInt();

        Employee emp = new Employee(id, name, balance);
        employees.put(id, emp);

        System.out.println("Employee Added Successfully!");
    }

    // Apply Leave
    public static void applyLeave() {
        System.out.print("Enter Employee ID: ");
        int id = sc.nextInt();

        Employee emp = employees.get(id);

        if (emp == null) {
            System.out.println("Employee Not Found!");
            return;
        }

        System.out.print("Enter Number of Leave Days: ");
        int days = sc.nextInt();

        LeaveRequest request = new LeaveRequest(
                requestCounter++,
                emp.empId,
                emp.name,
                days
        );

        leaveRequests.add(request);

        System.out.println("Leave Request Submitted Successfully!");
    }

    // View Leave Requests
    public static void viewRequests() {
        if (leaveRequests.isEmpty()) {
            System.out.println("No Leave Requests Found!");
            return;
        }

        System.out.println("\n===== Leave Requests =====");

        for (LeaveRequest lr : leaveRequests) {
            System.out.println("Request ID : " + lr.requestId);
            System.out.println("Employee ID: " + lr.empId);
            System.out.println("Name       : " + lr.employeeName);
            System.out.println("Leave Days : " + lr.leaveDays);
            System.out.println("Status     : " + lr.status);
            System.out.println("----------------------------");
        }
    }

    // Approve Leave
    public static void approveLeave() {
        System.out.print("Enter Request ID to Approve: ");
        int reqId = sc.nextInt();

        for (LeaveRequest lr : leaveRequests) {

            if (lr.requestId == reqId) {

                if (!lr.status.equals("Pending")) {
                    System.out.println("Request Already Processed!");
                    return;
                }

                Employee emp = employees.get(lr.empId);

                if (emp.leaveBalance >= lr.leaveDays) {
                    emp.leaveBalance -= lr.leaveDays;
                    lr.status = "Approved";

                    System.out.println("Leave Approved!");
                    System.out.println("Remaining Leave Balance: "
                            + emp.leaveBalance);
                } else {
                    lr.status = "Rejected";
                    System.out.println("Insufficient Leave Balance!");
                    System.out.println("Leave Rejected!");
                }

                return;
            }
        }

        System.out.println("Request Not Found!");
    }

    // View Employees
    public static void viewEmployees() {

        if (employees.isEmpty()) {
            System.out.println("No Employees Found!");
            return;
        }

        System.out.println("\n===== Employee Details =====");

        for (Employee emp : employees.values()) {
            System.out.println("Employee ID   : " + emp.empId);
            System.out.println("Employee Name : " + emp.name);
            System.out.println("Leave Balance : " + emp.leaveBalance);
            System.out.println("-----------------------------");
        }
    }

    // Main Method
    public static void main(String[] args) {

        int choice;

        do {
            System.out.println("\n===== Employee Leave Management System =====");
            System.out.println("1. Add Employee");
            System.out.println("2. Apply Leave");
            System.out.println("3. View Leave Requests");
            System.out.println("4. Approve/Reject Leave");
            System.out.println("5. View Employees");
            System.out.println("6. Exit");

            System.out.print("Enter Your Choice: ");
            choice = sc.nextInt();

            switch (choice) {

                case 1:
                    addEmployee();
                    break;

                case 2:
                    applyLeave();
                    break;

                case 3:
                    viewRequests();
                    break;

                case 4:
                    approveLeave();
                    break;

                case 5:
                    viewEmployees();
                    break;

                case 6:
                    System.out.println("Exiting System...");
                    break;

                default:
                    System.out.println("Invalid Choice!");
            }

        } while (choice != 6);

        sc.close();
    }
}
