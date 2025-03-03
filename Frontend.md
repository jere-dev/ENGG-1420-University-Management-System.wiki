# Front-End Planning and Development

The GUI interface must consist of a total of at least **21** different pages that present the user/admin with varying information based on their choosing. While students and faculty members can (mostly) only read information, administrators require an application that can handle creating, editing and deleting subjects, courses, students, faculty, and so on.

**THIS IS NOT FINALIZED DOCUMENTATION.** Some pages 

## Table of Contents

- [Login](#login)
- [Dashboard](#dashboard)
- [Subjects](#subjects)
- [Courses](#courses)
- [Students](#students)
- [Faculty](#faculty)
- [Events](#events)

---
## Login

```
Type: all
Goes to: Dashboard
```

The first menu that the user must pass through in order to access the UMS. The login menu should:
- Verify user credentials.
  1. Verify the credentials to a student, faculty, or admin entry in the database/.xlsx file.
  2. Declare the user type specific to the student/faculty/admin _login after successfully matching the credentials in the database._ (Each one results in a different interface.)
  3. Open the dashboard for a successful login.
- _Optional: Handle a "forgot password" request._


---
## Dashboard

```
Follows from: Login
Type: student, faculty, admin
Goes to:
- Subjects List (Read-Only)
- Subject Manager
- ...
```

A user's entrance menu after logging into the UMS. The dashboard should entail the following.
- Recently accessed menus.
- Upcoming registered events (notifications of two days before).
- A sidebar with buttons to access: *
  - Subjects
    - Subject List (Read-Only)
    - Subject Manager
  - Courses
    - ...
  - Students
  - Faculty
  - Events

_\* Each button, depending on the user type, links to a type-specific page._

---
## Subjects

### Subject List (Student, Faculty)

```
Follows from: Dashboard
Type: student, faculty
Goes
```

Lists all the subjects in the database. 
- Each subject entry should list the (a) name, (b) code, and (c) a link to the courses under the subject.
- Users can search for a subject with a search bar that modifies the displayed subject list.
- _Subjects that cannot be displayed on the current screen are displaced to a succeeding page._

### Courses of Subject

```
Follows from: Subject List
Type: student, faculty
Goes to: none
```

A list of all courses under a subject. Each course entry contains the (a) name and (b) code.

### Subject Manager (Admin)

```
Follows from: Dashboard
Type: admin
Goes to: none
```

Extends [Subject List (Student, Faculty)](#subject-list-student-faculty) with the option to edit each entry. Administrators must be able to:
- Create new subjects;
- Edit existing subjects;
  - Changing the subject name/code

### Subject Editor

```
Follows from: Subject Manager (Admin)
Type: admin
```

Presents an editable menu with a pre-existing or blank subject. The following properties can be modified:
- Subject name and code
- Link and unlink existing courses from a table with a search function
  - Courses under the subject can be removed
  - Courses with no subject can be added

The subject can also be deleted here from this menu.

---
## Courses

### Course List (Student)

```
Follow from: Dashboard
Type: student
Goes to: Course Profile
```

A list of the courses that they are enrolled in. Each entry has the following:
- Subject name;
- Course name, code, and section number;
- Clicking each course goes to a course profile tab.

### Course Profile (Student)

```
Follows from: Course List (Student)
Type: faculty
Goes to: Faculty Profile (Student)
```

A window displaying:
- The course's name and code;
- The teaching professor _(click leads to faculty profile)_;
- Course capacity;
- Scheduling i.e. lecture times.

### Course List (Faculty)

```
Follow from: Dashboard
Type: faculty
Goes to: Course Profile (Faculty)
```

A list of the courses that the faculty member teaches. 
- Course name and code;
- Capacity of the course;
- Lecture times.
- Link to course profile with student enrollment list.

### Course Profile (Faculty)

```
Follows from: Course List (Faculty)
Type: faculty
Goes to: none
```
A window displaying:
- The course's name and code;
- The teaching professor;
- Course capacity;
- Scheduling i.e. lecture times.

Extends [Course List (Student)](#course-list-student) with a scrollable list of enrolled students. Each student entry contains:
- First and last name;
- Student ID;
- Current course grade.

### Course Manager (Admin)

```
Follows from: Dashboard
Type: admin
Goes to: Course Editor
```

A list of all the courses in the database **with a search function**. Each entry includes:
- The course's subject name;
- The course name and code;
- The teaching professor's name;
- A button/link to a list of enrolled students;
- A button to edit the course properties.

_Optional: create hyperlinks that allow the admin to quick-access the professor's profile._  
At the top of the page, there is a button to add a new course.

### Course Editor

```
Follows from: Course Manager
Type: admin
Goes to: none
```

An editable course profile for the administrator to edit course properties.
- Text-fields for course name and section number _(course number should be automatically generated)_;
- Text-field for course capacity;
- Dropdown menu for selecting the linked subject and professor;
- Custom edit field for lecture time, exam date/time;
- Editable text-field for location;
- List of students;
  - Student first and last name
  - ID number
  - Button to un-enroll student from course
- Search function and button to add non-enrolled students to the course _(left to interpretation)_;
- Button for cancel/delete the course.

---
## Students

### Student Profile (Student)

```
Follows from: Dashboard
Type: student
Goes to: Tuition, Past Grades
```

A profile to display the student's following personal and academic information.
- First and last name;
- Academic level, thesis title (if applicable) and program progress;
- ID number;
- Profile photo;
- Address, email address and phone;
- Link to past tuition information and past course grades;
- List of enrolled courses.
  - Course name
  - Course code
  - Section number
  - Grade
  - _Link to course profile (optional)_

Inside this page, the user can edit their password and replace their profile photo.

### Tuition List

```
Follows from: Student Profile (Student)
Type: student
Goes to: none
```

A list of all academic semesters where the student has paid tuition, sorted ascending by most recent.
- Academic semester
- Tuition paid

### Past Grades

```
Follows from: Student Profile (Student)
Type: student
Goes to: none
```

A list of past grades achieved in courses by the student. Since courses can be removed or edited and the record cannot, all information is stored in simple terms.
- Course name, code and section number;
- Course's subject name and code;
- Professor's name;
- Achieved grade.

### Student List (Faculty)

```
Follows from: Dashboard
Type: faculty
Goes to: none
```

A list of all students enrolled in the professor's courses with basic academic information. Each entry contains:
- ID number;
- First and last name;
- Course code(s) and associated grade(s).

<!---
### Student Profile (Faculty)

```
Follows from: Student List (Faculty)
Type: faculty
Goes to: none
```

Basic academic profile of a student meant for a faculty user.
- First and last name;
- Academic level and thesis title (if applicable)
- ID number;
- Profile photo;
- List of courses enrolled under the faculty user.
  - Course name
  - Course code
  - Section number
  - Grade
-->

### Student Manager (Admin)

```
Follows from: Dashboard
Type: admin
Goes to: Student Editor
```

A list of all students as well as a search function.
- First and last name
- Academic level
- Student ID
- Edit student button
A button opens up [Student Editor](#student-editor) to create a new student from scratch.

### Student Editor

```
Follows from: Student Manager (Admin)
Type: admin
Goes to: none
```

An administrator has full edit access to a student's properties:
- First and last name
- Academic level and thesis title (if applicable)
- _Student ID *_
- Profile photo
- Address, email address, **password** and phone number
- List of past tuition information
  - Academic semester
  - Tuition paid
- List of past course grades (academic record)
  - Course's name, code and section number
  - Course's subject name and code
  - Professor name
  - Grade achieved
- List of current course grades (enrolled)
  - Course name, code, and section number
  - Grade achieved

Admin also has a button to delete the student's record from this window.  
_* Unsure if the student ID is necessarily editable by administrators._

---
## Faculty

### Faculty List (Student)

```
Follow from: Dashboard
Type: student
Goes to: none
```

Students get to view a list of every professor in their enrolled courses.
- Name
- Research interest
- Course(s) taught (specific to student's enrolled courses)
- Email
- Office location

### Faculty Profile (Faculty)

``` 
Follows from: Dashboard
Type: faculty
Goes to: none
```

Faculty user being able to view their information and change their profile photo/password.
- Name
- Degree
- Research interest
- List of courses offered
- Email
- Office location
- Profile photo
- Password

### Faculty Manager (Admin)

```
Follows from: Dashboard
Type: admin
Goes to: Faculty Editor
```

A list of basic faculty information as well as a search function. A button leads to creating a new professor profile in [Faculty Editor](#faculty-editor).
- Name
- Degree
- Research interest
- Edit button

### Faculty Editor

```
Follows from: Faculty Manager (Admin)
Type: admin
Goes to: none
```

An information editor menu to edit or delete a faculty profile. The following properties can be changed:
- Name
- Degree
- Research interest
- List of courses offered
- Email
- Office location
- Profile photo
- Password

---
## Events

### Event List (Read-Only)

```
Follows from: Dashboard
Type: student, faculty
Goes to: Event Calendar (Read-Only), Event Details
```



### Event Calendar (Read-Only)

```
Follows from: Event List (Read-Only)
Type: student, faculty
Goes to: Event List (Read-Only), Event Details
```



### Event Details

```
Follows from: Event List (Read-Only), Event Calendar (Read-Only)
Type: student, faculty
Goes to: none
```



### Event Manager (Admin)

```
Follows from: Dashboard
Type: admin
Goes to: Event Calendar (Admin), Event Editor
```



### Event Calendar (Admin)

```
Follows from: Event Manager (Admin)
Type: admin
Goes to: Event Manager (Admin), Event Editor
```



### Event Editor

```
Follows from: Event Manager (Admin), Event Calendar (Admin)
Type: admin
Goes to: none
```

