<div align="center">

<img src="./assets/readme-header.svg" alt="C# Learning Course — Developer Learning Series, Volume 02; 100 exercises, 13 modules, 10 full projects, 103 PDF pages" width="1080">

[**Practice workbook (PDF)**](./CSharp_Practice_Workbook.pdf) &nbsp;·&nbsp; [Course roadmap](#02--course-roadmap) &nbsp;·&nbsp; [Getting started](#03--getting-started) &nbsp;·&nbsp; [Exercise index](#06--exercise-index) &nbsp;·&nbsp; [Resources](./resources/)

</div>

---

## 01 / Overview

Explore C# and .NET through console applications, structured data, reusable methods, object-oriented design and reliable file processing.

This repository is part of my personal learning portfolio. The aim is to build, test and refine independent solutions, using fictional engineering examples rather than production systems.

| Study format | Environment | Workbook |
| :--- | :--- | :--- |
| Self-paced · English | .NET 10 | [103-page PDF](./CSharp_Practice_Workbook.pdf) |

**Current learning focus:** Start with the fundamentals and build confidence one console program at a time.

### Practice workbook

The offline edition contains all 100 exercises, a clickable module index, hints and expected results where provided, space for notes and test evidence, and a resource guide.

**[Open the workbook](./CSharp_Practice_Workbook.pdf)** · [Download PDF](https://github.com/brunobraga66/csharp-learning-course/raw/main/CSharp_Practice_Workbook.pdf) · [Download course ZIP](https://github.com/brunobraga66/csharp-learning-course/archive/refs/heads/main.zip)

## 02 / Course roadmap

| No. | Module | Exercises | Stage |
| :---: | :--- | :---: | :--- |
| 01 | [Fundamentals](./exercises/01_Fundamentals/) | 01–11 | Foundation |
| 02 | [Conditions](./exercises/02_Conditions/) | 12–17 | Foundation |
| 03 | [Loops](./exercises/03_Loops/) | 18–22 | Foundation |
| 04 | [Data Structures](./exercises/04_Data_Structures/) | 23–27 | Core practice |
| 05 | [Methods](./exercises/05_Methods/) | 28–31 | Core practice |
| 06 | [Error Handling](./exercises/06_Error_Handling/) | 32–34 | Core practice |
| 07 | [Object-Oriented Programming](./exercises/07_OOP/) | 35–37 | Core practice |
| 08 | [File Handling](./exercises/08_File_Handling/) | 38–40 | Core practice |
| 09 | [Modules and Projects](./exercises/09_Modules_and_Projects/) | 41–44 | Core practice |
| 10 | [Applied Programming](./exercises/10_Applied_Programming/) | 45–60 | Advanced practice |
| 11 | [Testing and Reliability](./exercises/11_Testing_and_Reliability/) | 61–75 | Advanced practice |
| 12 | [Data Processing](./exercises/12_Data_Processing/) | 76–90 | Advanced practice |
| 13 | [Full Projects](./exercises/13_Full_Projects/) | 91–100 | Capstone |

## 03 / Getting started

Install [the .NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0), [Visual Studio Code](https://code.visualstudio.com/) and [Git](https://git-scm.com/).

```bash
git clone https://github.com/brunobraga66/csharp-learning-course.git
cd csharp-learning-course
cd solutions/01_Fundamentals/ex01
dotnet run
```

Each exercise is an independent console project. Add your solution to `Program.cs` before running it; comment-only starter files have no entry point. Restore projects before working offline.

## 04 / Study workflow

| Step | Practice |
| :---: | :--- |
| 01 | Read the task in `exercises/` and identify the expected result. |
| 02 | Write an independent implementation in the matching `solutions/` file. |
| 03 | Use `resources/` where the exercise specifies an input. |
| 04 | Test normal, boundary and invalid cases; record the results. |
| 05 | Refactor for clarity and commit the improvement. |

```text
csharp-learning-course/
├── assets/       # README visual identity
├── exercises/    # Original task statements and hints
├── solutions/    # Independent implementations and working copies
├── resources/    # Fictional datasets and practice assets
├── CSharp_Practice_Workbook.pdf
└── README.md
```

[Browse solutions](./solutions/) · [Resource guide](./resources/README.md)

## 05 / Full projects

Exercises 91–100 combine multiple skills into larger practical deliverables with acceptance criteria. Selected projects:

| No. | Project |
| :---: | :--- |
| 91 | [Production dashboard](./exercises/13_Full_Projects/ex91/Program.cs) |
| 94 | [Robot path analyser](./exercises/13_Full_Projects/ex94/Program.cs) |
| 100 | [Engineering toolkit](./exercises/13_Full_Projects/ex100/Program.cs) |

[Browse all ten full projects](./exercises/13_Full_Projects/)

## 06 / Exercise index

Expand a module to browse every exercise. The original task files remain the reference.

<details>
<summary><strong>01 / Fundamentals</strong> · 11 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 01 | [Hello World](./exercises/01_Fundamentals/ex01/Program.cs) |
| 02 | [Variables](./exercises/01_Fundamentals/ex02/Program.cs) |
| 03 | [User input](./exercises/01_Fundamentals/ex03/Program.cs) |
| 04 | [Basic calculator](./exercises/01_Fundamentals/ex04/Program.cs) |
| 05 | [Temperature converter](./exercises/01_Fundamentals/ex05/Program.cs) |
| 06 | [Rectangle calculator](./exercises/01_Fundamentals/ex06/Program.cs) |
| 07 | [Salary calculator](./exercises/01_Fundamentals/ex07/Program.cs) |
| 08 | [Time converter](./exercises/01_Fundamentals/ex08/Program.cs) |
| 09 | [Industrial production calculator](./exercises/01_Fundamentals/ex09/Program.cs) |
| 10 | [Robot movement calculator](./exercises/01_Fundamentals/ex10/Program.cs) |
| 11 | [Robot movement duration](./exercises/01_Fundamentals/ex11/Program.cs) |

</details>

<details>
<summary><strong>02 / Conditions</strong> · 6 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 12 | [Even or odd](./exercises/02_Conditions/ex12/Program.cs) |
| 13 | [Number classification](./exercises/02_Conditions/ex13/Program.cs) |
| 14 | [Largest of three](./exercises/02_Conditions/ex14/Program.cs) |
| 15 | [Grade classifier](./exercises/02_Conditions/ex15/Program.cs) |
| 16 | [Robot position check](./exercises/02_Conditions/ex16/Program.cs) |
| 17 | [Safe division](./exercises/02_Conditions/ex17/Program.cs) |

</details>

<details>
<summary><strong>03 / Loops</strong> · 5 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 18 | [Counting](./exercises/03_Loops/ex18/Program.cs) |
| 19 | [Multiplication table](./exercises/03_Loops/ex19/Program.cs) |
| 20 | [Sum of numbers](./exercises/03_Loops/ex20/Program.cs) |
| 21 | [Password attempts](./exercises/03_Loops/ex21/Program.cs) |
| 22 | [Production counter](./exercises/03_Loops/ex22/Program.cs) |

</details>

<details>
<summary><strong>04 / Data Structures</strong> · 5 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 23 | [List statistics](./exercises/04_Data_Structures/ex23/Program.cs) |
| 24 | [Remove duplicates](./exercises/04_Data_Structures/ex24/Program.cs) |
| 25 | [Robot position tuple](./exercises/04_Data_Structures/ex25/Program.cs) |
| 26 | [Inventory dictionary](./exercises/04_Data_Structures/ex26/Program.cs) |
| 27 | [Alarm summary](./exercises/04_Data_Structures/ex27/Program.cs) |

</details>

<details>
<summary><strong>05 / Methods</strong> · 4 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 28 | [Reusable calculator](./exercises/05_Methods/ex28/Program.cs) |
| 29 | [Distance method](./exercises/05_Methods/ex29/Program.cs) |
| 30 | [Production capacity method](./exercises/05_Methods/ex30/Program.cs) |
| 31 | [Tolerance method](./exercises/05_Methods/ex31/Program.cs) |

</details>

<details>
<summary><strong>06 / Error Handling</strong> · 3 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 32 | [Validated number input](./exercises/06_Error_Handling/ex32/Program.cs) |
| 33 | [Robust division](./exercises/06_Error_Handling/ex33/Program.cs) |
| 34 | [Validate robot speed](./exercises/06_Error_Handling/ex34/Program.cs) |

</details>

<details>
<summary><strong>07 / Object-Oriented Programming</strong> · 3 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 35 | [Robot class](./exercises/07_OOP/ex35/Program.cs) |
| 36 | [Production counter class](./exercises/07_OOP/ex36/Program.cs) |
| 37 | [Robot subclasses](./exercises/07_OOP/ex37/Program.cs) |

</details>

<details>
<summary><strong>08 / File Handling</strong> · 3 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 38 | [Text log](./exercises/08_File_Handling/ex38/Program.cs) |
| 39 | [CSV production report](./exercises/08_File_Handling/ex39/Program.cs) |
| 40 | [JSON robot settings](./exercises/08_File_Handling/ex40/Program.cs) |

</details>

<details>
<summary><strong>09 / Modules and Projects</strong> · 4 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 41 | [Reusable geometry class](./exercises/09_Modules_and_Projects/ex41/Program.cs) |
| 42 | [Calculator application](./exercises/09_Modules_and_Projects/ex42/Program.cs) |
| 43 | [Robot path analyser](./exercises/09_Modules_and_Projects/ex43/Program.cs) |
| 44 | [Production dashboard CLI](./exercises/09_Modules_and_Projects/ex44/Program.cs) |

</details>

<details>
<summary><strong>10 / Applied Programming</strong> · 16 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 45 | [Rolling average](./exercises/10_Applied_Programming/ex45/Program.cs) |
| 46 | [Calibration](./exercises/10_Applied_Programming/ex46/Program.cs) |
| 47 | [Unit conversion](./exercises/10_Applied_Programming/ex47/Program.cs) |
| 48 | [Interpolation](./exercises/10_Applied_Programming/ex48/Program.cs) |
| 49 | [Cycle histogram](./exercises/10_Applied_Programming/ex49/Program.cs) |
| 50 | [Downtime](./exercises/10_Applied_Programming/ex50/Program.cs) |
| 51 | [Shift clock](./exercises/10_Applied_Programming/ex51/Program.cs) |
| 52 | [Coordinate transform](./exercises/10_Applied_Programming/ex52/Program.cs) |
| 53 | [Rate limiter simulation](./exercises/10_Applied_Programming/ex53/Program.cs) |
| 54 | [Batch splitting](./exercises/10_Applied_Programming/ex54/Program.cs) |
| 55 | [Quality gate](./exercises/10_Applied_Programming/ex55/Program.cs) |
| 56 | [Sequence tracking](./exercises/10_Applied_Programming/ex56/Program.cs) |
| 57 | [Priority queue simulation](./exercises/10_Applied_Programming/ex57/Program.cs) |
| 58 | [State history](./exercises/10_Applied_Programming/ex58/Program.cs) |
| 59 | [Debounce simulation](./exercises/10_Applied_Programming/ex59/Program.cs) |
| 60 | [Energy estimate](./exercises/10_Applied_Programming/ex60/Program.cs) |

</details>

<details>
<summary><strong>11 / Testing and Reliability</strong> · 15 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 61 | [Boundary tests](./exercises/11_Testing_and_Reliability/ex61/Program.cs) |
| 62 | [Invalid numbers](./exercises/11_Testing_and_Reliability/ex62/Program.cs) |
| 63 | [Zero denominator](./exercises/11_Testing_and_Reliability/ex63/Program.cs) |
| 64 | [Floating point](./exercises/11_Testing_and_Reliability/ex64/Program.cs) |
| 65 | [Empty data](./exercises/11_Testing_and_Reliability/ex65/Program.cs) |
| 66 | [Duplicate keys](./exercises/11_Testing_and_Reliability/ex66/Program.cs) |
| 67 | [Range checks](./exercises/11_Testing_and_Reliability/ex67/Program.cs) |
| 68 | [Overflow checks](./exercises/11_Testing_and_Reliability/ex68/Program.cs) |
| 69 | [Error context](./exercises/11_Testing_and_Reliability/ex69/Program.cs) |
| 70 | [Deterministic tests](./exercises/11_Testing_and_Reliability/ex70/Program.cs) |
| 71 | [Regression tests](./exercises/11_Testing_and_Reliability/ex71/Program.cs) |
| 72 | [Separation of concerns](./exercises/11_Testing_and_Reliability/ex72/Program.cs) |
| 73 | [Resource cleanup](./exercises/11_Testing_and_Reliability/ex73/Program.cs) |
| 74 | [CLI validation](./exercises/11_Testing_and_Reliability/ex74/Program.cs) |
| 75 | [Benchmark](./exercises/11_Testing_and_Reliability/ex75/Program.cs) |

</details>

<details>
<summary><strong>12 / Data Processing</strong> · 15 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 76 | [CSV import](./exercises/12_Data_Processing/ex76/Program.cs) |
| 77 | [Production total](./exercises/12_Data_Processing/ex77/Program.cs) |
| 78 | [Group by machine](./exercises/12_Data_Processing/ex78/Program.cs) |
| 79 | [Daily report](./exercises/12_Data_Processing/ex79/Program.cs) |
| 80 | [Quality metrics](./exercises/12_Data_Processing/ex80/Program.cs) |
| 81 | [CSV validation](./exercises/12_Data_Processing/ex81/Program.cs) |
| 82 | [Join data](./exercises/12_Data_Processing/ex82/Program.cs) |
| 83 | [Configuration](./exercises/12_Data_Processing/ex83/Program.cs) |
| 84 | [Alarm log](./exercises/12_Data_Processing/ex84/Program.cs) |
| 85 | [Alarm ranking](./exercises/12_Data_Processing/ex85/Program.cs) |
| 86 | [Position path](./exercises/12_Data_Processing/ex86/Program.cs) |
| 87 | [Inventory valuation](./exercises/12_Data_Processing/ex87/Program.cs) |
| 88 | [Report export](./exercises/12_Data_Processing/ex88/Program.cs) |
| 89 | [Round trip](./exercises/12_Data_Processing/ex89/Program.cs) |
| 90 | [Multi-file validation](./exercises/12_Data_Processing/ex90/Program.cs) |

</details>

<details>
<summary><strong>13 / Full Projects</strong> · 10 exercises</summary>

| No. | Exercise |
| :---: | :--- |
| 91 | [Production dashboard](./exercises/13_Full_Projects/ex91/Program.cs) |
| 92 | [Inventory manager](./exercises/13_Full_Projects/ex92/Program.cs) |
| 93 | [Alarm analysis toolkit](./exercises/13_Full_Projects/ex93/Program.cs) |
| 94 | [Robot path analyser](./exercises/13_Full_Projects/ex94/Program.cs) |
| 95 | [Quality inspection system](./exercises/13_Full_Projects/ex95/Program.cs) |
| 96 | [Maintenance scheduler](./exercises/13_Full_Projects/ex96/Program.cs) |
| 97 | [Shift report generator](./exercises/13_Full_Projects/ex97/Program.cs) |
| 98 | [Configuration manager](./exercises/13_Full_Projects/ex98/Program.cs) |
| 99 | [Data audit tool](./exercises/13_Full_Projects/ex99/Program.cs) |
| 100 | [Engineering toolkit](./exercises/13_Full_Projects/ex100/Program.cs) |

</details>

## 07 / Developer Learning Series

Independent software development courses in my learning portfolio. Volume numbers follow the published workbooks.

| Vol. | Course | Environment |
| :---: | :--- | :--- |
| 01 | [Python](https://github.com/brunobraga66/python-learning-course) | Python 3 |
| 02 | **C#** · Current course | .NET 10 |
| 06 | [SQL](https://github.com/brunobraga66/sql-learning-course) | PostgreSQL 15+ |
| 08 | [Algorithms & Data Structures](https://github.com/brunobraga66/algorithms-and-data-structures-learning-course) | Python 3 |
| 09 | [Structured Text](https://github.com/brunobraga66/structured-text-learning-course) | IEC 61131-3 |
| 10 | [Linux & Bash](https://github.com/brunobraga66/linux-bash-learning-course) | Bash / Linux |
| 11 | [Docker](https://github.com/brunobraga66/docker-learning-course) | Docker / Compose |
| 12 | [Git & GitHub](https://github.com/brunobraga66/git-learning-course) | Git |

---

<div align="center">

**Learn. Build. Test. Improve.**

Personal learning portfolio · [@brunobraga66](https://github.com/brunobraga66)

</div>
