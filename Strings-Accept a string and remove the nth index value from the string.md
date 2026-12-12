# Module-3
# 🧹 Strings - Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function `remove()` that accepts a string and an index.
2. Create an empty string to store the result.
3. Visit each character using a `for` loop.
4. Add the character to the result only when its index is not equal to the given index.
5. Read a string and an index from the user.
6. Check whether the index is valid, then print the modified string.

## 💻 Program
```python
def remove(string, n):
    result = ""
    for i in range(len(string)):
        if i != n:
            result += string[i]
    return result

text = input("Enter a string: ")
n = int(input("Enter index to remove: "))

if 0 <= n < len(text):
    print("New string:", remove(text, n))
else:
    print("Invalid index")
```

## Output
```text
Enter a string: Python
Enter index to remove: 2
New string: Pyhon
```

<img width="1100" height="670" alt="03_remove_index" src="https://github.com/user-attachments/assets/2e08b95d-bf89-4b22-bfea-06bd299f2055" />


## Result
Thus, the Python program to remove a character at the specified index was executed successfully.
