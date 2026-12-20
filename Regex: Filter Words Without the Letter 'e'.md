# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program

import re

words = ["apple", "banana", "cherry", "fig", "grape", "kiwi", "plum"]


filtered_words = [item for item in words if not re.search(r"e", item, re.IGNORECASE)]

print("Original list:", words)

print("Elements without 'e':", filtered_words)

## Output

Original list: ['apple', 'banana', 'cherry', 'fig', 'grape', 'kiwi', 'plum']

Elements without 'e': ['banana', 'fig', 'kiwi', 'plum']

## result

The program searched each element in words using re.search(r"e", item, re.IGNORECASE) and kept only those where no match was found (not ...), returning ['banana', 'fig', 'kiwi', 'plum'].

