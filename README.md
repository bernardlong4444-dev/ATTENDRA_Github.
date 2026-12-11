ATTENDRA: QR Attendance Management System
A research project for Data Structures and Algorithms (CIT10333P)

College of Information Technology, University of Negros Occidental - Recoletos, Inc.
Group 8 - K23

Eufemio, Michelle G. | Longakit, Bernard F.

November 2026
ABOUT THE PROJECT
ATTENDRA is a Java console-based application that combines QR-code attendance recording with organized record management. Teachers open an attendance session and generate a session code; students submit that code to record their attendance. Records are kept in submission order, duplicate submissions are rejected, and schedules and rosters are displayed in sorted order.
The project was built to show data structures and algorithms doing real work in a running system, not just listed on paper. Every structure in the source is tied to an actual feature.
FEATURES
Teacher Portal:

1. Dashboard

2. Attendance Records

3. Generate QR

4. Class Schedules

5. Student Management

6. Reports

7. My Profile

8. Settings

Student Portal:

1. Dashboard

2. QR Attendance

3. Class Schedule

4. Attendance History

5. My Profile

6. Settings

REQUIREMENTS

- Java (JDK). The exact java -version output of the test machine is recorded in the test environment table of the manuscript.

- No external libraries. The whole application is a single source file.

HOW TO BUILD AND RUN
javac dsa.java

java dsa
The application runs in the console. Sign in with a registered user ID to open the Student or Teacher menu.
SAMPLE TEST DATA
Testing uses fictional identities and non-sensitive sample data only:

- Students: 2026001 (Bernard), 2026002 (Michelle)

- Teacher: T001

- Session code: CIT2026

No real credentials or personal data are used.
DATA STRUCTURES AND ALGORITHMS

- ArrayList: primary store for attendance records, students, schedules

- LinkedList: submission log in arrival order

- Custom Hash Table: record indexing and duplicate prevention (hashing, separate chaining, rehashing)

- HashMap: account lookup by user ID

- LinkedHashMap: session records displayed in submission order

- LinkedHashSet: unique student IDs per session

- TreeSet: schedules and rosters displayed in sorted order

- Linear search: schedule lookup by subject

- Filtering: attendance history and record filters by date or status

- Merge Sort: report rows ordered by date

Implemented from scratch: Custom Hash Table, linear search, filtering, and Merge Sort. The rest are Java's built-in collections used as general-purpose storage.
TESTING

- 20 functional and validation cases (T-01 to T-20)

- 4 integration cases (INT-01 to INT-04)

- Performance benchmarks for linear search, filtering, Custom Hash Table, Merge Sort, and TreeSet at input sizes from n = 100 to 10,000, with multiple trials and raw timings recorded

The full test tables and benchmark recording format are in Chapter 5 of the manuscript.
LIMITATIONS

- Console-based; a graphical user interface is a future improvement

- In-memory data only; records do not persist after the application closes

- Sign-in by registered ID only; no password authentication

- Fixed session code with no expiry; possession does not prove physical presence

- Same-machine submission; no cross-device or mobile workflow

- Does not replace official institutional attendance, grading, or student records

FUTURE WORK

- Java Swing GUI following the current portal layout

- File or database persistence

- Password sign-in with secure storage

- Session expiry and per-session unique tokens

- Class eligibility validation and QR scanning from student mobile devices

- Spreadsheet export of attendance reports

SDG ALIGNMENT
The project supports United Nations Sustainable Development Goal 4 (Quality Education) at a practical and limited level by helping teachers and students record and organize attendance. It does not claim to solve broader educational problems.
REPOSITORY CONTENTS

- dsa.java - application source (single file)

- README with build and run instructions

- Test scripts used for the benchmark measurements
