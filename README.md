<div align="center">

# Punjab College Jhang - Result Management System

**An Excel-based academic result system: enter marks once, get every report automatically.**

![Excel](https://img.shields.io/badge/Microsoft%20Excel-2010%2B-217346?logo=microsoftexcel&logoColor=white)
![Formulas](https://img.shields.io/badge/Live%20formulas-7%2C984-2E2A7B)
![Macros](https://img.shields.io/badge/Macros-none-E23922)
![Sheets](https://img.shields.io/badge/Sheets-12-2E2A7B)
![Python](https://img.shields.io/badge/Demo%20generator-Python%203-3776AB?logo=python&logoColor=white)

</div>

---

## Overview

Preparing a college result gazette by hand means counting passes, failures and absentees for every campus, discipline, class, subject and teacher, and then re-checking all of it whenever one mark changes. This workbook removes that work.

You type student details and subject marks into **one master sheet** (`Student_Data`). Everything else - grades, pass/fail status, supply (failed-subject) counts, campus and discipline analysis, class and department summaries, teacher-wise results and merit lists - is calculated by formulas and updates instantly.

> **Note:** All sample data in this repository is **fictional**. No real student, teacher or HOD data is included.

## Key Features

- **One data-entry sheet** for up to **500 students** and **16 subjects**; yellow cells are inputs, everything else is calculated.
- **Automatic grading** (A+ to F) with cut-offs and the pass percentage controlled from the `Settings` sheet.
- **Result rules built in:** Pass, Fail (any subject below the pass mark or absent) and Absent (absent in every subject).
- **12 linked sheets:** overall, campus-wise, discipline-wise, class-wise, department-wise, teacher-wise, supply and merit-list reports.
- **Boys / Girls campus analysis** with "campus on top" and "discipline on top" indicators.
- **Top 50 / Top 25 / Top 10** merit lists with a tie-safe ranking key.
- **Dropdown validation** for group, campus, class and subject to prevent typing mistakes.
- **Print-ready A4 reports** with a header watermark, page numbers and a signatures page.
- **No macros, no add-ins.** Works in Excel 2010 or later (and in LibreOffice Calc).

## System Architecture

<p align="center">
  <img src="docs/images/architecture.png" alt="System architecture" width="100%">
</p>

The workbook has four layers: **Input** (Settings, Student_Data) -> **Calculation engine** (per-student formulas) -> **Report layer** (nine report sheets) -> **Output** (print, signatures, PDF).

## Preview

| Student data (master sheet) | Overall result |
|:---:|:---:|
| ![Student data](docs/images/preview_01_student_data.png) | ![Overall result](docs/images/preview_02_overall_result.png) |

| Discipline-wise result | Class-wise result |
|:---:|:---:|
| ![Discipline result](docs/images/preview_03_discipline_result.png) | ![Class result](docs/images/preview_04_class_result.png) |

| Top 10 students |
|:---:|
| ![Top 10](docs/images/preview_05_top_10_students.png) |

*Screenshots were generated from the demo workbook (150 fictional students).*

## Workbook Structure

| Sheet | Purpose |
|---|---|
| `Settings` | College name, report title, month/year, class, pass %, grade cut-offs, remark limits, campus in-charges |
| `Student_Data` | Master sheet: student details, marks (columns H:W), total, percentage, grade, failed subjects, A+ subjects, result, rank key |
| `Overall_Result` | College, boys and girls totals, pass %, remarks, top three students overall and per campus |
| `Discipline_Result` | Medical, Engineering, ICS, I.COM and FA: boys/girls pass and fail counts, top three per discipline |
| `Supply_Report` | Subject-wise failed (supply) counts for college, boys and girls |
| `Dept_Summary` | 16 subject departments: HOD, total, pass, fail, pass %, A+ and supply counts |
| `Class_Result` | Up to 15 classes: in-charge, pass %, top three students, subject-wise pass % and fail counts |
| `Teacherwise_Result` | 50 teacher blocks x 8 class-subject slots with Total / Pass / Fail per slot |
| `Top_50`, `Top_25`, `Top_10` | Merit lists by percentage |
| `Signatures` | Sign-off page for the examination and principal's office |

## Grading and Result Logic

All limits below are the **defaults** and can be changed in `Settings` (yellow cells).

| Rule | Default |
|---|---|
| Pass mark per subject | 33% of that subject's max marks |
| Grade A+ / A / B / C / D | 80% / 70% / 60% / 50% / 40% or more |
| Grade E | Passed, but below the D cut-off |
| Grade F | Failed in any subject |
| Result = **Fail** | Any entered subject below the pass mark, or marked `A` |
| Result = **Absent** | Every entered subject marked `A` |
| Remark GOOD / FAIR / POOR | Pass % of 70% or more / 50% or more / below 50% |

Subject marks: enter a number, type `A` for absent in that subject, or leave the cell blank when the student does not take the subject. Max marks per subject are set once in row 3 of `Student_Data` (default 100).

## Getting Started

1. **Download** `Punjab_College_Jhang_Result_System.xlsx` (the blank template).
2. Open `Settings` and update the college name, report title, year, class and any grade limits.
3. Open `Student_Data` and enter Roll No, Name, Father Name, Class, Group and Campus, then the marks.
4. In `Class_Result` (B6:B20) type the class names exactly as written in `Student_Data`.
5. In `Teacherwise_Result`, enter the teacher name, then the class and subject for each slot. Totals, passes and fails fill in automatically.
6. Review the report sheets and print them or export to PDF.

> To explore the workbook with data first, open `sample_data/Punjab_College_Jhang_Result_System_DEMO.xlsx`.

## Demo Data Generator (optional)

The repository includes a small Python script that fills the template with fictional students.

```bash
pip install -r requirements.txt
python scripts/generate_demo_data.py --template Punjab_College_Jhang_Result_System.xlsx --out sample_data/Result_System_DEMO_generated.xlsx
```

The script writes only the yellow input cells and leaves all formulas untouched. It does not carry over the logo watermark (a limitation of `openpyxl`); the ready-made file in `sample_data/` includes it.

## Validation

- All **7,984 formulas** recalculate with **zero errors** in the blank template and the demo file.
- The demo workbook (150 fictional students) was checked against an independent Python calculation: pass / fail / absent counts, per-student results (150 of 150) and the top three students all matched the workbook.

Full details are in [`docs/Project_Report.pdf`](docs/Project_Report.pdf).

## Repository Structure

```text
.
├── Punjab_College_Jhang_Result_System.xlsx      # blank template (ready to use)
├── sample_data/
│   └── Punjab_College_Jhang_Result_System_DEMO.xlsx   # 150 fictional students
├── scripts/
│   └── generate_demo_data.py
├── docs/
│   ├── Project_Report.pdf
│   └── images/                                  # architecture + 5 previews
├── requirements.txt
└── README.md
```

## Limitations

- Capacity is 500 students, 16 subjects, 15 classes and 50 teacher blocks (the sheet ranges can be extended).
- Group names are fixed to Medical, Engineering, ICS, I.COM and FA in the validation list.
- The sheet background picture is an Excel display feature and does not print; the print watermark is stored in the page header.

## Roadmap

- Student-wise result card (one page per student)
- Subject-wise and class-wise charts
- Multi-term comparison (term 1 vs term 2)
- Optional Python or Power Query import of marks from CSV

## Author

**Muhammad Faizan Farooq** - Machine Learning and AI Engineer
GitHub: [faizanjutt473](https://github.com/faizanjutt473)

## Acknowledgements

The Punjab Colleges name and logo belong to their respective owners and are used here only to brand the workbook.
