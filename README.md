<div align="center">

# 📊 Student Grade Tracker

**A fast, simple Java console utility to record student grades, calculate statistics, and print a clean summary report.**

![Java](https://img.shields.io/badge/Java-Console_App-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Data Structures](https://img.shields.io/badge/Uses-ArrayList-4B8BBE?style=for-the-badge)

[Features](#-key-features) • [Sample Run](#-sample-run) • [Getting Started](#-getting-started) • [Project Structure](#-project-structure)

</div>

---

## 📖 Overview

**Student Grade Tracker** is a beginner-friendly **Java** command-line program that accepts student names and numeric scores, stores them dynamically in an `ArrayList<Student>`, computes the class **average**, **highest**, and **lowest** grades, and outputs a neatly formatted summary table.

---

## ✨ Key Features

- 📥 **Dynamic Student Entry** — Supports any number of students at runtime via `ArrayList<Student>`.
- 🧮 **Automatic Analytics** — Calculates the **Average Grade**, **Highest Grade**, and **Lowest Grade** in a single pass.
- 📋 **Formatted Summary Report** — Displays each student alongside their grade followed by key performance stats.
- 🧱 **Simple OOP Model** — Uses a dedicated `Student` class (`name`, `grade`) separate from the runner logic in `StudentGradeTracker`.

---

## 🖥️ Sample Run

```text
Enter number of students: 3

Student 1
Enter name: Alice
Enter grade: 88.5

Student 2
Enter name: Bob
Enter grade: 94.0

Student 3
Enter name: Charlie
Enter grade: 76.5

===== STUDENT GRADE SUMMARY =====
Name		Grade
----------------------------
Alice		88.5
Bob		94.0
Charlie		76.5

Average Grade: 86.33333333333333
Highest Grade: 94.0
Lowest Grade: 76.5
```

---

## 🚀 Getting Started

### Prerequisites

- **JDK 8** or higher installed and added to `PATH`

### Compile & Run

```bash
git clone https://github.com/satyananda-123/Student-Grade-Tracker.git
cd Student-Grade-Tracker
javac StudentGradeTracker.java
java StudentGradeTracker
```

---

## 📁 Project Structure

```text
Student-Grade-Tracker/
├── StudentGradeTracker.java   # Student model & summary calculation program
└── README.md                  # Project documentation
```

---

## 💡 Ideas for Future Enhancement

- Guard against `n <= 0` to prevent accessing an empty list.
- Display the names of the top-scoring and lowest-scoring students alongside their grades.
- Format the average grade to two decimal places (`printf("%.2f")`) and add letter grade mapping.
- Export grade reports to a CSV or text file.

---

## 👨‍💻 Author

**Satyananda Sahoo** — [@satyananda-123](https://github.com/satyananda-123)

<div align="center">

⭐ *If this helped you practice Java basics, give it a star!*

</div>
