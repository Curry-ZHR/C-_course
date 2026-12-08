# C++ Coursework and ACM Practice

[中文](../README.md) · **English**

This repository contains C++ coursework and ACM programming exercises I worked on while learning. Most course exercises still use their original problem numbers. For some algorithm problems, I also kept alternate solutions and drafts I used while debugging.

## Exercise Index

The exercise directory contains the source files, debugging drafts, and original build outputs. [Browse the exercise files](../exercises/)

| Topic | Example files |
| --- | --- |
| Basic syntax and control flow | Celsius and Fahrenheit conversion in [`2-1.cpp`](2-1.cpp), and grade classification in [`2-5.cpp`](2-5.cpp) |
| Classes and strings | A digital clock in [`5-4.cpp`](5-4.cpp) and a string class in [`5-7字符串.cpp`](5-7字符串.cpp) |
| Inheritance, operator overloading, and polymorphism | Virtual inheritance in [`6-4.cpp`](6-4.cpp), coordinate operators in [`7-2.cpp`](7-2.cpp), and an abstract shape class in [`7-6.cpp`](7-6.cpp) |
| ACM programming problems | A priority queue and set in [`acm_4_c.cpp`](acm_4_c.cpp), text processing in [`acm_5_a.cpp`](acm_5_a.cpp), and coin-change counting with dynamic programming in [`acm_6_c.cpp`](acm_6_c.cpp) |
| Graph traversal draft | Adjacency lists and depth-first search in [`DFS算法.cpp`](DFS算法.cpp) |

## Build and Run an Exercise

Most exercises have their own `main()` and can be compiled one at a time with `g++`. The A + B example reads `2 3` and prints `5`. [`acm_1.cpp`](acm_1.cpp)

```bash
git clone git@github.com:Curry-ZHR/C-_course.git
cd C-_course/exercises
g++ -std=c++11 acm_1.cpp -o acm_1
printf '2 3\n' | ./acm_1
```

The `.exe` files are the original Windows build outputs. On macOS or Linux, build the exercise from source using the command above. Some source files use GBK for Chinese text. If the text looks garbled, reopen the file as GBK in your editor or save a UTF-8 copy before compiling.
