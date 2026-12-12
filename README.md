# 🧩 C Programming Problem Solutions

<p>
  <img alt="C" src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white">
  <img alt="GCC" src="https://img.shields.io/badge/GCC-compiler-4A4A55?style=for-the-badge&logo=gnu&logoColor=white">
  <img alt="Online judge style" src="https://img.shields.io/badge/online_judge-style-2F5D50?style=for-the-badge&logo=codeforces&logoColor=white">
  <img alt="Level: beginner" src="https://img.shields.io/badge/level-beginner-3FB950?style=for-the-badge">
</p>
<p>
  <img alt="Book: 52 problems" src="https://img.shields.io/badge/book-52_problems-E8A33D?style=for-the-badge&logo=bookstack&logoColor=white">
  <img alt="Solved: 12" src="https://img.shields.io/badge/solved-12-3FB950?style=for-the-badge">
  <img alt="Started: 4" src="https://img.shields.io/badge/started-4-D29922?style=for-the-badge">
  <img alt="Status: paused" src="https://img.shields.io/badge/status-paused_at_16-6E7681?style=for-the-badge">
</p>

After learning the basics of C, I started solving problems. These are my solutions, written in the classic online-judge style: read the number of test cases, solve each one and print the answer.

## 📖 The book

The problems come from **"52 Programming Problems and Solutions" (৫২টি প্রোগ্রামিং সমস্যা ও সমাধান) by Tamim Shahriar Subeen, Tahmid Rafi and Tamanna Nishat Rini**.

🙏 Thank you, Subeen sir and the co-authors, for a problem book in Bangla made for beginners like me.

- 🛒 Buy the book: [52 Programming Problems and Solutions on Rokomari](https://www.rokomari.com/book/112234/52-programming-problem-and-solution)
- ✍️ More books by Subeen sir: [Tamim Shahriar Subeen on Rokomari](https://www.rokomari.com/book/author/4207/tamim-shahriar-subeen)

## 📂 What's inside

Every problem has its own folder with a `main.c` inside. When I found a second way to solve one, it's in `main-v2.c`.

| # | Problem | In the book | Status |
| - | ------- | ----------- | ------ |
| 01 | [Even or odd](problems/01-even-or-odd) | জোড়-বিজোড় ১ | ✅ |
| 02 | [Even or odd for huge numbers](problems/02-even-or-odd-big-number) | জোড়-বিজোড় ২ | ✅ |
| 03 | [Count down from 1000 in rows of five](problems/03-countdown-in-rows) | অধোগামী সংখ্যা | ✅ |
| 04 | [All divisors of a number](problems/04-divisors) | ভাজক | ✅ |
| 05 | [Square star pattern](problems/05-square-pattern) | বাক্স ১ | ✅ |
| 06 | [Sum of the first and last digit](problems/06-first-and-last-digit-sum) | যোগফল নির্ণয় | ✅ + v2 |
| 07 | [Count the numbers in a line](problems/07-count-numbers) | সংখ্যা গণনা | ✅ |
| 08 | [Sort three numbers](problems/08-sort-three-numbers) | ছোট থেকে বড় | ✅ |
| 09 | [Is it a perfect square?](problems/09-perfect-square) | পূর্ণবর্গ সংখ্যা | ✅ + v2 |
| 10 | [Cricket run rate](problems/10-cricket-run-rate) | রান রেট ১ | ✅ |
| 11 | [Factorial](problems/11-factorial) | গৌণিক বা ফ্যাক্টরিয়াল | ✅ |
| 12 | [Factorial of 100](problems/12-factorial-100) | ফ্যাক্টরিয়াল ১০০ | 🚧 |
| 13 | [Tomi Miya's probability](problems/13-tomi-miyas-probability) | টমি মিয়ার প্রোবাবিলিটি | 🚧 |
| 14 | [Count a character in a sentence](problems/14-count-character) | অক্ষরের ঘনঘটা | ✅ |
| 15 | [Count letters](problems/15-count-letters) | অক্ষর গণনা | 🚧 |
| 16 | [Reverse words](problems/16-reverse-words) | শব্দ বিপর্যয় | 🚧 |

✅ solved · 🚧 started but not finished

### 📌 About the rest of the book

The book has 52 problems, but for some reason I couldn't finish it. I stopped at problem 16, so problems 17 to 52 aren't here. If you're curious about them, grab the book and give them a try. 🙂

## 🚀 Run a solution

```bash
cd problems/01-even-or-odd
gcc main.c -o main
./main
```

Most solutions expect the number of test cases first, then the input for each case. On Linux, add `-lm` when compiling problem 09, since it uses `math.h`.

---

Made by **Abdullah Al Jubayer** · [GitHub](https://github.com/abdullahaljubayer-101) · [Portfolio](https://abdullahaljubayer.com)
