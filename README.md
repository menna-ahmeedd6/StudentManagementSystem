# Student Management System

A Java (NetBeans / Maven) application for managing student records, grades, courses and timetables.
The project is built around **5 design patterns** (Singleton, Factory, Observer, Decorator, Proxy) and follows the **SOLID principles**.

## 1. Project Idea

The system lets you:
- create courses (Core, Elective, Lab) and students (Undergraduate, Graduate, Part-time);
- enrol / drop students with credit-limit rules per student type (18 / 12 / 9 credits);
- record scores, calculate final grades, letter grades and GPA;
- notify students, the advisor and an audit log whenever a grade is posted;
- apply grading rules (curve, attendance bonus, late penalty) flexibly;
- protect student records with role-based access (Student / Instructor / Admin).

It is a console application (GUI is optional). `Main` runs a demo scenario that shows every pattern.

## 2. How to Run

1. Open NetBeans: **File > Open Project** and select this folder.
2. Right-click the project > **Run** (main class: `com.sms.Main`).

Requires JDK 8 or newer. Sample output is in `sample_output.txt`. Documentation and slides are in `docs/`.

## 3. Project Structure

```
src/main/java/com/sms
├── Main.java            demo scenario
├── model/               Course, Student and their subclasses, GradeRecord
├── singleton/           CourseRegistrationSystem, GradeProcessingSystem
├── factory/             CourseFactory, StudentFactory (+ enums)
├── observer/            GradeObserver, AdvisorNotifier, AuditLogObserver
├── decorator/           GradeCalculator + Curve / AttendanceBonus / LatePenalty decorators
└── proxy/               StudentRecordService, StudentRecordServiceImpl, StudentRecordProxy
```

## 4. Design Patterns

| Pattern | Where | Why |
|---|---|---|
| **Singleton** (mandatory) | `CourseRegistrationSystem`, `GradeProcessingSystem` | Enrolment must be tracked in one place only, and all grade calculations must be handled uniformly. Private constructor + thread-safe `getInstance()` (double-checked locking, `volatile`). |
| **Factory** (mandatory) | `CourseFactory`, `StudentFactory` | Create courses (Core, Elective, Lab) and students (Undergraduate, Graduate, Part-time) by type, so client code never uses `new` on concrete classes. |
| **Observer** | `GradeProcessingSystem` (subject), `GradeObserver` implemented by `Student`, `AdvisorNotifier`, `AuditLogObserver` | When a grade is posted, the student is notified, the advisor is warned about failures, and an audit log is updated, without the subject knowing the details of each observer. |
| **Decorator** | `GradeCalculator`, `BaseGradeCalculator`, `CurveDecorator`, `AttendanceBonusDecorator`, `LatePenaltyDecorator` | Grading rules differ per course. Small decorators are stacked in any order instead of creating a subclass for every combination. |
| **Proxy** | `StudentRecordProxy` protecting `StudentRecordServiceImpl` | Protection + logging proxy: a student can only view his own transcript and cannot submit grades; an instructor can submit grades. |

## 5. SOLID Principles

**S - Single Responsibility**
Each course type, student type and decorator is its own class with one job (e.g. `LatePenaltyDecorator` only applies a late penalty). `StudentRecordProxy` only handles access control and logging, while `StudentRecordServiceImpl` does the real work.

**O - Open/Closed**
New grading rules are added by creating a new decorator, and new notifications by creating a new `GradeObserver`, without modifying `GradeProcessingSystem` or existing decorators.

**L - Liskov Substitution**
Any `CoreCourse` / `LabCourse` can be used where a `Course` is expected, any student subclass where a `Student` is expected, any decorator where a `GradeCalculator` is expected, and `StudentRecordProxy` wherever a `StudentRecordService` is expected.

**I - Interface Segregation**
Interfaces are small and focused: `GradeObserver` (1 method), `GradeCalculator` (2 methods), `StudentRecordService` (2 methods). No class is forced to implement methods it does not need.

**D - Dependency Inversion**
`GradeProcessingSystem` depends on the abstractions `GradeObserver` and `GradeCalculator`, and the proxy depends on the `StudentRecordService` interface rather than the concrete implementation.

### Known limitations (honest notes)
- The two Singletons each have several responsibilities (e.g. `CourseRegistrationSystem` handles enrolment, the course catalogue and fee calculation), so SRP is only partly met there.
- The factories use a `switch`, so adding a new type means editing the factory (OCP is only partly met there).
- `StudentRecordServiceImpl` calls the Singletons directly instead of receiving them through an interface (DIP is only partly met there).

## 6. Sample Output (excerpt)

```
=== 1) SINGLETON: only one instance of each system ===
   Registration same instance? true
   GradeProcessing same instance? true
...
=== 6) PROXY: access control on student records ===
   [Proxy log] STUDENT Sara Ahmed -> viewTranscript(S002)
   ACCESS DENIED: Students can only view their own transcript.
```
