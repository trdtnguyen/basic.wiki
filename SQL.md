Courses: CourseID*, CourseName, TeacherID
Teachers: TeacherID*, TeacherName
Students: StudentID*, StudentName
StudentCourses: CourseID*, StudentID*

Query 1: Get a list of all students and how many courses each student is enrolled in.

```sql
SELECT Students.StudentName, Students.StudentID, count(StudentCourses.CourseID) as [cnt]
FROM Students LEFT JOIN StudentCourses
GROUP BY Students.StudentID, Students.StudentName
```

Query 2: Get a list of all teachers and how many students they each teach. If a teacher teaches the same student in two courses, you should double count the student. Sort the list in descending order of the number of students a teacher teaches

```sql
SELECT TeacherName, isnull(StudentSize.Number, 0)
FROM Teachers LEFT JOIN
(SELECT TeacherID, count(StudentCourses.CourseID) as [Number]
FROM Courses INNER JOIN StudentCourses
ON Courses.CourseID = StudentCourses.CourseID) StudentSize
ON Teachers.TeacherID = StudentSize.TeacherID
ORDER BY StudentSize.Number DESC
GROUP BY Courses.TeacherID
```