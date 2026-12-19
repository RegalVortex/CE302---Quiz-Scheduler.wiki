# Usage

The main window has three tabs in the order of work: **Data**, **Exam Period** and **Results**. The status bar at the bottom shows the result of the last action.

1. [Import the input files](#1-import-the-input-files)
2. [Set the exam period](#2-set-the-exam-period)
3. [Generate the schedule](#3-generate-the-schedule)
4. [Read the schedule](#4-read-the-schedule)
5. [Change the data later](#5-change-the-data-later)

## 1. Import the input files

![Data tab](images/data-tab.png)

Open the **Data** tab. Each input file has its own row with its type (Required or Optional), a status and an **Import** button.

| File | Needed | Content |
|---|---|---|
| Classroom File | Required | Header line, then one `ClassroomID;Capacity` per line |
| Attendance Lists File | Required | For each course: the course code on one line, its student list on the next, an empty line between courses |
| Course File | Optional | Header line, then one course code per line |
| Student File | Optional | Header line, then one student ID per line |

Example lines:

```
Classroom_01;40
```

```
CourseCode_01
['Std_ID_170', 'Std_ID_077', 'Std_ID_097']
```

Click **Import**, choose the `.csv` file, and look at the status:

- **Imported (N entries):** the file was read without errors. The button now says **Re-import**.
- **Errors (M) – Show:** the file was rejected and the previous data of that type was kept. The status bar says so too, for example "courses.csv" was not imported: 20 errors found. The previous data was kept. Click **Show** to see every error with its line number, correct the file and import it again.

![Import Errors dialog](images/import-errors.png)

The course and student files are optional. If you import them, the application checks the attendance lists against them and shows the result in the **Consistency** line: **Consistent**, or the number of issues with a **Show** link. A schedule can only be generated when there are no consistency issues. A student who is in the student file but takes no course is not an error.

## 2. Set the exam period

Open the **Exam Period** tab and enter:

- **Days:** how many exam days there are.
- **Slots per day:** how many exams can be held one after another on a day.

Both must be whole numbers of at least 1. A value is applied when you press Enter or leave the field.

**Dates and start times (optional).** Click **Dates and Times...** to give each day a date and each slot a start time (HH:MM). Dates must increase from day to day (gaps such as weekends are allowed) and start times must increase from slot to slot. Any cell can stay empty; then that day or slot is shown by number. Press **OK** to save the values; **Cancel** or Esc closes the dialog without changes. The same dialog can be opened from **Schedule → Dates and Times...**. Changing the dates or start times discards the current schedule, so generate again afterwards.

![Dates and Times dialog](images/dates-times.png)

## 3. Generate the schedule

Click **Generate**. The button is enabled only when the classroom file and the attendance lists are imported, there are no consistency issues and the exam period is valid. If it is disabled, hold the mouse over it to see why.

While the schedule is being generated, the status bar shows "Generating...", and everything that changes the data or the exam period is locked: the Import buttons, the Import items of the File menu, the Days and Slots fields and Dates and Times. If you close the window during this time, the application asks whether to exit anyway. With the sample data a schedule is found in less than a second. If no schedule is found within 9 seconds, the search stops.

The rules every schedule follows:

- A student never has two exams in the same time slot.
- A student never has two exams in consecutive slots on the same day. The last slot of a day and the first slot of the next day are not consecutive.
- A student never has more than two exams on the same day.
- No classroom gets more students than its capacity, and a classroom holds one exam per slot. A course that does not fit in one classroom is split across several, and every student is given exactly one of them.

**If no schedule is found** the result area explains why:

![No schedule found](images/no-schedule.png)

- **No valid schedule found:** the rules cannot be met in this exam period. The panel gives the reason (for example, a student has 8 exams but at most 6 fit into 3 days) and then a suggested number of days. Click **Use suggested days** to copy it into the Days field, then click **Generate** again.
- **The search was stopped:** the time limit was reached before a schedule was found. This does not mean that no schedule exists. Add a day or a slot and try again.

If a schedule already existed before a failed attempt, it is kept and stays visible in the Results tab.

When the schedule is ready, the Exam Period tab shows "Schedule generated for D days × S slots."

![Schedule generated](images/exam-period-tab.png)

## 4. Read the schedule

![Results tab](images/results-student.png)

Open the **Results** tab and choose one of the four views. Rows are sorted by day and then by slot, and the table changes as soon as you pick another item.

| View | You choose | Columns |
|---|---|---|
| Student | A student ID (type to filter the list) | Course, Day, Slot, Classroom (the student's own classroom) |
| Course | A course | Day, Slot, Date/Time, Classroom(s) |
| Classroom | A classroom | Course, Day, Slot |
| Day | A day | Slot, Course |

If you gave dates and start times, the Day and Slot columns show them and the Course view fills its Date/Time column, for example `Tue 12.01.2027 - 09:00`; days and slots without a value are shown as `Day 4`, `Slot 2` and so on.

![Course view with dates and start times](images/results-course-dates.png)

If there is no schedule yet, the views are disabled and the tab shows "No current schedule. Import data and generate one."

## 5. Change the data later

When registrations or classrooms change, correct the file and click **Re-import** in the Data tab. Changing a file, the number of days or slots, or the dates and times discards the current schedule, because it no longer matches the data. Generate a new schedule after the change.

Everything is saved automatically. When you close and open the application again, your files, exam period (with its dates and start times) and last schedule are still there. The application then opens on the Results tab if a schedule was restored, on the Exam Period tab if the files are imported but there is no schedule, and on the Data tab otherwise.

## Help

Press **F1** or open **Help → User Guide** for the help pages inside the application. **Help → About** shows the version and the team.
