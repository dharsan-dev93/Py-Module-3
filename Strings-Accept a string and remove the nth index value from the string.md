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
def remove(s, n): a = "" for i in range(len(s)): if i != n: a += s[i] return a

text = input() n = int(input()) print(remove(text, n))

## Output
<img width="335" height="337" alt="13" src="https://github.com/user-attachments/assets/2b95d250-a906-44f1-afb1-17f35f9e14f1" />

## Result
Thus, the Python program to remove a character at the specified index was executed successfully.
