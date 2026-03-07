📘 Pyramid Star Pattern in Python

📌 Overview

This Python program prints a centered pyramid star (*) pattern using loops and string multiplication.
It demonstrates fundamental programming concepts such as loops, string repetition, and pattern formation.

The program generates a symmetric pyramid where the number of stars increases on each row.

⚙️ Source Code
rows = 5

for i in range(1, rows + 1):
    print(" " * (rows - i) + "*" * (2*i - 1))
🧠 How It Works
1️⃣ Define the Number of Rows
rows = 5

Determines the height of the pyramid.

The pyramid will have 5 rows.

2️⃣ Loop Through Each Row
for i in range(1, rows + 1):

Iterates from 1 to the total number of rows.

Each iteration represents a new row in the pyramid.

3️⃣ Print Leading Spaces
" " * (rows - i)

Adds spaces before the stars.

Ensures the pyramid stays center-aligned.

4️⃣ Print Stars
"*" * (2*i - 1)

Generates an odd number of stars.

Pattern follows: 1, 3, 5, 7, 9.

▶️ Sample Output
    *
   ***
  *****
 *******
*********
🔑 Key Concepts Demonstrated

For loops

String multiplication

Pattern printing logic

Mathematical pattern formula (2*i - 1)

Text alignment using spaces

⏱️ Time Complexity

O(n²)
Each row prints multiple characters, and the number of characters increases per iteration.

🚀 Customization

You can change the pyramid height by modifying the rows variable:

rows = 7

This will produce a larger pyramid.

📚 Learning Outcomes

After understanding this program, you will learn:

How to design pattern-based algorithms

How string multiplication works in Python

How to create centered shapes in console output

How loops can control visual structures

<img width="1001" height="753" alt="image" src="https://github.com/user-attachments/assets/c30d69ae-608f-4c64-85fa-3dd54fe92991" />
