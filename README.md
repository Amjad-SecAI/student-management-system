# 🎓 Student Management System (CLI)

A robust, interactive command-line interface (CLI) application built with **Python** to manage student records and academic performance. This project implements full **CRUD operations** (Create, Read, Update, Delete) along with built-in data validation and statistical analysis features.

---

## 📌 Table of Contents
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Data Structure](#-data-structure)
- [Installation & Setup](#-installation--setup)
- [How to Use](#-how-to-use)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

- **Full CRUD Functionality:** Seamlessly add, display, search, update, and delete student records.
- **Data & Input Validation:** 
  - Prevents duplicate Student IDs.
  - Bulletproof exception handling (`try-except`) for grades, enforcing a logical range between `0` and `100`.
- **Advanced Statistical Insights:**
  - Instantly calculate the class average grade.
  - Dynamically identify the **Best Student** and **Worst Student**.
  - Track total student enrollment.
- **Result Filtering:** Group and display passing and failing students dynamically based on a standard passing threshold ($\ge 60$).

## 🛠️ Tech Stack

- **Language:** Python 3.x
- **Core Concepts:** 
  - In-memory data management using Python Lists and Dictionaries.
  - Modular functional programming.
  - Flow control, predictive loops, and error shielding.

## 🗂️ Data Structure

The system handles data dynamically in the memory using structured dictionaries mapped inside a list:

```python
students = [
    {
        "id": "101",
        "name": "Alex Morgan",
        "grade": 88.5
    }
]