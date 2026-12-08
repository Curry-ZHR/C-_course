# C++ 课程与 ACM 练习

**中文** · [English](exercises/README.en.md)

这里收录了我以前做的 C++ 课程习题和 ACM 算法练习。课程代码大多沿用当时的题号，有些算法题也保留了不同写法和调试草稿。

## 练习索引

源码、调试草稿和历史编译产物都集中在练习目录。 [`exercises/`](exercises/)

| 内容 | 代表文件 |
| --- | --- |
| 基础语法与控制流 | [`2-1.cpp`](exercises/2-1.cpp) 的摄氏与华氏温度转换、[`2-5.cpp`](exercises/2-5.cpp) 的成绩分级 |
| 类与字符串 | [`5-4.cpp`](exercises/5-4.cpp) 的电子时钟、[`5-7字符串.cpp`](exercises/5-7字符串.cpp) 的字符串类 |
| 继承、运算符重载与多态 | [`6-4.cpp`](exercises/6-4.cpp) 的虚继承、[`7-2.cpp`](exercises/7-2.cpp) 的坐标运算符重载、[`7-6.cpp`](exercises/7-6.cpp) 的抽象图形类 |
| ACM 算法题 | [`acm_4_c.cpp`](exercises/acm_4_c.cpp) 的优先队列与集合、[`acm_5_a.cpp`](exercises/acm_5_a.cpp) 的文本处理、[`acm_6_c.cpp`](exercises/acm_6_c.cpp) 的零钱计数与动态规划 |
| 图遍历草稿 | [`DFS算法.cpp`](exercises/DFS算法.cpp) 的邻接表与深度优先遍历 |

## 编译并运行一道题

大多数习题各有一个 `main()`，可以用 `g++` 单独编译。下面运行 [`acm_1.cpp`](exercises/acm_1.cpp) 的 A + B 示例，输入 `2 3`，输出 `5`。

```bash
git clone git@github.com:Curry-ZHR/C-_course.git
cd C-_course/exercises
g++ -std=c++11 acm_1.cpp -o acm_1
printf '2 3\n' | ./acm_1
```

仓库中的 `.exe` 是当时生成的 Windows 可执行文件。在 macOS 或 Linux 上可以按上面的方式从源码重新编译。部分源码中的中文使用 GBK 编码，遇到乱码时可在编辑器里用 GBK 重新打开，或将副本转成 UTF-8 后再编译。
