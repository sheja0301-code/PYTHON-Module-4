## SHEJASHRI L J (26016939)
# PYTHON – MODULE 4

## Python Programming

This repository contains Python programs based on Classes and Objects, Dictionary Operations, Exception Handling, and File Handling.

---

## 1. Classes and Objects in Python: Calculate the Area of a Circle

### 🎯 Aim
To write a Python program using classes and objects to calculate the area of a circle.

### 🧠 Algorithm
1. Import the `math` module.
2. Create a class named `Circle`.
3. Initialize the radius using a constructor.
4. Define a method to calculate the area using the formula π × radius × radius.
5. Create an object and display the area.

### 🧾 Program
```python
import math

class Circle:
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return math.pi * self.radius * self.radius

r = float(input("Enter the radius: "))
c = Circle(r)
print("Area of circle:", c.area())
```

### Output
```text
Enter the radius: 5
Area of circle: 78.53981633974483
```

### Result
Thus, the Python program to calculate the area of a circle using classes and objects was executed successfully.

---

## 2. Dictionary Operations in Python: Merging Two Dictionaries

### 🎯 Aim
To write a Python program that merges two dictionaries and combines their key-value pairs.

### 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2`.
2. Use the `update()` method to merge the second dictionary into the first dictionary.
3. Display the merged dictionary.

### 🧾 Program
```python
dict1 = {'a': 10, 'b': 20}
dict2 = {'c': 30, 'd': 40}

dict1.update(dict2)

print("Merged Dictionary:", dict1)
```

### Output
```text
Merged Dictionary: {'a': 10, 'b': 20, 'c': 30, 'd': 40}
```

### Result
Thus, the Python program to merge two dictionaries using the update() method was executed successfully.

---

## 3. Dictionary – Python Program to Sort a Dictionary by Keys and Values

### 🎯 Aim
To write a Python program that sorts a dictionary's keys and values in ascending order.

### 🧠 Algorithm
1. Define a dictionary with key-value pairs.
2. Use `sorted()` to sort the dictionary by keys.
3. Convert the sorted items into a dictionary using `dict()`.
4. Use `sorted()` with `key=lambda x: x[1]` to sort by values.
5. Display both sorted dictionaries.

### 🧪 Program
```python
my_dict = {'b': 20, 'd': 10, 'a': 40, 'c': 30}

sort_keys = dict(sorted(my_dict.items()))
print("Dictionary sorted by keys:", sort_keys)

sort_values = dict(sorted(my_dict.items(), key=lambda x: x[1]))
print("Dictionary sorted by values:", sort_values)
```

### Output
```text
Dictionary sorted by keys: {'a': 40, 'b': 20, 'c': 30, 'd': 10}
Dictionary sorted by values: {'d': 10, 'b': 20, 'c': 30, 'a': 40}
```

### Result
Thus, the Python program to sort a dictionary by keys and values was executed successfully.

---

## 4. Exception Handling in Python: Avoiding Index Errors

### 🎯 Aim
To write a Python program that handles an IndexError when trying to access an element beyond the available range of a list.

### 🧠 Algorithm
1. Define a list with integer elements.
2. Use a `try` block to access an element using the given index.
3. Use an `except IndexError` block to handle an invalid index.
4. Use an `except ValueError` block to handle invalid input.
5. Display the appropriate message.

### 🧾 Program
```python
my_list = [10, 20, 30, 40, 50]

try:
    n = int(input("Enter the index: "))
    print("Element:", my_list[n])

except IndexError:
    print("Error: Index is out of range")

except ValueError:
    print("Error: Please enter a valid number")
```

### Output
```text
Enter the index: 10
Error: Index is out of range
```

### Result
Thus, the Python program to handle index errors using exception handling was executed successfully.

---

## 5. File Handling in Python: Count Lines Not Starting with 'T'

### 🎯 Aim
To write a Python program that counts the number of lines in a text file that do not start with the alphabet 'T'.

### 🧠 Algorithm
1. Open the file `sample.txt` in write mode and add some lines.
2. Initialize a counter to zero.
3. Open the file in read mode.
4. Read each line and check whether it starts with 'T'.
5. If the line does not start with 'T', increment the counter.
6. Display the total count.

### 🧾 Program
```python
with open("sample.txt", "w") as file:
    file.write("This is Python\n")
    file.write("Hello World\n")
    file.write("Today is Monday\n")
    file.write("Welcome to Python\n")

count = 0

with open("sample.txt", "r") as file:
    for line in file:
        if not line.startswith('T'):
            count += 1

print("Number of lines not starting with 'T':", count)
```

### Output
```text
Number of lines not starting with 'T': 2
```

### Result
Thus, the Python program to count the lines that do not start with the letter 'T' was executed successfully.

---

## Conclusion

All the above Python programs were implemented and executed successfully. This module helped to understand classes and objects, dictionary operations, exception handling, and file handling in Python.
