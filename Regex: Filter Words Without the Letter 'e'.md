# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To filter and display all words from a list that do not contain the letter `e`, using regular expressions.

## 🧠 Algorithm
1. Import the `re` module.
2. Create a list of words and an empty result list.
3. Check each word using `re.search()`.
4. Add the word to the result list when the letter `e` is not found.
5. Print the filtered list.

## 🧾 Program
import re

l1 = [] items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

for i in items: if not re.search(r"e", i): l1.append(i)

print(l1)

## Output

<img width="603" height="292" alt="12" src="https://github.com/user-attachments/assets/1c10e326-db57-4335-b3dd-4e0e2a0d895d" />

## Result
Thus, the Python program to filter words without the letter `e` using regular expressions was executed successfully.
