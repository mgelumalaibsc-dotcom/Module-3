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
~~~
s = input("Enter a string: ")

rev = ""

for i in range(len(s) - 1, -1, -1):
    rev = rev + s[i]

if s == rev:
    print("Palindrome")
else:
    print("Not Palindrome")
~~~
## Output
<img width="256" height="62" alt="image" src="https://github.com/user-attachments/assets/6b164498-0218-420c-bfd3-aaec27e96153" />

## Result
Thus, the program has been successfully executed .
