# Front-End Planning and Development

The GUI interface must consist of a total of at least **16** different pages that present the user/admin with varying information based on their choosing. While students and faculty members can (mostly) only read information, administrators require an application that can handle creating, editing and deleting subjects, courses, students, faculty, and so on.

**THIS IS NOT FINAL DOCUMENTATION.**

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

> Type: all

The first menu that the user must pass through in order to access the UMS. The login menu should:
- Verify user credentials.
  1. Verify the credentials to a student, faculty, or admin entry in the database/.xlsx file.
  2. Declare the GUI type specific to the student/faculty/admin user after successfully matching the credentials in the database. (Each one results in a different interface.)
  3. Open the dashboard for a successful login.
- _Optional: Handle a "forgot password" request._


---
## Dashboard

```
Follows from: Login
Type: student, faculty, admin
```

A user's entrance menu after logging into the UMS. The dashboard should entail the following.
- Recently accessed menus.
- Upcoming registered events (notifications of two days before).
- A sidebar with buttons to access:
  - Subjects
  - Courses
  - Students
  - Faculty
  - Events

---
## Subjects

### Subjects List (Read-Only)

```
Follows from: Dashboard
Type: student, faculty
```

Lists all the subjects in the database. 
- Each subject entry should list the (a) name, (b) code, and (c) courses under the subject. 
- Users can search for a subject with a search bar that modifies the displayed subject list.
- _Subjects that cannot be displayed on the current screen are displaced to a succeeding page._
- _(Do read-only users see the courses under the subject?)_

### Subject Manager (Admin)

```
Follows from: Dashboard
Type: admin
```

Extends [Subject List (Read-Only)](#subjects-list-read-only) with the option to edit each entry. Administrators must be able to:
- Create new subjects
- Edit existing subjects
  - Changing the subject name/code
  - Linking/unlinking existing courses from the subject
- Delete existing subjects

### Subject Editor

```
Follows from: Subject Manager (Admin)
Type: admin
```

Presents an editable menu with a pre-existing or blank subject. The following properties can be modified:
- Subject name and code
- Link and unlink existing courses from a dropdown menu (only courses with no subject will be displayed.)

---
## Courses

### Course List (Student)

```
Follow from: Dashboard
Type: student
```

Students see a list of the courses they are enrolled in.

### Course List (Faculty)

```
Follow from: Dashboard
Type: faculty
```

Extends [Course List (Student)](#course-list-student) to list the courses that the faculty member teaches.

---
## Students


---
## Faculty

---
## Events
