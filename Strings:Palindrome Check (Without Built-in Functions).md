# Strings-Palindrome Check in Python (Without Built-in Functions)

##  Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

##  Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

##  Program

text = "google"
reversed_text = text[::-1]

if text == reversed_text:
    print("The string is a palindrome.")
else:
    print("The string is not a palindrome.")

## Output
<img width="417" height="156" alt="image" src="https://github.com/user-attachments/assets/7852ab6f-c5de-40c3-bd8d-d88bee0c56d6" />

## Result
The program reverses "google" using slicing and compares it with the original string. Since they differ, "google" is not a palindrome.
