# Project Datasets

This directory contains the three primary personal datasets used in this **Sabancı University DSA210 (Introduction to Data Science)** term project:

| File | Description | Records | Date Span |
| :--- | :--- | ---: | :--- |
| `exam_data.csv` | Academic deadlines and assessments (Kadir Has University & Sabancı University) | 212 | `11/03/2023` – `13/01/2027` |
| `travel_data.csv` | Personal domestic and international travel history | 46 | `22/03/2023` – `21/01/2027` |
| `internship_data.csv` | Full-time personal internship blocks | 2 | `10/01/2025` – `15/07/2025` |

---

## 1. Academic Workload Data (`exam_data.csv`)

### Data Acquisition
The academic dataset was compiled manually by traversing my university email archive and recording all course-related assessment and deadline notifications, including:
- Exams (midterms, finals, presentations, take-home exams)
- Quizzes
- Assignments
- Homeworks
- Labs
- Projects

### VERY IMPORTANT
Since I transferred from **Kadir Has University** to **Sabancı University**, my course schedule differs from that of a student who started their undergraduate education directly at Sabancı University. Most of my already-passed courses from Kadir Has University were not accepted as direct equivalents by Sabancı University, so I registered for some courses with prerequisite approval from professors.
**That's why in parts of `exam_data.csv`, it appears that certain courses/exams were taken without completing the standard Sabancı prerequisite sequence, and entries prior to September 2024 are labeled as Kadir Has University assessments.**

### Why the Data Starts in March 2023
Records begin in **Spring 2022–2023** (`11/03/2023`) and continue across subsequent Fall, Spring, and Summer semesters through **January 2027** (`13/01/2027`).

### Schema & Summary
- **Columns:**
  - `type` — Lowercase assessment category (`exam`, `quiz`, `assignment`, `homework`, `lab`, `project`).
  - `name` — Course code and assessment title (or `Kadir Has University exam/assignment/quiz` prior to September 2024).
  - `date` — Assessment or deadline date in `DD/MM/YYYY` format.
- **Category Breakdown (212 entries):**
  - `exam`: 105
  - `quiz`: 34
  - `assignment`: 25
  - `homework`: 24
  - `lab`: 13
  - `project`: 11

---

## 2. Travel Data (`travel_data.csv`)

### Data Acquisition
The travel dataset combines two personal travel sources:

1. **THY and Pegasus Airlines Past Flights (International & Other Domestic Trips):**
   All flight-based travels—including **17 international trips** (across 14 cities: London, Paris, Rome, Tokyo, Berlin, Miami, Vienna, Milan, Prague, Budapest, Copenhagen, Sofia, Thessaloniki, and Rhodes) and **3 domestic flights** (Antalya and Bodrum)—were collected directly from the **Past Flights** sections of my personal **Pegasus Airlines and Turkish Airlines (THY)** accounts, using the outbound and return flight dates to construct each trip's `time_range`.

2. **Yalova Trips (Family House & Relatives Visits):**
   My family has a secondary vacation house in **Yalova**, and my grandparents, uncles, and aunts also live there. Because Yalova is close to İstanbul and easy to reach for short breaks or extended rests, I frequently travel there from İstanbul to relax and spend time with family. These **26 trips** are recorded as `domestic` entries with `departure` = `İstanbul` and `destination` = `Yalova`, acquired from my **Google Maps Timeline / Navigation records**.

### Schema & Summary
- **Columns:**
  - `type` — Trip scope: `domestic` (within Turkey) or `abroad` (international).
  - `departure` — Departure city (`İstanbul`).
  - `destination` — Destination city.
  - `time_range` — Trip start and end dates formatted as `DD/MM/YYYY-DD/MM/YYYY`.
- **Trip Breakdown (46 entries):**
  - `domestic`: 29 (`Yalova`: 26, `Antalya`: 2, `Bodrum`: 1)
  - `abroad`: 17

---

## 3. Internship Data (`internship_data.csv`)

### Data Acquisition
Records my two full-time internship periods (`50` workdays total) so that non-semester obligation periods are accurately distinguished from free vacation breaks in the calendar:
1. **DowAksa Yalova** (`production manager intern`): `10/01/2025` – `03/02/2025` (`25` days)
2. **Göksel Kuyumculuk** (`sales intern`): `21/06/2025` – `15/07/2025` (`25` days)

### Schema
- **Columns:**
  - `name` — Company name.
  - `role` — Internship position.
  - `time_range` — Start and end dates formatted as `DD/MM/YYYY-DD/MM/YYYY`.

---

## Formatting & Preprocessing Notes
- All files are stored in **UTF-8** encoding to preserve Turkish characters (e.g., `İstanbul`, `Göksel`).
- Category values in `type` are normalized to lowercase, whitespace is cleaned, and course codes (such as `HIST191`/`HIST192`) are standardized.
- Entries in all files are ordered chronologically by date, with zero date overlaps between trips or internships.
- Derived analytical tables (`daily_calendar.csv`, `weekly_panel.csv`, `trips_enriched.csv`, `monthly_series.csv`) are generated reproducibly in `data/processed/` by running `preprocess/01_data_preprocessing.ipynb`.
