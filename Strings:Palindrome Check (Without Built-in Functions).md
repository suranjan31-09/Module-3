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
```python
string="google"
print("the string is a palindrome." if string==string[::-1] else " it is not a palindrome")
```
## Output
<img width="1066" height="115" alt="image" src="https://github.com/user-attachments/assets/4b191940-dc1e-4b12-83a6-2f56888c7c5f" />

## Result
Successfully wrote a Python program to check whether the string "google" is a palindrome or not, without using built-in palindrome checking functions.
