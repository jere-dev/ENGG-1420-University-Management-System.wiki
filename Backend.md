# Back-End Planning and Development

While the full database is retrieved from and written to the attached UMS.xlsx file, all data retrievals and requests will be directed to a written back-end database. An intermediary allows more convenience in further development rather than being at the whims of reading and writing to a .xlsx file.
- Students and faculty members have mainly *read-only access* to the database through a restricted interface.
- Administrators have *full access* (read, edit, delete) access to the database through their respective interface.

## Table of Contents

- [Subjects](#subjects)
- [Courses](#courses)
- [Students](#students)
- [Faculty](#faculty)
- [Events](#events)

## Subjects



## Courses

## Students

### Academic Record

The academic record of a student will remain with them throughout their existence inside the UMS. A recording of the student's grade contains:
- Course name and code
- Course's subject name and code
- Grade achieved

```java
public class GradeRecord {...}
```

| Type and Modifier | Method Name             | Description                          |
|-------------------|-------------------------|--------------------------------------|
| `public String`   | `getCourseName()`       | The name of the course.              |
| `public void`     | `setCourseName(String)` | Sets the name of the course.         |
| `public int`      | `getCourseCode()`       | The course code.                     |
| `public void`     | `setCourseCode(int)`    | Sets the course code.                |
| `public String`   | `getSbjName()`          | The subject name of the course.      |
| `public void`     | `setSbjName(String)`    | Sets the subject name of the course. |
| `public int`      | `getSbjCode()`          | The subject code of the course.      |
| `public void`     | `setSbjCode(int)`       | Sets the subject code of the course. |
| `public double`   | `getGrade()`            | The course grade.                    |
| `public void`     | `setGrade(double)`      | Sets the course grade.               |               

### Student

Each student has the following properties:
- Name
- Student ID
- Profile photo
- Address
- Email address
- Phone
- Tuition information (hashmap linking an academic semester to paid tuition)
- List of registered courses
- List of registered subjects
- Record of academic performance (list of courses enrolled and achieved grades)
- Academic level (undergraduate, graduate, Ph.D.)
  - Thesis title (Ph.D. students only)
- Program progress

Students should be able to:
  - Read information
  - Edit password and profile photos

The following functionality is expected for students:
- Student IDs are automatically generated.


```java
public class Student {...}
```

| Type and Modifier                | Method Name                | Description                                                               |
|----------------------------------|----------------------------|---------------------------------------------------------------------------|
| `public String`                  | `getName()`                | The name of the student.                                                  |
| `public void`                    | `setName(String)`          | Sets the name of the student.                                             |
| `public int`                     | `getID()`                  | The student ID.                                                           |
| `public void`                    | `setID(int)`               | Sets the student ID.                                                      |
| `public String`                  | `getProfile()`             | The source path of the student's profile image.                           |
| `public void`                    | `setProfile(String)`       | Sets a new profile photo given the image source path.                     |
| `public String`                  | `getAddress()`             | The address of the student.                                               |
| `public void`                    | `setAddress(String)`       | Sets the address of the student.                                          |
| `public String`                  | `getEmail()`               | The email of the student.                                                 |
| `public void`                    | `setEmail(String)`         | Sets the email of the student.                                            |
| `public int`                     | `getPhone()`               | The phone number of the student.                                          |
| `public void`                    | `setPhone(int)`            | Sets the phone number of the student.                                     |
| `public Hashmap<String, Double>` | `tuition()`                | A record of tuition paid for enrolled semesters.                          |
| `public ArrayList<Course>`       | `registeredCourses()`      | A list of the student's registered courses.                               |
| `public String`                  | `getAcademicLevel()`       | The student's academic level (`"Undergraduate"`, `"Graduate"`, `"Ph.D."`) |
| `public void`                    | `setAcademicLevel(String)` | Sets the student's academic level.                                        |
| `public String`                  | `getThesis()`              | The student's thesis title if the student is attaining a Ph. D.           |
| `public String`                  | `setThesis(String)`        | Sets the thesis title if the student is attaining a Ph. D.                |
| `public double`                  | `getProgress()`            | The progress of the student in their program.                             |
| `public void`                    | `setProgress(double)`      | Sets the program progress of the student.                                 |          

## Faculty

## Events