# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program

items = ('p', 'y', 't', 'h', 'o', 'n', 8, 'code')

has_n = 'n' in items

has_8 = 8 in items

if has_n and has_8:

  print("Both 'n' and 8 exist in the tuple.")
  
elif has_n:

   print("'n' exists in the tuple, but 8 does not.")
   
elif has_8:

   print("8 exists in the tuple, but 'n' does not.")
   
else:

  print("Neither 'n' nor 8 exists in the tuple.")


## Output

Both 'n' and 8 exist in the tuple.


## Result
The program used 'n' in items and 8 in items to test membership inside the tuple ('p', 'y', 't', 'h', 'o', 'n', 8, 'code'). Because both expressions evaluated to True, the if branch ran and printed that both 'n' and 8 are present in the tuple.
