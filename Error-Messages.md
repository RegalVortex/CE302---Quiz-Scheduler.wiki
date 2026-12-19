# Error Messages

The most common messages of the application and what to do about them. The same list is in the help pages inside the application (press F1).

## Errors in an imported file

A file with errors is not imported, and the data imported before is kept. Click **Show** in the file's row on the Data tab to see every error. Each error names the line or the course, so you can find it in the file.

![Import Errors dialog](images/import-errors.png)

| Message (example) | What to do |
|---|---|
| Line 4: expected "ClassroomID;Capacity". | Write the line as an ID and a capacity separated by a semicolon. |
| Line 4: classroom ID is missing. | Add the classroom ID before the semicolon. |
| Line 4: capacity "abc" is not a positive whole number. | Use a number such as 40. |
| Line 7: classroom ID "Classroom_02" is already defined on line 3. | Remove or rename one of the two lines. |
| Line 9: "CourseCode_03" is repeated (first on line 4). | Remove the repeated line from the course or student file. |
| Course "CourseCode_05": student list is missing. | Add the line with the students under the course code. |
| Course "CourseCode_05": student list is not in the expected format. | Write the list in square brackets, for example `['Std_ID_001', 'Std_ID_002']`. |
| Course "CourseCode_05" appears more than once. | Keep one block per course. |
| Course "CourseCode_05" has no students. | Add the students or remove the course. |
| Course "CourseCode_05": "Std_ID_012" is listed twice. | Remove the repeated student. |
| Cannot read file "&lt;file&gt;". | Check that the file exists, is not open in another program and is a text file. |

Line numbers count every line of the file, including the header line and empty lines.

## Consistency issues

These appear only when the optional course or student file is imported. The files stay imported, but a schedule cannot be generated until the issues are corrected.

| Message | What to do |
|---|---|
| Course "X" is in the attendance lists but not in the course file. | Add the course to the course file, or correct the attendance lists. |
| Course "X" has no attendance list. | Add an attendance list for the course, or remove it from the course file. |
| Student "Std_ID_999" (course "X") is not in the student file. | Add the student to the student file, or correct the attendance list. |

A student who is in the student file but takes no course is not an issue.

## Exam period and generation

![Dates and Times dialog with an invalid start time](images/dates-times-error.png)

| Message | What to do |
|---|---|
| Number of days must be a whole number of at least 1. | Enter a number such as 10 in Days. |
| Number of time slots per day must be a whole number of at least 1. | Enter a number such as 4 in Slots. |
| Dates must be different and must increase from day to day. | Correct the dates in Dates and Times. |
| Start times must be written as HH:MM and must increase from slot to slot. | Correct the start times in Dates and Times. |
| Import the classroom file and the attendance lists first. | Import the two required files on the Data tab. This text is shown when you hold the mouse over the disabled Generate button. |
| Fix the consistency issues on the Data tab first. | Open the issues with Show and correct the files. |
| No valid schedule found for D days × S slots. | Click **Use suggested days**, or add days or slots, and generate again. |
| The search was stopped before a schedule was found. This does not mean that no schedule exists. | The 9-second limit was reached. Try a longer exam period. |
| No valid number of exam days could be suggested: course X has more students than all classrooms together. | Add classrooms or larger classrooms to the classroom file. |
| The new search gave no schedule. The previous schedule is still available. | Nothing to do; the earlier schedule is still on the Results tab. |

## Saved data

| Message | What to do |
|---|---|
| The saved data could not be loaded. The application started empty. | Import the files again. The damaged file is kept with the extension `.bak` in the `.examscheduler` folder of your user folder. |
| Changes could not be saved. They will be lost when the application is closed. | Check that the disk is not full and that you can write to your user folder. |
