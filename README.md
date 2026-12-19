# Python Pyramid Star Pattern

## 📌 Project Description
This project prints a **centered pyramid star pattern** using Python. It uses a `for` loop and string multiplication to print stars in an increasing order, with spaces to keep the pyramid properly aligned.

## 💻 Source Code

```python
rows = 5

for i in range(1, rows + 1):
    print(" " * (rows - i) + "*" * (2 * i - 1))
```

## 📤 Output

```text
    *
   ***
  *****
 *******
*********
```

## ⚙️ Concepts Used

- **For Loop:** Repeats the code for each row.
- **Range Function:** Controls the number of rows.
- **String Multiplication:** Repeats spaces and stars.
- **Pattern Printing:** Creates a centered pyramid shape.

## 🧠 How It Works

### 1. Define the Number of Rows
```python
rows = 5
```
Sets the height of the pyramid to 5 rows.

### 2. Iterate Through the Rows
```python
for i in range(1, rows + 1):
```
Runs the loop from 1 to 5.

### 3. Print Spaces and Stars
```python
print(" " * (rows - i) + "*" * (2 * i - 1))
```

- `" " * (rows - i)` prints leading spaces to center the pyramid.
- `"*" * (2 * i - 1)` prints stars in an increasing odd-number sequence (1, 3, 5, 7, 9).

## 🛠️ Requirements
- Python 3.x
- VS Code, PyCharm, or any Python editor.

## ▶️ How to Run

1. Save the code in a file named `pyramid_pattern.py`.
2. Open the terminal.
3. Run the following command:

```bash
python pyramid_pattern.py
```

## 🎯 Learning Objective
To understand Python `for` loops, the `range()` function, string multiplication, and basic pattern-printing logic.
