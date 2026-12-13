# Strings - Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a palindrome without using a built-in palindrome-checking function.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Create an empty string to store the reverse.
3. Traverse each character and add it to the beginning of the reverse string.
4. Compare the original string with the reversed string.
5. Print whether the string is a palindrome.

## 🧾 Program
s = "google" rev = s[::-1]

if s == rev: print("Palindrome") else: print("Not a palindrome")
## Output
<img width="317" height="215" alt="14" src="https://github.com/user-attachments/assets/c7c0ab78-af45-4f30-a705-61f12d49c42b" />

## Result
Thus, the Python program to check whether a string is a palindrome without using a built-in palindrome function was executed successfully.
