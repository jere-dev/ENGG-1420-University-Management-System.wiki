# UMS Progress Report 
*2025-02-25*

This outline lists, outlines, and summarizes every Java class and .fxml files created as of 2025-02-25 for the UMS.

- [Back-End](#back-end)
  - [Course](#course)
  - [CourseManager](#coursemanager)
  - [database](#database)
  - [Event](#event)
  - [EventManager](#eventmanager)
  - [Prof](#prof)
  - [ProfManager](#profmanager)
  - [Student](#student)
  - [StudentManager](#studentmanager)
  - [Subject](#subject)
  - [SubjectManager](#subjectmanager)
- [Front-End](#front-end)
  - [CourseCatalogController](#coursecatalogcontroller)
  - [DashboardController](#dashboardcontroller)
  - [EventManagerController](#eventmanagercontroller)
  - [FacultyListController](#facultylistcontroller)
  - [LoginController](#logincontroller)
  - [StudentListController](#studentlistcontroller)
  - [ProfileController](#profilecontroller)
  - [SubjectManagerController](#subjectmanagercontroller)
- [Unlinked .fxml Files](#unlinked-fxml-files)
  - [subject\_catalog](#subject_catalog)
  - [faculty\_course\_catalog.fxml](#faculty_course_catalogfxml)
  - [faculty\_profile\_admin.fxml](#faculty_profile_adminfxml)
  - [student\_profile\_admin.fxml](#student_profile_adminfxml)
  - [student\_profile\_faculty.fxml](#student_profile_facultyfxml)
  - [student\_profile\_student.fxml](#student_profile_studentfxml)


## Back-End

### Course

An object encompassing the data for one course under a subject:
- Course name, course code, subject code;
- Student capacity, lecture time, exam date, location.

```Java
public class Course {
    public Course(String _name, String _code, 
            int _capacity, String _section, 
            String _lecTime, String _examDate,
            String _location, Subject _subject);
    public void removeStudent();    // removes enrolled student
    public void removeSelf();   // deletes course from database
}
```

### CourseManager

A Hashmap wrapper for all courses within the university database.

```Java
public class CourseManager {
    public static void loadCourses();   // loads courses from .xlsx
    public static void removeCourse();  // removes courses from .xlsx
    public static void addCourse(String _name, String _code, 
            int _capacity, String _section, 
            String _lecTime, String _examDate, 
            String _location, Subject _subject);    // creates new course in database
    public static void getCourse(); // retrieves course via course name
}
```

### Database

Unknown current function. Should read and output the .xlsx file to terminal.

### Event

An object encompassing the properties of an event:
- Name, code, description, location;
- Image symbolizing the event;
- Date and time;
- Student capacity and cost.

```Java
public class Event {
    public Event(String _name, String _code, 
            String _description, String _image, 
            String _location, String _dateAndTime,
            int _capacity, String _cost);
    public void removeSelf();   // deletes event from database
    public void removeStudent(Student _student); // removes student from event
    public void addStudent(Student _student);   // adds student to event
    /* public void removeProf(Prof _prof);
    public void addProf(Prof _prof); */
}
```

### EventManager

A Hashmap wrapper for events based on the event name.

```Java
public class EventManager {
    public static void load();  // loads all events from .xlsx
    public static void removeEvent(Event _event);   // removes events from .xlsx 
}
```

### Prof

A professor has the following properties:
- Name, degree, research interest;
- Email address, office location;
- An adjustable profile picture;
- The list of courses that they teach.

```Java
public class Prof {
    String name, degree, researchInterest;
    String email, officeLocation;
    ArrayList<Course> courses;
    ArrayList<Event> events;
    public Prof(String _name, String _profilePhoto, String _degree, 
                String _researchIntereset, String _email, String _officeLocation);
    public void removeSelf();   // remove from database
    public void removeCourse(); public void addCourse(Course _course); 
    public void addEvent(Event _event); public void removeEvent(Event _event);
}
```

### ProfManager

A Hashmap wrapper that stores all the faculty members under their name.

```java
public class ProfManager {
    ...
    public static void loadProfs(); // load professors from excel file to manager
    public static Prof getProf(String _name);
    
    public static void addCourse(Prof _prof, Course _course); 
    public static void removeCourse(Prof _prof, Course _course);
    
    public static void addEvent(Prof _prof, Event _event); 
    public static void removeEvent(Prof _prof, Course _course);
    
    public static void remove(Prof _prof);
}
```

### Student

A student has the following properties:
- Name, student ID, academic level, thesis title;
- Address, email address, phone number;
- A list of courses, subjects, and registered events;
- A list of associated courses' professors;
- Degree progress.

```java
public class Student {
    public Student(String _name, String _ID, String _profilePhoto, String _address,
                   String _telephone, String _emailAddress, String _currentSemester,
                   String _acadmeicLevel, String _thesisTitle, float _progress)
    public void addCourse(Course _course); public void removeCourse(Course _course);
    public void addEvent(Event _event); public void removeEvent(Event _event);
    public void removeSelf();
}
```

### StudentManager

A Hashmap wrapper that stores all the students in the database.

```java
public class StudentManager {
    public static void loadStudents();
    public static void addStudent(String _name, String _ID, 
                                  String _profilePhoto, String _address,
                                  String _telephone, String _emailAddress,
                                  String _currentSemester, String _academicLevel,
                                  String _thesisTitle, float _progress);
    public static void removeStudent(Student _student);
    public static Student getStudent(String _name);
}
```

### Subject

A subject contains courses in which students can enroll for and professors can teach.
- Course name, course code;
- List of courses under the subject.

```java
public class Subject {
    public String name, code;
    public Subject(String _name, String _code);
    public void edit(String _name, String _code);
    public void addCourse(Course _course); public void removeCourse(Course _course);
}
```

### SubjectManager

An editable list of all the subjects in the database.

```java
public class SubjectManager{
    public static void loadSubjects();
    public static void addSubject(String _name, String _code);
    public static void deleteSubject(Subject _subject);
    public static Subject getSubject(String _name);
    public static void removeCourse(Subject _subject, Course _course);
}
```

## Front-End

### CourseCatalogController
*attached to course_catalog.fxml*

Handles a student's course catalog:
- A search bar;
- A list of courses found with the search term.

```Java
public class CourseCatalogController{
    private TextField searchField;
    private Button searchButton;
    private void handleSearch(ActionEvent event);   // lists courses under search term
}
```

### DashboardController
*attached to dashboard.fxml*

Handles buttons on the dashboard (screen after login):
- Subject manager, event manager, course catalog;
- Student list, faculty list;
- User profile, home (return to dashboard).

```Java
public class DashboardController {
    private Button dashboardButton, subjectManagerButton,
            studentListButton, facultyListButton,
            EventManagerButton, courseCatalogButton, 
            profileButton;
    ... // methods to load pages from buttons
}
```

### EventManagerController
*attached to event_manager_admin.fxml*

An admin menu to add, edit and delete events.

```Java
public class EventManagerController {
    private Button addEventButton, editEventButton, deleteEventButton;
    private void handleAddEvent(ActionEvent event);  // opens event creation menu
    private void handleAddEvent(ActionEvent event);  // opens event editor menu
    private void handleDeleteEvent(ActionEvent event);
}
```

### FacultyListController
*attached to faculty_list.fxml*

A search menu for and list of faculty members across the system for administrators.

```Java
public class FacultyListController {
    private TextField searchField;
    private Button searchButton;
    private void handleSearch(ActionEvent event);   // start searching for faculty
}
```

### LoginController
*attached to login.fxml*

The login menu that checks a user's incoming username and password, checks the type of user (student, faculty, admin), and loads the usertype-specific dashboard.

```Java
public class LoginController {
    ...; // username, password textFields and button interface
    private void handleLogin(ActionEvent event) {
        String username = ..., password = ...;
        if ("admin".equals(username) && "admin".equals(password)) {...} // load admin dashboard
        else {...}  // report incorrect user/pass
    }
}
```

### StudentListController
*attached to student_list.fxml*

The admin search menu for all the students in the system.

```Java
public class StudentListController {
    private TextField searchField;
    private Button searchButton;
    private void handleSearch(ActionEvent event);   // search for all students
}
```

### ProfileController
*no link to .fxml file*

Unknown purpose - used for
 password changing.

```Java
public class ProfileController {
    private PasswordField currentPasswordField, newPasswordField;
    private Button changePasswordButton;
    private void handleChangePassword(ActionEvent event);   // change password
}
```

### SubjectManagerController
*attached to subject_manager_admin.fxml*

A menu for administrators to add, edit, or delete subjects.

```Java
public class SubjectManagerController {
    private Button addSubjectButton, editSubjectButton, deleteSubjectButton;
    private void handleAddSubject(ActionEvent event);   // add a subject to database
    private void handleEditSubject(ActionEvent event);  // edit a subject in database
    private void handleDeleteSubject(ActionEvent event);    // delete a subject from database
}
```

## Unlinked .fxml Files

### subject_catalog

Display to list the code and name of subjects. 

### faculty_course_catalog.fxml

Display to allow a faculty member to view the courses they have taught(?) and the students enrolled.

### faculty_profile_admin.fxml

Display to list and be able to edit:
- Profile information (name, email, office);
- List of courses assigned (course name and code).

### student_profile_admin.fxml

Display to list and be able to edit:
- Personal info (name, ID, address);
- Academic info (list of courses and grades).

### student_profile_faculty.fxml

Display to list the courses and associated grades of a student.

### student_profile_student.fxml

The student menu that displays their name and student ID. Students can also upload a profile photo and change their password here.