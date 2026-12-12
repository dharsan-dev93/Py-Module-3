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
```python
text = "google"
reverse = ""

for char in text:
    reverse = char + reverse

if text == reverse:
    print(text, "is a palindrome")
else:
    print(text, "is not a palindrome")
```

## Output
```text
google is not a palindrome
```

![Program and output](image/04_palindrome.png)

## Result
Thus, the Python program to check whether a string is a palindrome without using a built-in palindrome function was executed successfully.
