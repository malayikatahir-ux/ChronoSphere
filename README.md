# ChronoSphere
**Java 21 · Swing · NetBeans · Object oriented programming**

ChronoSphere is a desktop toolkit for calculating dates, comparing time zones and counting workdays. Six role menus give students, teachers, travellers and other users different paths to the tools.

[Browse all Java files](ChronoSphereProject/src/) · [Start screen](ChronoSphereProject/src/ChronoSphere2.java) · [Role selection](ChronoSphereProject/src/PersonDetails.java) · [Original ZIP](ChronoSphereProject.zip)

## Where to start

| Question | Source |
| --- | --- |
| How does the user choose a role? | [PersonDetails](ChronoSphereProject/src/PersonDetails.java) opens one of six Swing forms. |
| How do the menus differ? | [General](ChronoSphereProject/src/GeneralUser.java) · [Student](ChronoSphereProject/src/Student.java) · [Teacher](ChronoSphereProject/src/Teacher.java) · [Professional](ChronoSphereProject/src/Professional.java) · [Traveller](ChronoSphereProject/src/Traveller.java) · [Researcher](ChronoSphereProject/src/Researcher.java) |
| Where are the calculations? | [Date difference](ChronoSphereProject/src/DateCalculator.java) · [Workdays](ChronoSphereProject/src/WorkdaysCalculator.java) · [Time zones](ChronoSphereProject/src/TimeZoneCalculator.java) · [Birth year](ChronoSphereProject/src/BirthYearEstimation.java) |
| How are date events stored? | [HistoryFinder](ChronoSphereProject/src/HistoryFinder.java) reads [events.txt](ChronoSphereProject/events.txt). |
| Where are quiz interactions handled? | [IQTester](ChronoSphereProject/src/IQTester.java) |

## Open in NetBeans

1. Clone the repository and open the [ChronoSphereProject](ChronoSphereProject/) folder in NetBeans with JDK 21.
2. Open a Java file in Source view or the paired `.form` in Design view. Keep these files together.
3. See [build configuration](ChronoSphereProject/nbproject/project.properties) and the reproduction note below before running. The original archive is preserved separately.

## Interface tour

![Welcome](docs/welcome.png)

Choose **Start**, enter user details and select a role. A student can open the date calculator, explore historical events or try the IQ test. A traveller can compare times between zones. These screenshots come from the original project report.

| User details | General user |
| --- | --- |
| ![User details](docs/details.png) | ![General user](docs/general.png) |

## Role specific menus

| Student | Teacher |
| --- | --- |
| ![Student](docs/student.png) | ![Teacher](docs/teacher.png) |

| Professional | Traveller |
| --- | --- |
| ![Professional](docs/professional.png) | ![Traveller](docs/traveller.png) |

| Researcher | Date calculator |
| --- | --- |
| ![Researcher](docs/researcher.png) | ![Date calculator](docs/date.png) |

## Tools

| Workdays calculator | Time zone calculator |
| --- | --- |
| ![Workdays calculator](docs/workdays.png) | ![Time zone calculator](docs/timezone.png) |

| Birth year estimation | History finder |
| --- | --- |
| ![Birth year estimation](docs/birthyear.png) | ![History finder](docs/history.png) |

![IQ tester](docs/iq.png)

## Inside the Java project

The Swing forms separate user roles from tools such as `WorkdaysCalculator.java` and `TimeZoneCalculator.java`.

The Start button in `ChronoSphere2.java` calls this handler. The executable statements are shown below.

```java
private void jbtnStartActionPerformed(java.awt.event.ActionEvent evt) {
    new Dashboard();
    this.setVisible(true);
    this.dispose();
}
```

**Reproduction note** — The archive references a Dashboard class that is missing from the supplied source and uses local image paths. The screenshots document the original interface. To reproduce it, restore the missing class and update the image paths before building.
