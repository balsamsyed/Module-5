# Hierarchical Inheritance in Python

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
```
class Person:
    def get(self):
        self.name = input("Enter name: ")
        self.age = int(input("Enter age: "))

class Employee(Person):
    def display(self):
        print("Employee Name:", self.name)
        print("Employee Age:", self.age)

class Patient(Person):
    def display(self):
        print("Patient Name:", self.name)
        print("Patient Age:", self.age)

e = Employee()
print("Enter Employee Details")
e.get()
e.display()

p = Patient()
print("Enter Patient Details")
p.get()
p.display()
```

## Sample Output
```
Enter Employee Details
Enter name: Ravi
Enter age: 25
Employee Name: Ravi
Employee Age: 25

Enter Patient Details
Enter name: Kumar
Enter age: 30
Patient Name: Kumar
Patient Age: 30
```
Result
Thus, the Python program to demonstrate Hierarchical Inheritance using Employee and Patient classes was executed successfully.



