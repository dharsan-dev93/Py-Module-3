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
```python
import re

items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

filtered = []
for word in items:
    if not re.search(r'e', word):
        filtered.append(word)

print("Words without 'e':", filtered)
```

## Output
```text
Words without 'e': ['goal', 'sit']
```

![Program and output](image/02_regex_filter.png)

## Result
Thus, the Python program to filter words without the letter `e` using regular expressions was executed successfully.
