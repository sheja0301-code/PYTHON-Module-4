# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```
my_dict = {'b': 20, 'd': 10, 'a': 40, 'c': 30}

sort_keys = dict(sorted(my_dict.items()))
print("Dictionary sorted by keys:", sort_keys)

sort_values = dict(sorted(my_dict.items(), key=lambda x: x[1]))
print("Dictionary sorted by values:", sort_values)
```

## Output
```
Dictionary sorted by keys: {'a': 40, 'b': 20, 'c': 30, 'd': 10}
Dictionary sorted by values: {'d': 10, 'b': 20, 'c': 30, 'a': 40}
```
## Result
Thus, the Python program to sort a dictionary by keys and values was executed successfully.
