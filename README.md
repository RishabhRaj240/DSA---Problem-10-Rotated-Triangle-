# Rotated Triangle Pattern in C++

A beginner-friendly C++ program that demonstrates pattern printing using nested loops.

This project generates a **Rotated Triangle Pattern**, where the number of stars first increases row by row and then decreases symmetrically. It is a popular pattern problem from Striver's A2Z DSA Sheet and helps strengthen understanding of nested loops and pattern generation.

---

## 📌 Features

* Prints a Rotated Triangle Star Pattern
* Uses nested `for` loops
* Demonstrates increasing and decreasing sequences
* Beginner-friendly implementation
* Helps develop logical thinking and pattern recognition skills

---

## 🛠️ Technologies Used

* C++
* Standard Input/Output (`iostream`)

---

## 📂 Problem Statement

Given an integer `N`, print a rotated triangle pattern using stars (`*`).

### Example

For:

```txt
N = 5
```

Output:

```txt
*
**
***
****
*****
****
***
**
*
```

---

## 📸 Screenshot

<img width="1210" height="777" alt="Screenshot 2026-06-25 084042" src="https://github.com/user-attachments/assets/2c986728-d009-4102-960f-d6f617c4a00b" />

Example folder structure:

```txt
project-folder/
│
├── main.cpp
├── README.md
└── screenshots/
    └── output.png
```

---

## 💻 Source Code

```cpp
void nStarTriangle(int n) {

    for (int i = 0; i <= n; i++) {
        for (int j = 0; j < i; j++) {
            cout << "*";
        }
        cout << endl;
    }

    for (int i = n - 1; i >= 1; i--) {
        for (int j = 1; j <= i; j++) {
            cout << "*";
        }
        cout << endl;
    }
}
```

---

## ▶️ How to Run

1. Compile the program:

```bash
g++ main.cpp -o main
```

2. Run the executable:

```bash
./main
```

3. Enter the value of `N`.

---

## 📸 Example Output

### Input

```txt
4
```

### Output

```txt
*
**
***
****
***
**
*
```

---

## 📖 Learning Concepts

This project helps beginners understand:

* Nested loops
* Pattern printing
* Increasing and decreasing sequences
* Loop control statements
* Symmetry in programming
* Algorithmic thinking

---

## 🔍 Pattern Explanation

### Upper Triangle

The first loop prints an increasing number of stars:

```cpp
for (int i = 0; i <= n; i++)
```

Output:

```txt
*
**
***
****
*****
```

### Lower Triangle

The second loop prints a decreasing number of stars:

```cpp
for (int i = n - 1; i >= 1; i--)
```

Output:

```txt
****
***
**
*
```

Combining both sections creates the Rotated Triangle Pattern.

---

## ⏱️ Complexity Analysis

### Time Complexity

```txt
O(N²)
```

### Space Complexity

```txt
O(1)
```

Only loop variables are used.

---

## 👨‍💻 Author

Developed as a beginner-friendly C++ practice project for learning nested loops, pattern printing, and problem-solving techniques.
