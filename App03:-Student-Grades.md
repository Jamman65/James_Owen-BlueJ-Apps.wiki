# App03: Student Grades
## Description
The applications are used to calculate the final mark and grade for a student who has completed four modules as part of their course. To complete a module the students must be awarded a mark of 40% or more.

In this first version of the App, you can assume that their will only ever be four modules, and no final grade can be calculated unless the student has completed four modules. Each module completed gains the student 15 credits towards completing their course. You can use an ArrayList to store 4 modules if you understand that concept, or you can simply have four attributes in a Course, one for each of the modules.

## Requirements
The application must have the following features

1. It can create a Student object.
2. It can create a Course object.
3. A student can be enrolled on a course.
4. It can create a Module with a title, a module code and a percentage mark.
5. A percentage mark can be awarded to a module
6. A course must contain four modules.
7. Module details can be printed.
8. Four modules can be added to a course.
9. The details of the course and its modules can be printed
10. A final grade can be calculated for a course consisting of 4 modules.
11. The final grade and the marks for the four modules can be printed out for a student
12. Marks are always whole numbers and they can be converted into grades using the following conversion table:-

* Marks 0 - 39 = F
* Marks 40 - 49 = D
* Marks 50 - 59 = C
* Marks 60 - 69 = B
* Marks 70 - 100 = A
## Design
![](https://cdn.discordapp.com/attachments/670992156063825930/777161073593679892/unknown.png)
## Class Diagram

## Testing
[Testing for student grades](https://github.com/Jamman65/James_Owen-BlueJ-Apps/blob/master/studentGrades/studentgrades%20testing.txt)

## Evaluation
1. The program can create a student object for the student to enter their details and enrol on a course
2. The program can create a course for students to enrol on and for modules to be stored in
3. The program can create a module which includes the title, module code and the mark for the module
4. There is a function that can award a mark to a specific module
5. A course can contain four different modules
6. The details of each module can be printed
7. Once all the marks have been awarded to the four modules a final grade can be calculated
8. The final grade can be printed out for the student
9. The marks are converted to alphabetical grades which are shown above.


