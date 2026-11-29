# Data Structures Course

Course work for a university data structures course (CS 221), in C++, with a later revision of the core concepts in Python.

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

## Overview

This repository collects the assignments and the semester project from a third-semester data structures course. The assignments cover dynamic memory, matrices and sorting algorithms in C++. The project is a console-based cellular network simulation built on custom stack and tower classes. A separate folder revisits built-in and custom data structures in Python.

## What's inside

| Item | Topic | Files |
|------|-------|-------|
| Assignment 1 | Class that dynamically allocates a 3D character array, with fill and display functions | [Problem](Assignment1Problem) · [Solution](CS221_Assignment1.cpp) |
| Assignment 2 | 2D matrix class with user-defined sizes and a multiply function that checks dimension compatibility | [Problem](Assignment2_Problem) · [Solution](CS221_Assignment2_2020024.cpp) |
| Assignment 3 | Sorting class with random array generation and bubble, merge and bucket sort, plus a timing comparison table | [Problem](Assignment3_Problem) · [Solution](CS221_Assignment3_2020024.cpp) · [Results](CS221_Assignment3_2020024.xlsx) |
| Project | Cellular Network System: console menu for customers and employees, using custom `Towers`, `customer` and stack (linked-node) classes | [Folder](Data%20Structure%20Project/) · [Main](Data%20Structure%20Project/project.cpp) · [Class diagram](Data%20Structure%20Project/Class%20diagram%202020024.pdf) |
| Revision: built-in | Python list, tuple, set and dict | [Folder](Data%20Structure%20Revision/Builtin%20Data%20Structures/) |
| Revision: custom | Singly linked list construction and operations in Python | [Folder](Data%20Structure%20Revision/Custom%20Data%20Structures/) |

## Tech stack

- C++ (assignments and project)
- Python 3 (revision notes)

## How to run

C++ assignments (any C++ compiler, e.g. g++):

```bash
g++ CS221_Assignment1.cpp -o assignment1
./assignment1
```

Project (includes `windows.h`, so it builds on Windows, e.g. with MinGW):

```bash
cd "Data Structure Project"
g++ project.cpp -o project
project.exe
```

Python revision scripts:

```bash
python "Data Structure Revision/Custom Data Structures/Linked List operations.py"
```

## Project structure

```
.
├── Assignment{1,2,3}_Problem       # problem statements
├── CS221_Assignment{1,2,3}*.cpp    # solutions
├── CS221_Assignment3_2020024.xlsx  # sorting timing results
├── Data Structure Project/         # cellular network system project (C++)
└── Data Structure Revision/        # Python revision of built-in and custom structures
```

---

Built by [Abdullah Khan](https://abdullahkhan-data.github.io) · [LinkedIn](https://www.linkedin.com/in/ak901d)
