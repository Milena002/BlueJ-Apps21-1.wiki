# App21-02: Grades
## Description
This application is modelled on the real situation of completing a BSc (Hons) Degree at Bucks New University, if 
you are unfamiliar with that please read [The BSc Awards wiki page](https://github.com/BNU-CO452/BlueJ-Apps/wiki/BSc-Awards).

The applications is used to calculate the final mark and grade for a student who has completed four modules as part of their course.  To complete a module the students must be awarded a mark of 40% or more.

In this first version of the App you can assume that there will only ever be four modules in a course, and no final grade can calculated unless the student has completed four modules (passed with a mark of 40% or more).  

You can use an ArrayList to store 4 modules, or you can simply have four attributes in a Course, one for each of the modules.

## Basic Requirements
The application must have the following features
1. It can create a Student object.
2. It can create a Course object.
3. A student can be enrolled on a course.
4. It can create a Module with a title, a module code and credit.
5. Module details can be printed.
5. A course must consist of four modules.
7. Four modules can be added to a course.
8. The student's course and four modules can be printed

## Main Requirements

1. A percentage mark (0-100) can be awarded to a student for each module
2. The course and its four modules and the marks can be printed.
3. A grade can be calculated and printed for each mark
4. An average grade can be calculated for a student having completed 4 modules in a course.
5. Print a student transcript of the course grade and the marks/grades for the four modules.

Marks are always whole numbers and they can be converted into grades using the following conversion table:-

* Mark  0        = NS (Not submitted)
* Marks 1 - 39   = F
* Marks 40 - 49  = D
* Marks 50 - 59  = C
* Marks 60 - 69  = B
* Marks 70 - 100 = A

## Advanced Requirements
1. Add a list of students to the course class.
2. Print out an enrolment list for a course.

## Design
*My design:*

![Class Diagram](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app212-grades/tests/design.png)

## Testing Stage 1

The following tests should be carried out first without any coding:-

1. Create and print a student with your name
2. Create a course with your course details
3. Enrol the student on the course
4. Print the student's course
4. Create a module (co452 Programming Concepts)
5. Add the module to the course.
6. Create a ModuleMark
7. Set a value for the ModuleMark
8. Add a ModuleMark to a student
9. Print out the Transcript.
![Grades Tests Stage 1](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app212-grades/tests/testing%20stage%201.png)
![Grades Tests Stage 1](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app212-grades/tests/testing%20stage%201a.png)
[Tests Stage 1](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app212-grades/tests/testing%20stage%201.txt)

## Testing Stage 2
You will see that the Student class cannot print out grades, module details or marks.  

Code needs to be added to:-

1. Add four modules to a course.
2. Print out the course with four modules
3. Award test marks for all four modules in the Student class
4. Print out the Student Transcript with four module marks
5. Convert a mark into a grade (in the course class)
6. Print out the Student Transcript with four grades.
7. Calculate an average mark and grade for the Student's course.
8. Print out the average mark and grade in the Student transcript.

The tests can be completed using the BlueJ object-bench and some test code.  The results recorded in the terminal window and saved as a text file.
The text file should be stored in the repository, and a link to that file added here.

![Grades Tests Stage 2](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app212-grades/tests/testing%20stage%202.png)

[Link to the Terminal Window Tests Stage 1](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app212-grades/tests/testing%20stage%201.txt)     
[Link to the Terminal Window Tests Stage 2](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app212-grades/tests/testing%20stage%202.txt)

## Real Marking System
![BNU-CMS](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/bnu-cms.jpg)

## Additional testing:
1. Testing that if any module has not been passed (mark < 40) then there can be no overall course mark or grade.
2. All marks should be 0 to 100, what happens if a mark of 200 is entered?
3. What happens if a 5th module is added to a course?
 
I did also additional testing (with screenshot) what happened if:
1) mark is<40 ( module and course should be not completed if I added mark < 40 as 'not passed', but here is completed, so we need to add limitations)
2) If I entered 200%, App print this value as "NS" - (This is not a normal value, because we can use only range (0,100) ;
3) If I add the 5th or 6th Module, these modules are normally added to the course (and should not, because this app should be limited by only 4 modules, because only when I have added 4 modules comes out the real average of the marks from this course.

Here is a screenshot from my additional testing:

![Grades Additional testing](https://github.com/Milena002/BlueJ-Apps21-1/blob/master/app212-grades/tests/additional%20testing.png)

## Evaluation
A list of 5 possible limitations of its functionality or improvements that could be made to this application to make it more useful

1. This application needs to be limited to 4 modules as new modules can be added all the time, but this does not agree with the final grade for the course as in the code the grade point average is divided by 4.
2. This application has no code, in case the grade for a particular module is <40%, the module should fail, as well as the course. And here it turns out that you can pass the course even with a failed module, which is a mistake.
3. This application does not have a user interface.
4. Student grades cannot be changed.
5. The application still has the same modules, it is impossible to modify them in the case of a different course.