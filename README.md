<div align="center">

# 💜 C# Learning Course

**From the first line of code to practical engineering projects.**

![C#](https://img.shields.io/badge/C%23-.NET%2010-8250DF?style=for-the-badge&logo=dotnet&logoColor=white)
![Exercises](https://img.shields.io/badge/Exercises-100-475569?style=for-the-badge)
![Modules](https://img.shields.io/badge/Modules-13-475569?style=for-the-badge)
![Status](https://img.shields.io/badge/Learning-In%20progress-16803C?style=for-the-badge)

[📘 Workbook](./CSharp_Practice_Workbook.pdf) · [🗺️ Roadmap](#-course-roadmap) · [💻 Getting started](#-getting-started)

</div>

---

## 👋 Why I built this

I want to become a better programmer by building things, not just reading about syntax. This repository is my hands-on learning journal for C#, where I work through small challenges, learn from mistakes and improve my solutions one exercise at a time.

I am especially interested in robotics and industrial automation, so many exercises connect programming fundamentals with engineering problems: production counters, Cartesian coordinates, cycle times and position tolerances.

With C# I want to explore static typing, the .NET ecosystem and a more structured approach to building applications. The goal is progress, not perfection.

## 📘 Practice workbook

[**Download the modern 100-exercise PDF workbook**](./CSharp_Practice_Workbook.pdf) — 103 A4 pages in English, with a clickable module index, one exercise per page, hints and expected results where provided, space for tests and notes, 10 Full Projects, and a resource guide. Download the [repository ZIP](https://github.com/brunobraga66/csharp-learning-course/archive/refs/heads/main.zip) to study offline with the supplied sample inputs.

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
| [10 · Applied Programming](./exercises/10_Applied_Programming/) | Applied practice and validation | 45–60 |
| [11 · Testing and Reliability](./exercises/11_Testing_and_Reliability/) | Applied practice and validation | 61–75 |
| [12 · Data Processing](./exercises/12_Data_Processing/) | Applied practice and validation | 76–90 |
| [13 · Full Projects](./exercises/13_Full_Projects/) | Applied practice and validation | 91–100 |

**Current focus:** Start with the fundamentals and build confidence one console program at a time.

## 💻 Getting started

Install [the .NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0), [Visual Studio Code](https://code.visualstudio.com/) and [Git](https://git-scm.com/).

```bash
git clone https://github.com/brunobraga66/csharp-learning-course.git
cd csharp-learning-course
cd solutions/01_Fundamentals/ex01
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

<details>
<summary>10 · Applied Programming</summary>

- [45 — Rolling average](./exercises/10_Applied_Programming/ex45/Program.cs)
- [46 — Calibration](./exercises/10_Applied_Programming/ex46/Program.cs)
- [47 — Unit conversion](./exercises/10_Applied_Programming/ex47/Program.cs)
- [48 — Interpolation](./exercises/10_Applied_Programming/ex48/Program.cs)
- [49 — Cycle histogram](./exercises/10_Applied_Programming/ex49/Program.cs)
- [50 — Downtime](./exercises/10_Applied_Programming/ex50/Program.cs)
- [51 — Shift clock](./exercises/10_Applied_Programming/ex51/Program.cs)
- [52 — Coordinate transform](./exercises/10_Applied_Programming/ex52/Program.cs)
- [53 — Rate limiter simulation](./exercises/10_Applied_Programming/ex53/Program.cs)
- [54 — Batch splitting](./exercises/10_Applied_Programming/ex54/Program.cs)
- [55 — Quality gate](./exercises/10_Applied_Programming/ex55/Program.cs)
- [56 — Sequence tracking](./exercises/10_Applied_Programming/ex56/Program.cs)
- [57 — Priority queue simulation](./exercises/10_Applied_Programming/ex57/Program.cs)
- [58 — State history](./exercises/10_Applied_Programming/ex58/Program.cs)
- [59 — Debounce simulation](./exercises/10_Applied_Programming/ex59/Program.cs)
- [60 — Energy estimate](./exercises/10_Applied_Programming/ex60/Program.cs)

</details>

<details>
<summary>11 · Testing and Reliability</summary>

- [61 — Boundary tests](./exercises/11_Testing_and_Reliability/ex61/Program.cs)
- [62 — Invalid numbers](./exercises/11_Testing_and_Reliability/ex62/Program.cs)
- [63 — Zero denominator](./exercises/11_Testing_and_Reliability/ex63/Program.cs)
- [64 — Floating point](./exercises/11_Testing_and_Reliability/ex64/Program.cs)
- [65 — Empty data](./exercises/11_Testing_and_Reliability/ex65/Program.cs)
- [66 — Duplicate keys](./exercises/11_Testing_and_Reliability/ex66/Program.cs)
- [67 — Range checks](./exercises/11_Testing_and_Reliability/ex67/Program.cs)
- [68 — Overflow checks](./exercises/11_Testing_and_Reliability/ex68/Program.cs)
- [69 — Error context](./exercises/11_Testing_and_Reliability/ex69/Program.cs)
- [70 — Deterministic tests](./exercises/11_Testing_and_Reliability/ex70/Program.cs)
- [71 — Regression tests](./exercises/11_Testing_and_Reliability/ex71/Program.cs)
- [72 — Separation of concerns](./exercises/11_Testing_and_Reliability/ex72/Program.cs)
- [73 — Resource cleanup](./exercises/11_Testing_and_Reliability/ex73/Program.cs)
- [74 — CLI validation](./exercises/11_Testing_and_Reliability/ex74/Program.cs)
- [75 — Benchmark](./exercises/11_Testing_and_Reliability/ex75/Program.cs)

</details>

<details>
<summary>12 · Data Processing</summary>

- [76 — CSV import](./exercises/12_Data_Processing/ex76/Program.cs)
- [77 — Production total](./exercises/12_Data_Processing/ex77/Program.cs)
- [78 — Group by machine](./exercises/12_Data_Processing/ex78/Program.cs)
- [79 — Daily report](./exercises/12_Data_Processing/ex79/Program.cs)
- [80 — Quality metrics](./exercises/12_Data_Processing/ex80/Program.cs)
- [81 — CSV validation](./exercises/12_Data_Processing/ex81/Program.cs)
- [82 — Join data](./exercises/12_Data_Processing/ex82/Program.cs)
- [83 — Configuration](./exercises/12_Data_Processing/ex83/Program.cs)
- [84 — Alarm log](./exercises/12_Data_Processing/ex84/Program.cs)
- [85 — Alarm ranking](./exercises/12_Data_Processing/ex85/Program.cs)
- [86 — Position path](./exercises/12_Data_Processing/ex86/Program.cs)
- [87 — Inventory valuation](./exercises/12_Data_Processing/ex87/Program.cs)
- [88 — Report export](./exercises/12_Data_Processing/ex88/Program.cs)
- [89 — Round trip](./exercises/12_Data_Processing/ex89/Program.cs)
- [90 — Multi-file validation](./exercises/12_Data_Processing/ex90/Program.cs)

</details>

<details>
<summary>13 · Full Projects</summary>

- [91 — Production dashboard](./exercises/13_Full_Projects/ex91/Program.cs)
- [92 — Inventory manager](./exercises/13_Full_Projects/ex92/Program.cs)
- [93 — Alarm analysis toolkit](./exercises/13_Full_Projects/ex93/Program.cs)
- [94 — Robot path analyser](./exercises/13_Full_Projects/ex94/Program.cs)
- [95 — Quality inspection system](./exercises/13_Full_Projects/ex95/Program.cs)
- [96 — Maintenance scheduler](./exercises/13_Full_Projects/ex96/Program.cs)
- [97 — Shift report generator](./exercises/13_Full_Projects/ex97/Program.cs)
- [98 — Configuration manager](./exercises/13_Full_Projects/ex98/Program.cs)
- [99 — Data audit tool](./exercises/13_Full_Projects/ex99/Program.cs)
- [100 — Engineering toolkit](./exercises/13_Full_Projects/ex100/Program.cs)

</details>

## 📦 Resources

[Download sample input files](./resources/) for file-based exercises. Run from the repository root or pass the input path explicitly. The final chapter (91–100) contains complete projects with deliverables and acceptance checks.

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
