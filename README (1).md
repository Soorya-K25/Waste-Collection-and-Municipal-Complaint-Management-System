# Waste Collection and Municipal Complaint Management System

A menu-driven **C programming mini project** for registering municipal waste-collection complaints, assigning collection vehicles, updating complaint status, viewing area-wise collection schedules, and generating area-wise reports.

> **Project team:** Syanptics  
> **Institution:** KPR Institute of Engineering and Technology  
> **Course:** C Programming (U25RCSG01) – Assignment 2: Mini Project

## Table of Contents

- [Overview](#overview)
- [Objectives](#objectives)
- [Features](#features)
- [Technologies and Requirements](#technologies-and-requirements)
- [C Concepts Demonstrated](#c-concepts-demonstrated)
- [Project Structure](#project-structure)
- [How to Compile and Run](#how-to-compile-and-run)
- [How to Use the Program](#how-to-use-the-program)
- [Data Files](#data-files)
- [Sample Execution](#sample-execution)
- [Test Cases](#test-cases)
- [Team Members](#team-members)
- [Future Enhancements](#future-enhancements)
- [Project Report](#project-report)

## Overview

Municipal bodies receive complaints about issues such as uncollected garbage, overflowing bins, and illegal dumping. Paper-based complaint handling can make it difficult to track requests, coordinate vehicles, and prepare reports.

This project demonstrates a lightweight, file-based C application for managing that workflow:

**Register Complaint → Assign Vehicle → Update Status → Generate Area-wise Report**

The program uses arrays of structures to maintain complaint, vehicle, and collection-schedule records. It supports either a street reference or GPS coordinates for a complaint location.

## Objectives

- Register public complaints related to waste collection and sanitation.
- Maintain waste-collection schedules for different areas.
- Assign collection vehicles to complaints, subject to a vehicle-load limit.
- Track complaints through Pending, Assigned, and Resolved statuses.
- Generate area-wise complaint summaries and save reports to a text file.

## Features

1. **Register a complaint** — enter the area, complaint description, and location reference.
2. **Support two location formats** — street reference or GPS latitude and longitude.
3. **Assign a vehicle** — link a vehicle to a complaint while checking its load limit.
4. **Update complaint status** — set a complaint to Pending, Assigned, or Resolved.
5. **View collection schedules** — display the configured area, collection day, and time.
6. **Generate area-wise reports** — show total, pending, assigned, and resolved complaints.
7. **Save records and reports** — write complaint, assignment, and report information to text files.

## Technologies and Requirements

- **Language:** C (C99 or later)
- **Compiler:** GCC (MinGW on Windows or GCC on Linux)
- **Operating system:** Windows or Linux
- **Editor/IDE:** Any C-compatible editor or IDE, such as VS Code or Code::Blocks

## C Concepts Demonstrated

| C concept | Use in this project |
|---|---|
| Arrays | Store complaint, vehicle, and collection-schedule records. |
| Functions | Separate registration, vehicle assignment, status update, searching, saving, and report generation tasks. |
| Pointers | Pass complaint and vehicle structures to functions and return a pointer when searching for a complaint. |
| Structures | Represent `Complaint`, `Vehicle`, and `CollectionSchedule` records. |
| Union | `union Location` stores either a street reference or GPS coordinates. |
| File handling | Use `FILE *` and text files to save complaints, assignments, and reports. |
| `static` storage class | Maintain the complaint counter across function calls. |
| `register` storage class | Demonstrate a register loop variable in complaint searching. |
| `auto` storage class | Declare temporary local report counters. |
| `extern` storage class | Share the `maxPerVehicle` setting. |

### Complaint status values

| Value | Status |
|---:|---|
| 0 | Pending |
| 1 | Assigned |
| 2 | Resolved |

## Project Structure

A suggested GitHub repository layout is:

```text
waste-collection-management/
├── README.md
├── src/
│   └── main.c
├── report/
│   └── Waste_Collection_Report_with_Output.pdf
├── screenshots/
│   └── (add program output screenshots here)
├── .gitignore
└── LICENSE                 (add only if your team chooses a license)
```

Place the C source code from **Appendix I – Source Code** of the project report in `src/main.c`. Add genuine screenshots of your own program execution to the `screenshots/` folder.

## How to Compile and Run

### Windows (MinGW GCC) or Linux

Open a terminal in the repository folder.

1. Compile:

   ```bash
   gcc -std=c99 -Wall -Wextra src/main.c -o waste_management
   ```

2. Run on Linux:

   ```bash
   ./waste_management
   ```

3. Run on Windows Command Prompt:

   ```bash
   waste_management.exe
   ```

If your `main.c` file is in the repository root rather than `src/`, replace `src/main.c` in the compile command with `main.c`.

## How to Use the Program

When the program starts, it displays this menu:

```text
===== WASTE COLLECTION & COMPLAINT MANAGEMENT =====
1. Register Complaint
2. Assign Vehicle
3. Update Status
4. View Collection Schedules
5. Area-wise Report
6. Exit
```

Choose an option by entering its number:

| Option | Action |
|---:|---|
| 1 | Register a new complaint. Enter the area, description, and street or GPS location. |
| 2 | Assign a vehicle using the complaint ID and vehicle ID. |
| 3 | Update a complaint's status using its ID. |
| 4 | Display the configured collection schedules. |
| 5 | Generate a report for the entered area. |
| 6 | Exit the program. |

### Example schedule data

The report shows these sample schedules:

| Area | Day | Time |
|---|---|---|
| Gandhipuram | Monday | 06:00 |
| RS Puram | Tuesday | 06:30 |
| Peelamedu | Wednesday | 07:00 |

## Data Files

The program uses the following text files:

| File | Purpose |
|---|---|
| `complaints.txt` | Stores complaint records. |
| `assignments.txt` | Records vehicle assignments. |
| `report.txt` | Stores generated area-wise report summaries. |

These files are created in the program's **current working directory** when the relevant file-writing operations run.

## Sample Execution

The project report demonstrates this example workflow:

1. Register a complaint in Gandhipuram for garbage not collected.
2. Assign vehicle `101` (driver: Ravi) to the complaint.
3. Update the complaint status to Resolved.
4. Generate the Gandhipuram area report.

Example report output:

```text
Total: 1 Pending: 0 Assigned: 0 Resolved: 1
Report saved to report.txt
```

## Test Cases

The project report records the following test cases as passed:

| Test | Scenario | Expected result |
|---|---|---|
| T1 | Register a complaint with a street reference | ID generated and status set to Pending |
| T2 | Register a complaint with GPS coordinates | Location coordinates stored in the union |
| T3 | Assign a vehicle below its load limit | Assignment succeeds |
| T4 | Assign a vehicle at its load limit | Assignment is rejected with a message |
| T5 | Update status using an invalid complaint ID | “Complaint not found” message |
| T6 | Generate a report for an area with no complaints | All report counts are zero |
| T7 | Restart the program | The report documents data persistence as a test result |

**Implementation note:** Before presenting the project as fully persistent across restarts, verify that the submitted source code also reads saved complaint records when the program starts. The report's source-code listing shows file-writing functions; it does not show a startup-loading function.

## Team Members

| S. No. | Name | Roll number |
|---:|---|---|
| 1 | Satvika Varsa S S | 26CS341 |
| 2 | Senbaga Priya S | 26CS344 |
| 3 | Sri Varshan N L | 26CS376 |
| 4 | Soorya K | 26CS368 |

Add each member's GitHub username and contribution/module in the repository if required by your team or faculty.

## Future Enhancements

- Add a graphical or web-based interface and citizen login.
- Send SMS or app notifications when complaint status changes.
- Integrate GPS-based vehicle tracking and map services.
- Add IoT-enabled smart-bin monitoring and route optimisation.
- Use a database such as MySQL for larger datasets.
- Add photo uploads and AI-based waste classification.

## Project Report

The repository should include the original report PDF, preferably in the `report/` folder:

`report/Waste_Collection_Report_with_Output.pdf`

The report contains the abstract, system design, implementation details, sample outputs, test cases, source-code appendix, and references.

---

**Academic project:** C Programming (U25RCSG01) – Assignment 2: Mini Project  
**Team:** Syanptics
