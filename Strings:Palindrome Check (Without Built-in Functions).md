# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program

text = "google"

is_palindrome = True

left = 0

right = len(text) - 1

while left < right:

 if text[left] != text[right]:
 
   is_palindrome = False
   
   break
   
 left += 1
 
   right -= 1

if is_palindrome:

   print(f'"{text}" is a palindrome.')
   
else:

  print(f'"{text}" is not a palindrome.')


## Output

"google" is not a palindrome.


## Result
The program compared characters from both ends moving inward using a while loop (left starting at 0 and right at len(text) - 1). At index 0 and 5 ('g' vs 'e'), text[left] != text[right] was True, so is_palindrome became False, the loop stopped early, and the program printed "google" is not a palindrome.
