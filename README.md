<div align="center">

# 💜 C# Learning Course

**From the first line of code to practical engineering projects.**

![C#](https://img.shields.io/badge/C%23-.NET%2010-8250DF?style=for-the-badge&logo=dotnet&logoColor=white)
![Exercises](https://img.shields.io/badge/Exercises-44-475569?style=for-the-badge)
![Modules](https://img.shields.io/badge/Modules-09-475569?style=for-the-badge)
![Status](https://img.shields.io/badge/Learning-In%20progress-16803C?style=for-the-badge)

[📘 Workbook](./CSharp_Practice_Workbook_Public.pdf) · [🗺️ Roadmap](#-course-roadmap) · [💻 Getting started](#-getting-started)

</div>

---

## 👋 Why I built this

I want to become a better programmer by building things, not just reading about syntax. This repository is my hands-on learning journal for C#, where I work through small challenges, learn from mistakes and improve my solutions one exercise at a time.

I am especially interested in robotics and industrial automation, so many exercises connect programming fundamentals with engineering problems: production counters, Cartesian coordinates, cycle times and position tolerances.

With C# I want to explore static typing, the .NET ecosystem and a more structured approach to building applications. The goal is progress, not perfection.

## 📘 Practice workbook

The [complete PDF workbook](./CSharp_Practice_Workbook_Public.pdf) contains 44 exercises in English, with expected outputs and hints. It can be downloaded for offline practice. All industrial scenarios use fictional data for educational purposes; they are not production or safety-control software.

## 🗺️ Course roadmap

| Module | Topics | Exercises |
| :--- | :--- | :---: |
| 🧱 [01 · Fundamentals](./exercises/01_Fundamentals/) | Variables, input, arithmetic and formatting | 01–11 |
| 🔀 [02 · Conditions](./exercises/02_Conditions/) | Decisions, comparisons and validation | 12–17 |
| 🔁 [03 · Loops](./exercises/03_Loops/) | Iteration, counters and accumulators | 18–22 |
| 📦 [04 · Data Structures](./exercises/04_Data_Structures/) | Lists, tuples and dictionaries | 23–27 |
| 🧩 [05 · Methods](./exercises/05_Methods/) | Reusable methods and parameters | 28–31 |
| 🛡️ [06 · Error Handling](./exercises/06_Error_Handling/) | Robust inputs and exceptions | 32–34 |
| 🤖 [07 · Object-Oriented Programming](./exercises/07_OOP/) | Classes, state and polymorphism | 35–37 |
| 📁 [08 · File Handling](./exercises/08_File_Handling/) | Text, CSV and JSON | 38–40 |
| 🚀 [09 · Modules & Projects](./exercises/09_Modules_and_Projects/) | Reusable code and terminal applications | 41–44 |

**Current focus:** Start with the fundamentals and build confidence one console program at a time.

## 💻 Getting started

Install [the .NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0), [Visual Studio Code](https://code.visualstudio.com/) and [Git](https://git-scm.com/).

```bash
git clone https://github.com/brunobraga66/csharp-learning-course.git
cd csharp-learning-course
cd exercises/01_Fundamentals/ex01
dotnet run
```

Each exercise is an independent console project. Add your solution to `Program.cs` before running it; comment-only starter files have no entry point. Restore projects before working offline.

## 🛠️ How I learn

1. Read the problem and identify inputs, processing and outputs.
2. Write a solution independently.
3. Test normal cases, limits and invalid inputs where appropriate.
4. Refactor for clarity and consistency.
5. Commit the improvement with Git.

## 📁 Repository structure

```text
exercises/   # Original exercise statements and starter files
solutions/   # Working copies for your implementations
```

Keep `exercises/` unchanged and write your code in the matching file under `solutions/`. Unfinished working copies are intentionally empty of solutions. [Browse working copies](./solutions/).

## 📂 Exercise index

<details>
<summary>🧱 01 · Fundamentals (11 exercises)</summary>

- [01 — Hello World](./exercises/01_Fundamentals/ex01/Program.cs)
- [02 — Variables](./exercises/01_Fundamentals/ex02/Program.cs)
- [03 — User input](./exercises/01_Fundamentals/ex03/Program.cs)
- [04 — Basic calculator](./exercises/01_Fundamentals/ex04/Program.cs)
- [05 — Temperature converter](./exercises/01_Fundamentals/ex05/Program.cs)
- [06 — Rectangle calculator](./exercises/01_Fundamentals/ex06/Program.cs)
- [07 — Salary calculator](./exercises/01_Fundamentals/ex07/Program.cs)
- [08 — Time converter](./exercises/01_Fundamentals/ex08/Program.cs)
- [09 — Industrial production calculator](./exercises/01_Fundamentals/ex09/Program.cs)
- [10 — Robot movement calculator](./exercises/01_Fundamentals/ex10/Program.cs)
- [11 — Robot movement duration](./exercises/01_Fundamentals/ex11/Program.cs)

</details>

<details>
<summary>🔀 02 · Conditions (6 exercises)</summary>

- [12 — Even or odd](./exercises/02_Conditions/ex12/Program.cs)
- [13 — Number classification](./exercises/02_Conditions/ex13/Program.cs)
- [14 — Largest of three](./exercises/02_Conditions/ex14/Program.cs)
- [15 — Grade classifier](./exercises/02_Conditions/ex15/Program.cs)
- [16 — Robot position check](./exercises/02_Conditions/ex16/Program.cs)
- [17 — Safe division](./exercises/02_Conditions/ex17/Program.cs)

</details>

<details>
<summary>🔁 03 · Loops (5 exercises)</summary>

- [18 — Counting](./exercises/03_Loops/ex18/Program.cs)
- [19 — Multiplication table](./exercises/03_Loops/ex19/Program.cs)
- [20 — Sum of numbers](./exercises/03_Loops/ex20/Program.cs)
- [21 — Password attempts](./exercises/03_Loops/ex21/Program.cs)
- [22 — Production counter](./exercises/03_Loops/ex22/Program.cs)

</details>

<details>
<summary>📦 04 · Data Structures (5 exercises)</summary>

- [23 — List statistics](./exercises/04_Data_Structures/ex23/Program.cs)
- [24 — Remove duplicates](./exercises/04_Data_Structures/ex24/Program.cs)
- [25 — Robot position tuple](./exercises/04_Data_Structures/ex25/Program.cs)
- [26 — Inventory dictionary](./exercises/04_Data_Structures/ex26/Program.cs)
- [27 — Alarm summary](./exercises/04_Data_Structures/ex27/Program.cs)

</details>

<details>
<summary>🧩 05 · Methods (4 exercises)</summary>

- [28 — Reusable calculator](./exercises/05_Methods/ex28/Program.cs)
- [29 — Distance method](./exercises/05_Methods/ex29/Program.cs)
- [30 — Production capacity method](./exercises/05_Methods/ex30/Program.cs)
- [31 — Tolerance method](./exercises/05_Methods/ex31/Program.cs)

</details>

<details>
<summary>🛡️ 06 · Error Handling (3 exercises)</summary>

- [32 — Validated number input](./exercises/06_Error_Handling/ex32/Program.cs)
- [33 — Robust division](./exercises/06_Error_Handling/ex33/Program.cs)
- [34 — Validate robot speed](./exercises/06_Error_Handling/ex34/Program.cs)

</details>

<details>
<summary>🤖 07 · Object-Oriented Programming (3 exercises)</summary>

- [35 — Robot class](./exercises/07_OOP/ex35/Program.cs)
- [36 — Production counter class](./exercises/07_OOP/ex36/Program.cs)
- [37 — Robot subclasses](./exercises/07_OOP/ex37/Program.cs)

</details>

<details>
<summary>📁 08 · File Handling (3 exercises)</summary>

- [38 — Text log](./exercises/08_File_Handling/ex38/Program.cs)
- [39 — CSV production report](./exercises/08_File_Handling/ex39/Program.cs)
- [40 — JSON robot settings](./exercises/08_File_Handling/ex40/Program.cs)

</details>

<details>
<summary>🚀 09 · Modules & Projects (4 exercises)</summary>

- [41 — Reusable geometry class](./exercises/09_Modules_and_Projects/ex41/Program.cs)
- [42 — Calculator application](./exercises/09_Modules_and_Projects/ex42/Program.cs)
- [43 — Robot path analyser](./exercises/09_Modules_and_Projects/ex43/Program.cs)
- [44 — Production dashboard CLI](./exercises/09_Modules_and_Projects/ex44/Program.cs)

</details>

## 🌐 My learning series

- [🐍 Python](https://github.com/brunobraga66/python-learning-course)
- 💜 C# — **You are here**
- [🦀 Rust](https://github.com/brunobraga66/rust-learning-course)
- [🗃️ SQL](https://github.com/brunobraga66/sql-learning-course)
- [🐘 PostgreSQL](https://github.com/brunobraga66/postgresql-learning-course)
- [🏭 Structured Text](https://github.com/brunobraga66/structured-text-learning-course)
- [🔌 C](https://github.com/brunobraga66/c-learning-course)
- [🧠 Algorithms & Data Structures](https://github.com/brunobraga66/algorithms-and-data-structures-learning-course)
- [⚙️ C++](https://github.com/brunobraga66/cpp-learning-course)
- [🐧 Linux & Bash](https://github.com/brunobraga66/linux-bash-learning-course)
- [🐳 Docker](https://github.com/brunobraga66/docker-learning-course)
- [🌿 Git & GitHub](https://github.com/brunobraga66/git-learning-course)

---

<div align="center">

**Learn. Build. Test. Improve. Repeat.**

A personal learning project by [@brunobraga66](https://github.com/brunobraga66).

</div>
