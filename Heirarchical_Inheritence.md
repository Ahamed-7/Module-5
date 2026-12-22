<img width="1344" height="756" alt="5af25a0b-fe0a-4a14-ad28-a87a60f5f15f" src="https://github.com/user-attachments/assets/731c90ad-db92-4c3d-a19e-2cf13efde13b" /># Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program

class Details:
    def __init__(self):
        self.name = ""
        self.age = 0

    def getName(self):
        self.name = input("Enter name: ")

    def getAge(self):
        self.age = int(input("Enter age: "))


class Employee(Details):
    def __init__(self):
        super().__init__()
        self.employee_id = ""
        self.department = ""

    def getEmployeeDetails(self):
        self.getName()
        self.getAge()
        self.employee_id = input("Enter employee ID: ")
        self.department = input("Enter department: ")

    def displayEmployeeDetails(self):
        print(f"Name: {self.name}")
        print(f"Age: {self.age}")
        print(f"Employee ID: {self.employee_id}")
        print(f"Department: {self.department}")


class Patient(Details):
    def __init__(self):
        super().__init__()
        self.patient_id = ""
        self.disease = ""

    def getPatientDetails(self):
        self.getName()
        self.getAge()
        self.patient_id = input("Enter patient ID: ")
        self.disease = input("Enter disease: ")

    def displayPatientDetails(self):
        print(f"Name: {self.name}")
        print(f"Age: {self.age}")
        print(f"Patient ID: {self.patient_id}")
        print(f"Disease: {self.disease}")


print("Enter Employee Details:")
emp = Employee()
emp.getEmployeeDetails()

print("\nEnter Patient Details:")
pat = Patient()
pat.getPatientDetails()

print("\n--- Employee Details ---")
emp.displayEmployeeDetails()

print("\n--- Patient Details ---")
pat.displayPatientDetails()

## Sample Output

<img width="1344" height="756" alt="5af25a0b-fe0a-4a14-ad28-a87a60f5f15f" src="https://github.com/user-attachments/assets/6714fb99-8403-47ae-ba0b-7b330f05fd35" />
