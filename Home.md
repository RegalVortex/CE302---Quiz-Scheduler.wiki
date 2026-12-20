# University Exam Scheduling System

A desktop application for Windows that builds the exam schedule of a university department. You import the classroom list and the course attendance lists, enter how many exam days and time slots there are, and the application places every exam in a day, a time slot and one or more classrooms.

The application was developed by Team 4 (Section 2) for the SE302 Principles of Software Engineering course at İzmir University of Economics.

![Main window](images/home-results.png)

## Download

**[Download the setup file (v1.0.0)](https://github.com/RegalVortex/CE302---Quiz-Scheduler/releases/tag/Release)** for Windows 10/11 (64-bit). Java is included. See [Installation](Installation) for the steps.

## Features

- **Import four input files.** Classroom list with capacities, attendance lists, and the optional course and student lists. Every file is checked line by line, and all errors are listed with their line number.
- **Consistency check.** If the course or student file is imported, the attendance lists are compared with it and every mismatch is reported before a schedule is generated.
- **Automatic schedule generation.** Every course gets exactly one day, one time slot and enough classroom seats. Generation runs in the background, so the window never freezes. With the sample data a schedule is ready in less than a second.
- **Strict student rules.** A student never has two exams at the same time, never has two exams in consecutive slots on the same day, and never has more than two exams on the same day.
- **Classroom rules.** No classroom gets more students than its capacity and each classroom holds one exam per time slot. Large courses are split across several classrooms, and every student is given one classroom.
- **Suggested number of days.** If no schedule fits the exam period, the application suggests how many days are needed. One click copies the suggestion into the Days field.
- **Four views of the result.** By student (with a search-as-you-type list), by course, by classroom and by day.
- **Optional dates and start times.** Give each day a date and each slot a start time, and the views show labels like `Mon 12.01.2027 - 09:00` instead of `Day 1` and `Slot 1`.
- **Your work is kept.** Imported data, the exam period and the last schedule are saved automatically and loaded the next time the application starts.
- **Works offline.** No internet connection and no extra software are needed. The setup file includes Java, and the help pages are inside the application (press F1).

## Screenshots

| Data tab | Exam Period tab |
|---|---|
| ![Data tab](images/data-tab.png) | ![Exam Period tab](images/exam-period-tab.png) |

| Results: Student view | Results: Day view |
|---|---|
| ![Student view](images/results-student.png) | ![Day view](images/results-day.png) |

| No schedule found, with a suggestion | Import errors |
|---|---|
| ![No schedule](images/no-schedule.png) | ![Import errors](images/import-errors.png) |

## Wiki pages

- [Installation](Installation)
- [Usage](Usage)
- [Error Messages](Error-Messages)
- [Differences from the Design Document](Differences-from-the-Design)

## Team

| Name | Main work |
|---|---|
| Oğuz Kağan Tekin | Project setup, main window, integration testing, setup file |
| İlker Gedik | Data classes, application state, ApplicationController |
| Irmak Önder | Scheduling algorithm, day suggestion, performance testing |
| Ceren Balbaros | File reading and validation, saving, Data tab, Dates and Times |
| Yavuz Mete Afşar | Exam Period tab, Results tab, help pages, wiki, final checks |

## Source code

The source code of each release is attached to the release as a ZIP file. To build from source you need JDK and Maven: `mvn javafx:run` starts the application and `mvn test` runs the tests.
