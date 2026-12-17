# Employee-Payroll-Management-System-
employees = {}

def add_employee():
    emp_id = input("Enter Employee ID: ")

    if emp_id in employees:
        print("Employee already exists!")
        return

    name = input("Enter Employee Name: ")
    basic = float(input("Enter Basic Salary: "))

    employees[emp_id] = {
        "name": name,
        "basic": basic
    }

    print("Employee added successfully!")

def calculate_salary():
    emp_id = input("Enter Employee ID: ")

    if emp_id in employees:
        emp = employees[emp_id]

        basic = emp["basic"]
        allowance = basic * 0.20
        deduction = basic * 0.10

        net_salary = basic + allowance - deduction

        print("\n----- SALARY SLIP -----")
        print("Employee ID:", emp_id)
        print("Employee Name:", emp["name"])
        print("Basic Salary:", basic)
        print("Allowance:", allowance)
        print("Deduction:", deduction)
        print("Net Salary:", net_salary)
    else:
        print("Employee not found!")

def view_employees():
    if not employees:
        print("No employee records found.")
        return

    print("\nEmployee Details")

    for emp_id, emp in employees.items():
        print("ID:", emp_id)
        print("Name:", emp["name"])
        print("Basic Salary:", emp["basic"])

while True:
    print("\n===== EMPLOYEE PAYROLL SYSTEM =====")
    print("1. Add Employee")
    print("2. Calculate Salary")
    print("3. View Employees")
    print("4. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        add_employee()
    elif choice == "2":
        calculate_salary()
    elif choice == "3":
        view_employees()
    elif choice == "4":
        print("Thank you!")
        break
    else:
        print("Invalid choice!")
