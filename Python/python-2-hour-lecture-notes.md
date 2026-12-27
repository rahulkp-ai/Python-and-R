# Python Programming

- **Topic:** Introduction, Setup & Python Basics

- **Instructor: RAHUL KP**

---

## Introduction & Setup

- **What is Python?** A high-level, interpreted programming language known for its readable, English-like syntax.
- **Where is it used?** Web development, Data Science, AI/Machine Learning, Automation.
- **Quick Check:** Ensure students have Python 3 installed and can open a terminal, VS Code, or an online IDE (like Replit or Google Colab).

---

## Variables, Data Types & I/O

### Key Concepts

- **Variables:** Containers for storing data values (e.g., `x = 5`). No need to declare types explicitly.
- **Core Data Types:**
  - `int`: Whole numbers (`10`, `-3`)
  - `float`: Decimal numbers (`3.14`, `98.6`)
  - `str`: Text/Strings (`"Hello"`, `'Python'`)
  - `bool`: Boolean values (`True`, `False`)
- **Input/Output:** Use `print()` to display output and `input()` to get text from the user.

### Sample Program 1: Personalized Greeter & Age Calculator

```python
# Program 1: Personalized Greeter
name = input("What is your name? ")
age_str = input("How old are you? ")

age = int(age_str)
future_age = age + 5

print("Hello, " + name + "!")
print(f"In 5 years, you will be {future_age} years old.")
```

**How It Works:**

1. **`input(...)`:** Pauses the program, displays the prompt message, and waits for the user to type something and press Enter. **Note:** `input()` _always_ returns a string (`str`).
2. **`int(age_str)`:** This is called **type casting**. Since we cannot do math with text (e.g., `"20" + 5` causes an error), we convert the string `"20"` into the integer `20`.
3. **`future_age = age + 5`:** Performs basic arithmetic and stores the result in a new variable.
4. **`print(f"...")`:** Uses an **f-string** (formatted string literal), which lets us cleanly insert variables directly inside curly braces `{}`.

---

## Part 3: Conditional Logic

### Key Concepts

- Programs need to make decisions based on conditions.
- **Comparison Operators:** `==` (equal to), `!=` (not equal), `>`, `<`, `>=`, `<=`.
- **Indentation Matters:** Python uses indentation (usually 4 spaces) instead of curly braces `{}` to define code blocks.

### Sample Program 2: Simple Grading System

```python
# Program 2: Grade Checker
score = float(input("Enter your exam score (0-100): "))

if score >= 90:
    print("Grade: A - Excellent!")
elif score >= 80:
    print("Grade: B - Good job!")
elif score >= 70:
    print("Grade: C - You passed.")
else:
    print("Grade: F - Needs improvement.")
```

**How It Works:**

1. **`float(input(...))`:** Combines getting input and converting it to a decimal number (`float`) in a single line.
2. **`if score >= 90:`:** Python checks this condition first. If it is `True`, it prints the "A" message and **skips** all the remaining `elif` and `else` blocks.
3. **`elif` (else if):** Checked _only_ if the previous conditions were `False`.
4. **`else:`:** The fallback block. It runs if none of the above conditions were `True`.

---

## Loops

### Key Concepts

- **`for` loop:** Used when you know how many times you want to repeat something (e.g., iterating over a range or a list).
- **`while` loop:** Repeats _as long as_ a condition remains `True`.

### Sample Program 3: Number Guessing Game

```python
# Program 3: Number Guessing Game
import random

secret_number = random.randint(1, 10)
guess = 0

print("I am thinking of a number between 1 and 10.")

while guess != secret_number:
    guess = int(input("Take a guess: "))

    if guess < secret_number:
        print("Too low! Try again.")
    elif guess > secret_number:
        print("Too high! Try again.")
    else:
        print("Correct! You guessed it!")
```

**How It Works:**

1. **`import random`:** Brings in Python's built-in `random` library so we can generate unpredictable numbers.
2. **`random.randint(1, 10)`:** Picks a random integer between 1 and 10 (inclusive) and saves it to `secret_number`.
3. **`guess = 0`:** Initializes `guess` to a number that cannot be the secret number so the `while` loop starts.
4. **`while guess != secret_number:`:** As long as the user's guess does _not_ equal the secret number, the loop repeats. Once they guess correctly, the condition becomes `False` and the loop ends.

---

## Lists & Functions

### Key Concepts

- **Lists:** Ordered collections of items enclosed in square brackets `[]`. Items can be added using `.append()`.
- **Functions:** Reusable blocks of code defined using the `def` keyword. They help keep code organized.

### Sample Program 4: Simple To-Do List Manager

```python
# Program 4: To-Do List
tasks = []

for i in range(3):
    task = input(f"Enter task #{i + 1}: ")
    tasks.append(task)

print("\n--- Your To-Do List ---")
for task in tasks:
    print("- " + task)
```

**How It Works:**

1. **`tasks = []`:** Creates an empty list to hold our tasks.
2. **`for i in range(3):`:** Runs the indented code exactly 3 times (`i` takes the values `0`, `1`, and `2`). We use `i + 1` in the prompt so it displays 1, 2, and 3 to the user.
3. **`tasks.append(task)`:** Adds the newly typed task to the end of the `tasks` list.
4. **`for task in tasks:`:** Loops through every item currently stored in the list and prints it out with a bullet point (`- `). `\n` creates a blank line for cleaner formatting.

---

### Sample Program 5: Modular Calculator (Using Functions)

```python
# Program 5: Function-Based Calculator
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))
operation = input("Choose operation (+, -, *): ")

if operation == "+":
    print("Result:", add(num1, num2))
elif operation == "-":
    print("Result:", subtract(num1, num2))
elif operation == "*":
    print("Result:", multiply(num1, num2))
else:
    print("Invalid operation selected.")
```

**How It Works:**

1. **`def add(a, b):`:** Defines a function named `add` that expects two inputs (parameters: `a` and `b`).
2. **`return a + b`:** Calculates the sum and sends the result back to whoever called the function. _(Note: Defining a function does not run it immediately)._
3. **Calling the Functions:** When the user enters `+`, the code `add(num1, num2)` calls our function, passes in the user's numbers, and prints whatever value is returned.
