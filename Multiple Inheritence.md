<img width="1344" height="756" alt="cd51d870-b756-4a5a-b3e2-1c2f6936ae9f" src="https://github.com/user-attachments/assets/c078a70f-3c79-42b2-8aa3-bb2598053669" /># Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing basic arithmetic operations — Addition, Subtraction, and Division — using three classes.

## 🎯 Aim

To write a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.

## 🧠 Algorithm

1. **Define `Calculation1` class**
   - Contains `Summation(a, b)` method to return the sum of two numbers.
2. **Define `Calculation2` class**
   - Contains `Subtraction(a, b)` method to return the difference of two numbers.
3. **Define `Derived` class**
   - Inherits from both `Calculation1` and `Calculation2`.
   - Contains `Division(a, b)` method to return the division result.
4. **Input**
   - Prompt the user to enter two numbers.
5. **Process**
   - Create an object of the `Derived` class.
   - Call `Summation`, `Subtraction`, and `Division` methods.
6. **Output**
   - Display the results of the three operations.

## 💻 Program 

class Calculation1:
    def Summation(self, a, b):
        return a + b


class Calculation2:
    def Subtraction(self, a, b):
        return a - b


class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        return a / b


a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

calc = Derived()

print(f"Addition: {calc.Summation(a, b)}")
print(f"Subtraction: {calc.Subtraction(a, b)}")
print(f"Division: {calc.Division(a, b)}")

## Output Example

<img width="1344" height="756" alt="cd51d870-b756-4a5a-b3e2-1c2f6936ae9f" src="https://github.com/user-attachments/assets/49379a25-79a9-4f78-8282-a77029045ac1" />
