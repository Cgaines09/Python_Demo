# Python Fundamentals Lab

## Overview

This project documents my hands-on work through Python Fundamentals training. The exercises cover core Python concepts including script execution, variables, data types, operators, conditional statements, loops, lists, string manipulation, and functions.

The goal of this project is to build a strong foundation in Python programming that can be applied to automation, cybersecurity, scripting, and software development.

---

# Topics Covered

## 1. Executing Python Code

### Running Python Scripts

Python scripts can be executed from a file using:

```bash
python3 script.py
```

Example:

```python
print("Hello Academy!")
```

Output:

```text
Hello Academy!
```

### Python IDLE

Python's interactive shell (IDLE) allows for rapid testing and experimentation.

```python
>>> 4 + 3
7

>>> foo = 3 * 5
>>> foo
15

>>> print("Hello Academy!")
Hello Academy!
```

### Shebang Execution

Python scripts can be executed directly on Unix-based systems.

```python
#!/usr/bin/env python3

print("Hello Academy!")
```

Make executable:

```bash
chmod +x welcome.py
./welcome.py
```

---

# 2. Variables and Data Types

Variables store data in memory for later use.

```python
advice = "Don't panic"
ultimate_answer = 42
potential_question = 6 * 7
confident = True
something_false = False
problems = None
```

## Data Types

### Strings

```python
message = "Hello World"
```

### Integers

```python
age = 30
```

### Booleans

```python
logged_in = True
```

### None

```python
result = None
```

Used to represent the absence of a value.

---

# 3. Mathematical Operations

Python supports standard arithmetic operations.

```python
10 + 10
20 - 10
5 * 5
10 / 5
```

Storing results:

```python
add = 10 + 10
sub = 20 - 10
multi = 5 * 5
div = 10 / 5
```

Using variables:

```python
result = (add * sub) - (multi * div)

print(result)
```

Output:

```text
150
```

---

# 4. Conditional Statements

Conditional statements control program flow.

## If / Else

```python
happy = True

if happy:
    print("Happy and we know it!")
else:
    print("Not happy...")
```

## If / Elif / Else

```python
happy = 2

if happy == 1:
    print("Happy and we know it!")
elif happy == 2:
    print("Excited about it!")
else:
    print("Not happy...")
```

---

# 5. Loops

Loops repeat actions until a condition is met.

## While Loop

```python
counter = 0

while counter < 5:
    print(f"Hello #{counter}")
    counter += 1
```

Output:

```text
Hello #0
Hello #1
Hello #2
Hello #3
Hello #4
```

---

# 6. Formatted Strings (f-Strings)

F-strings allow dynamic values to be inserted into strings.

```python
name = "HTB"

print(f"Hello {name}")
```

Output:

```text
Hello HTB
```

Example with expressions:

```python
equation = f"The meaning of life might be {6 * 7}"
```

Output:

```text
The meaning of life might be 42
```

---

# 7. Lists

Lists store collections of values.

```python
groceries = [
    "Walnuts",
    "Grapes",
    "Bird seeds"
]
```

Accessing elements:

```python
print(groceries[0])
print(groceries[-1])
```

Output:

```text
Walnuts
Bird seeds
```

---

# 8. String Indexing and Slicing

Strings can be accessed like lists.

```python
word = "ABCDEF"
```

Individual characters:

```python
word[0]
word[-1]
```

Output:

```text
A
F
```

Substrings:

```python
word[:2]
word[2:]
word[2:4]
word[-2:]
```

Output:

```text
AB
CDEF
CD
EF
```

---

# 9. For Loops

Iterate through each item in a collection.

```python
groceries = [
    "Walnuts",
    "Grapes",
    "Bird seeds"
]

for food in groceries:
    print(f"I bought some {food} today.")
```

Output:

```text
I bought some Walnuts today.
I bought some Grapes today.
I bought some Bird seeds today.
```

---

# 10. Combining Loops

Example password generator:

```python
wordlist = [
    "password",
    "john",
    "qwerty",
    "admin"
]

for word in wordlist:
    counter = 0

    while counter < 100:
        print(f"{word}{counter}")
        counter += 1
```

This generates multiple password variations automatically.

---

# 11. Functions

Functions allow code reuse and organization.

## Basic Function

```python
def f(x):
    return 2 * x + 5
```

Using the function:

```python
result = f(5)

print(result)
```

Output:

```text
15
```

---

## Multiple Parameters

```python
def power_of(x, exponent):
    return x ** exponent
```

Example:

```python
print(power_of(4, 2))
```

Output:

```text
16
```

---

## Function Return Values

Returned values can be stored or passed directly to other functions.

```python
eight = power_of(2, 3)

print(eight)
```

Output:

```text
8
```

---

## Named Parameters

Named parameters improve readability.

```python
def print_sample_invitation(
    mother,
    father,
    child,
    teacher,
    event
):
    sample_text = f"""
Dear {mother} and {father}.

{teacher} and I would love to see you both as well as {child}
at our {event} tomorrow evening.

Best regards,
Principal G. Sturgis.
"""

    print(sample_text)
```

Function call:

```python
print_sample_invitation(
    mother="Karen",
    father="John",
    child="Noah",
    teacher="Tina",
    event="Pizza Party"
)
```

---

# 12. Scope

Python executes code from top to bottom.

Variables created inside functions are local to that function.

```python
def greet():
    message = "Hello World"

    print(message)
```

The variable `message` cannot be accessed outside of the function.

---

# Skills Demonstrated

* Python script execution
* Python IDLE usage
* Shebang execution
* Variables and data types
* Mathematical operations
* Conditional statements
* While loops
* For loops
* Lists and indexing
* String slicing
* Formatted strings (f-strings)
* Function creation
* Function parameters
* Return values
* Named arguments
* Variable scope
* Basic automation concepts

---

# Technologies Used

* Python 3
* Command Line Interface (CLI)
* Linux Environment
* Visual Studio Code

---

# Key Takeaways

This project demonstrates the foundational Python concepts required for scripting, automation, cybersecurity tooling, and software development. By understanding variables, loops, conditionals, lists, and functions, developers can build reusable and maintainable code that scales into more advanced topics such as classes, modules, APIs, and automation frameworks.

---

## Author

Created as part of Python Fundamentals training and cybersecurity skill development.
