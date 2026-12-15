# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
~~~
t = (10, 20, 30, 40, 50)

n = int(input("Enter an element: "))

found = False

for i in t:
    if i == n:
        found = True
        break

if found:
    print("Element Exists")
else:
    print("Element Does Not Exist")
~~~
## Output
<img width="265" height="58" alt="image" src="https://github.com/user-attachments/assets/a771668e-9856-40e4-98c4-5256dcd7f374" />

## Result
Thus, the program has been successfully executed.
