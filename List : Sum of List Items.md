# List Operations in Python: Sum of List Items

## 🎯 Aim
To write a Python program that calculates the **sum of all elements** in a list.

## 🧠 Algorithm
1. Define a list of numbers.
2. Use Python’s built-in `sum()` function to calculate the total.
3. Print the result.

## 🧾 Program

numbers = [10, 20, 30, 40, 50]

total = 0

for num in numbers:

  total += num

print("List:", numbers)

print("Sum of all elements:", total)

## Output

List: [10, 20, 30, 40, 50]

Sum of all elements: 150

## Result
The program iterated through every element in [10, 20, 30, 40, 50], added each value to total (0 + 10 + 20 + 30 + 40 + 50), and printed the final sum 150.
