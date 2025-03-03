# Back-End Planning and Development

While the full database is retrieved from and written to the attached UMS.xlsx file, all data retrievals and requests will be directed to a written back-end database. An intermediary allows more convenience in further development rather than being at the whims of reading and writing to a .xlsx file.
- Students and faculty members have mainly *read-only access* to the database through a restricted interface.
- Administrators have *full access* (read, edit, delete) access to the database through their respective interface.

**THIS IS NOT FINALIZED DOCUMENTATION.**

## Table of Contents

- [Subjects](#subjects)
- [Courses](#courses)
- [Students](#students)
  - [Academic Record](#academic-record)
  - [Student](#student)
  - [Student Manager](#student-manager)
- [Faculty](#faculty)
  - [Professor](#professor)
  - [Professor Manager](#professor-manager)
- [Events](#events)
  - [Event](#event)

---
## Subjects

### Subject

A subject is a generalized field of research (e.g. biology, philosophy, visual arts). Each subject contains:
- A name and code;
- A list of courses linked to the subject.

**Declaration**

```java
public class Subject {...}
```

**Methods**

| Type and Modifier | Method Name             | Description                                                                    |
|-------------------|-------------------------|--------------------------------------------------------------------------------|
| `public String`   | `getName()`             | The name of the subject.                                                       |
| `public void`     | `setName(String)`       | Sets the name of the subject.                                                  |
| `public Course[]` | `getCourses()`          | A list of courses under the subject.                                           |
| `public boolean`  | `removeCourses(Course)` | Removes the course. Returns `true` if the course was found, `false` otherwise. |

### SubjectManager

...

---
## Courses

### Course

A "course" is a one-semester class with a standardized curriculum where students attend weekly lectures and take a final exam. 
Under a subject, multiple courses exist to distinguish themselves both by curriculum via **_course code_** (e.g. introductory vs. advanced) and by
schedule via **_section number_** (e.g. lecture time and location).

A course has the following properties:
- **Name** of the course
- Curriculum-specifying **course code**
- Class-specifying **section number**
- Linked **subject**
- Teaching **professor**
- Class **capacity**
- Weekly **lecture time**
- Scheduled **exam date/time**
- Teaching **location**

**Declaration**

```java
public class Course {...}
```

**Methods**

...

### CourseManager

...

---
## Students

### Academic Record

The academic record of a student will remain with them throughout their existence inside the UMS. A recording of the student's grade contains:
- Course name, code, section number, and teaching professor
- Course's subject name and code
- Grade achieved

**Declaration**

```java
public class GradeRecord {...}
```

**Methods**

| Type and Modifier | Method Name             | Description                                      |
|-------------------|-------------------------|--------------------------------------------------|
| `public String`   | `getCourseName()`       | The name of the course.                          |
| `public void`     | `setCourseName(String)` | Sets the name of the course.                     |
| `public int`      | `getCourseCode()`       | The course code.                                 |
| `public void`     | `setCourseCode(int)`    | Sets the course code.                            |
| `public int`      | `getSection()`          | The course section number.                       |
| `public void`     | `setSection()`          | Sets the course section number.                  |
| `public String`   | `getProf()`             | The name of the professor who taught the course. |
| `public void`     | `setProf()`             | Sets the name of the professor.                  |
| `public String`   | `getSbjName()`          | The subject name of the course.                  |
| `public void`     | `setSbjName(String)`    | Sets the subject name of the course.             |
| `public int`      | `getSbjCode()`          | The subject code of the course.                  |
| `public void`     | `setSbjCode(int)`       | Sets the subject code of the course.             |
| `public double`   | `getGrade()`            | The course grade.                                |
| `public void`     | `setGrade(double)`      | Sets the course grade.                           |               

### Student

The following student properties are necessary:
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
- Notifications enable communication via email integration. (?)

**Declaration**

```java
public class Student {
    // Constructor
    public Student(String _name, String _ID, String _profilePhoto,
                   String _address, String _telephone, String _emailAddress,
                   String _currentSemester, String _academicLevel,
                   String _thesisTitle, float _progress) {
      ...
    }
    ...
}
```

**Methods**

| Type and Modifier                | Method Name                  | Description                                                               |
|----------------------------------|------------------------------|---------------------------------------------------------------------------|
| `public String`                  | `getName()`                  | The name of the student.                                                  |
| `public void`                    | `setName(String)`            | Sets the name of the student.                                             |
| `public int`                     | `getID()`                    | The student ID.                                                           |
| `public void`                    | `setID(int)`                 | Sets the student ID.                                                      |
| `public String`                  | `getProfile()`               | The source path of the student's profile image.                           |
| `public void`                    | `setProfile(String)`         | Sets a new profile photo given the image source path.                     |
| `public String`                  | `getAddress()`               | The address of the student.                                               |
| `public void`                    | `setAddress(String)`         | Sets the address of the student.                                          |
| `public String`                  | `getEmail()`                 | The email of the student.                                                 |
| `public void`                    | `setEmail(String)`           | Sets the email of the student.                                            |
| `public int`                     | `getPhone()`                 | The phone number of the student.                                          |
| `public void`                    | `setPhone(int)`              | Sets the phone number of the student.                                     |
| `public double`                  | `getTuition(String)`         | Gets the tuition of a recorded semester.                                  |
| `public Hashmap<String, Double>` | `tuitionList()`              | Retrieves all tuition information linked based on the semester name.      |
| `public void`                    | `setTuition(String, double)` | Adds or replaces a tuition entry based on the semester.                   |
| `public void `                   | `deleteTuition(String)`      | Deletes a tuition entry based on the semester.                            |
| `public Course[]`                | `getCourses()`               | A list of the student's registered courses.                               |
| `public void`                    | `enroll(Course)`             | Enrolls the student to a course.                                          |
| `public void`                    | `unenroll(Course)`           | Un-enrolls the student to a course.                                       |      
| `public String`                  | `getAcademicLevel()`         | The student's academic level (`"Undergraduate"`, `"Graduate"`, `"Ph.D."`) |
| `public void`                    | `setAcademicLevel(String)`   | Sets the student's academic level.                                        |
| `public String`                  | `getThesis()`                | The student's thesis title if the student is attaining a Ph. D.           |
| `public String`                  | `setThesis(String)`          | Sets the thesis title if the student is attaining a Ph. D.                |
| `public double`                  | `getProgress()`              | The progress of the student in their program.                             |
| `public void`                    | `setProgress(double)`        | Sets the program progress of the student.                                 |
| `public boolean`                 | `isPassword(String)`         | Checks against the student's password.                                    |
| `public void`                    | `setPassword(String)`        | Sets the student's password.                                              |
| `public GradeRecord[]`           | `records()`                  | A list representing the student's academic records.                       |
| `public void`                    | `addRecord()`                |                                                                           |

### Student Manager

The student manager is a bridge between the UMS.xlsx database file and the front-end user interface. 
The information of every student can be retrieved and modified here, which also makes such changes to the .xlsx file.

**Declaration**

```java
public class StudentManager {...}
```

**Methods**

| Type and Modifier         | Method Name              | Description                                                       |
|---------------------------|--------------------------|-------------------------------------------------------------------|
| `public static void`      | `loadStudents()`         | Imports the list of students from the .xlsx file.                 |
| `public static void`      | `addStudent(Student)`    | Creates a new entry for the student in the database.              |
| `public static Student`   | `getStudent(String)`     | Retrieves a student object with the given name.                   |
| `public static void`      | `removeStudent(Student)` | Removes a student object from the database.                       |
| `public static Student[]` | `search(String)`         | Returns a list of students that closely match the search pattern. |

---
## Faculty

### Professor

A faculty member i.e. professor has the necessary following properties:
- Name
- Degree
- Research interest
- List of courses offered
- Email
- Office location
- Profile photo
- Password


The following functionality is expected:
- Faculty profiles are hyperlinked to the courses they teach.

**Declaration**

```java
public class Prof {
    // Constructor
    public Prof(String _name, String _profilePhoto, 
                String _degree, String _researchInterest,
                String _email, String _officeLocation) {...}
    ...
}
```

**Methods**

| Type and Modifier | Method Name             | Description                                   |
|-------------------|-------------------------|-----------------------------------------------|
| `public String`   | `getName()`             | The name of the professor.                    |
| `public void`     | `setName(String)`       | Sets the name of the professor.               |
| `public String`   | `getDegree()`           | The highest-attained degree of the professor. |
| `public void`     | `setDegree(String)`     | Sets the degree of the professor.             |
| `public String`   | `getInterest()`         | The research interest of the professor.       |
| `public void`     | `setInterest(String)`   | Sets the professor's research interest.       |
| `public Course[]` | `offeredCourses()`      | The courses offered by the professor.         |
| `public void`     | `addCourse(Course)`     | Adds to a professor's course offering.        |
| `public void`     | `removeCourse(Course)`  | Removes a professor's course offering.        |
| `public String`   | `getEmail()`            | Retrieves a professor's email address.        |
| `public void`     | `setEmail(String)`      | Sets a professor's email address.             |
| `public String`   | `getOffice()`           | The professor's office location.              |
| `public void`     | `setOffice(String)`     | Sets a professor's office location.           |
| `public boolean`  | `isPassword(String)`    | Checks against the professor of the password. |
| `public String`   | `setPassword(String)`   | Sets a new professor password.                |

### Professor Manager

Bridges the Professors with the .xlsx file using a list of all the professors based on their name.

**Declaration**

```java
public class ProfManager{...}
```

**Methods**

| Type and Modifier      | Method Name        | Description                                                         |
|------------------------|--------------------|---------------------------------------------------------------------|
| `public static void`   | `loadProfs()`      | Loads all professors' information from the .xlsx file.              |
| `public static void`   | `addProf(Prof)`    | Adds a professor entry to the database.                             |
| `public static void`   | `removeProf(Prof)` | Removes a professor entry from the database.                        |
| `public static Prof`   | `getProf(String)`  | Retrieves a professor with the given name.                          |
| `public static Prof[]` | `search(String)`   | Returns a list of professors that closely match the search pattern. |

---
## Events

### Event

Examples of an event include seminars and workshops. Any student or faculty member can register for events. Events have the following properties:
- Name
- Identification code
- Description
- Header image
- Location
- Date and time
- Capacity
- Cost
- List of registered attendees (students and faculty)

**Declaration**

```java
public class Event {
    // Constructor
    public Event(
            String _name, String _code, String _description, 
            String _image, String _location, String _dateAndTime,
            int _capacity, String _cost) {
      ...
    }
    ...
}
```

**Methods**
