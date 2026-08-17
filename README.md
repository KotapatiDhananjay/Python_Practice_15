# Python Custom Exception Handling

## Overview

This project demonstrates how to create and use a custom exception in Python. The program validates a user's salary and raises a custom `SalaryError` if a negative salary is entered.

For a valid salary, the program calculates a 10% bonus and displays the final salary.

## Program Description

The program performs the following steps:

1. Defines a custom exception called `SalaryError`.
2. Accepts the salary from the user.
3. Checks whether the salary is negative.
4. Raises `SalaryError` if the salary is less than zero.
5. Calculates a 10% bonus for a valid salary.
6. Returns and displays the final salary.

## Sample Output

### Valid Salary

```text
Enter your salary: 50000
55000.0
```

The calculation is:

```text
Salary = 50000
Bonus = 10% of 50000 = 5000
Final Salary = 55000
```

### Negative Salary

```text
Enter your salary: -5000
SalaryError: Salary cannot be negative
```

## Concepts Covered

* Python Exceptions
* Custom Exceptions
* Exception Classes
* `raise` Statement
* Functions
* Conditional Statements
* User Input
* Arithmetic Operations
* Salary Validation

## Requirements

* Python 3.x
* No external libraries are required.

## How to Run

Save the program in a Python file, for example:

```text
salary_exception.py
```

Run the program using:

```bash
python salary_exception.py
```

## Project Structure

```text
Python_Custom_Exception/
├── salary_exception.py
└── README.md
```

Replace `salary_exception.py` with the actual filename if it is different.

## How the Custom Exception Works

The custom exception is created by inheriting from Python's built-in `Exception` class:

```python
class SalaryError(Exception):
    pass
```

The exception is raised when the salary is negative:

```python
if salary < 0:
    raise SalaryError("Salary cannot be negative")
```

This allows the program to provide a specific error for invalid salary values.

## Author

Kotapati Dhananjay

GitHub: https://github.com/KotapatiDhananjay
