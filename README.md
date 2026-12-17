<h1 align="center">Strivers-A2Z-DSA</h1>

<p align="center">My C++ solutions to data structure and algorithm problems, grouped by topic and difficulty.</p>

---

[Quick start](#quick-start) · [What is inside](#what-is-inside) · [Project layout](#project-layout) · [License](#license)

---

This is a personal archive of solutions written while working through
data-structure and algorithm practice problems. It is kept so the work can be
revisited topic by topic. Each problem folder holds the question and the
solution side by side.

## Quick start

```bash
git clone https://github.com/X-Xer0/Strivers-A2Z-DSA.git
cd Strivers-A2Z-DSA
```

Gotcha: there is no build system and nothing to install. The `.cpp` files are
LeetCode-style solutions — a `Solution` class with no `main()` function — so
they are meant to be read next to their `question.md`, not run on their own.
Pick a topic folder, open a problem folder, and read the two files together.

## What is inside

Problems are grouped by topic, then by difficulty (Easy, Medium, or Hard).
Most folders contain a `question.md` describing the problem and a
`solution.cpp` with the C++ answer.

| Topic | C++ solutions |
|---|---:|
| [Arrays](Arrays) | 22 |
| [Binary Search](Binary%20Search) | 15 |
| [Binary Trees](Binary%20Trees) | 9 |
| [Bit Manipulation](Bit%20Manipulation) | 4 |
| [Greedy Algorithms](Greedy%20Algorithms) | 4 |
| [Hashing](Hashing) | 2 |
| [Linked Lists](Linked%20Lists) | 13 |
| [Maths](Maths) | 5 |
| [Recursion](Recursion) | 1 |
| [Strings](Strings) | 2 |

The [Stack](Stack) folder currently holds only a `question.md`, with no
solution file yet. Inside a topic, each problem sits in its own folder named
after the problem, such as `Arrays/Easy/Leetcode 26`.

## Project layout

```
Strivers-A2Z-DSA/
├── Arrays/           # Easy and Medium problems
├── Binary Search/
├── Binary Trees/     # Easy, Medium, and Hard problems
├── Linked Lists/
├── Maths/
├── Strings/
└── LICENSE
```

The remaining topic folders — Bit Manipulation, Greedy Algorithms, Hashing,
Recursion, and Stack — follow the same pattern. The repo root holds only the
topic folders, this README, and the license file.

## License

This project is under the MIT License, as stated in [LICENSE](LICENSE).
