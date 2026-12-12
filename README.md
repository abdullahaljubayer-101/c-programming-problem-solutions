# 🧩 C Programming Problem Solutions

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Level](https://img.shields.io/badge/level-beginner-2f5d50?style=flat-square)
![Status](https://img.shields.io/badge/status-in_progress-555?style=flat-square)

After learning the basics of C, I started solving problems. These are my solutions, written in the classic online-judge style: read the number of test cases, solve each one and print the answer.

## 📖 The book

The problems come from **"52 Programming Problems and Solutions" (৫২টি প্রোগ্রামিং সমস্যা ও সমাধান) by Tamim Shahriar Subeen, Tahmid Rafi and Tamanna Nishat Rini**.

🙏 Thank you, Subeen sir and the co-authors, for a problem book in Bangla made for beginners like me.

- 🛒 Buy the book: [52 Programming Problems and Solutions on Rokomari](https://www.rokomari.com/book/112234/52-programming-problem-and-solution)
- ✍️ More books by Subeen sir: [Tamim Shahriar Subeen on Rokomari](https://www.rokomari.com/book/author/4207/tamim-shahriar-subeen)

## 📂 What's inside

Every problem has its own folder with a `main.c` inside. When I found a second way to solve one, it's in `main-v2.c`.

| # | Problem | Status |
| - | ------- | ------ |
| 01 | [Even or odd](problems/01-even-or-odd) | ✅ |
| 02 | [Even or odd for huge numbers](problems/02-even-or-odd-big-number) | ✅ |
| 03 | [Count down from 1000 in rows of five](problems/03-countdown-in-rows) | ✅ |
| 04 | [All divisors of a number](problems/04-divisors) | ✅ |
| 05 | [Square star pattern](problems/05-square-pattern) | ✅ |
| 06 | [Sum of the first and last digit](problems/06-first-and-last-digit-sum) | ✅ + v2 |
| 07 | [Count words in a line](problems/07-count-words) | ✅ |
| 08 | [Sort three numbers](problems/08-sort-three-numbers) | ✅ |
| 09 | [Is it a perfect square?](problems/09-perfect-square) | ✅ + v2 |
| 10 | [Cricket run rate](problems/10-cricket-run-rate) | ✅ |
| 11 | [Factorial](problems/11-factorial) | ✅ |
| 12 | Unfinished | 🚧 |
| 13 | Unfinished | 🚧 |
| 14 | [Count a character in a sentence](problems/14-count-character) | ✅ |
| 15 | Unfinished | 🚧 |
| 16 | Unfinished | 🚧 |

## 🚀 Run a solution

```bash
cd problems/01-even-or-odd
gcc main.c -o main
./main
```

Most solutions expect the number of test cases first, then the input for each case. On Linux, add `-lm` when compiling problem 09, since it uses `math.h`.

---

Made by **Abdullah Al Jubayer** · [GitHub](https://github.com/abdullahaljubayer-101) · [Portfolio](https://abdullahaljubayer.com)
