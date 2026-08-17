# Seven-Segment Display Simulator

A simple Python program that simulates a digital seven-segment display using `#` characters in the terminal.

##  About the Project

This project takes a non-negative integer from the user and displays each digit using a custom LED-style pattern.

For example, entering:

```text
123
```

produces a display where `1`, `2`, and `3` are shown side by side using `#` characters.

##  Technologies Used

* Python 3
* Lists
* Nested Lists
* `for` loops
* String indexing
* Type conversion

##  How It Works

The program stores the visual pattern of each digit (`0`–`9`) inside a nested list.

Each digit contains **5 rows** representing its LED-style appearance.

When the user enters a number:

1. The program takes the number as a string.
2. It processes each digit individually.
3. The digit is converted to an integer and used as an index.
4. The corresponding pattern is retrieved from the nested list.
5. The program prints the patterns row by row so that all digits appear side by side.

##  Example

### Input

```text
123
```

### Output

```text
  # ### ###
  #   #   #
  # ### ###
  # #     #
  # ### ###
```

## 🚀 How to Run

Make sure Python 3 is installed on your computer.

Run the program from the terminal:

```bash
python seven_segment_display.py
```

Then enter any non-negative integer when prompted.

## 📚 What I Learned

While building this project, I practiced:

* Working with nested lists
* Accessing list elements using indexes
* Using loops to process data
* Converting strings into integers
* Building formatted terminal output
* Breaking a programming problem into smaller steps

## 🎯 Purpose

This project was created as a Python practice exercise to improve programming logic, problem-solving, and understanding of data structures.

## 👨‍💻 Author

**Muhammad Hassan Mussana**
<br>
AI Engineer | Python Developer | Interested in Artificial Intelligence, Robotics, and Software Development.

