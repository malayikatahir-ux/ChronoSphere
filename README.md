# ChronoSphere
Java Swing desktop project • Object oriented programming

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

[Download the original NetBeans archive](ChronoSphereProject.zip) and inspect `ChronoSphereProject/src`. The Swing forms separate user roles from tools such as `WorkdaysCalculator.java` and `TimeZoneCalculator.java`.

The Start button in `ChronoSphere2.java` calls this handler. The executable statements are shown below.

```java
private void jbtnStartActionPerformed(java.awt.event.ActionEvent evt) {
    new Dashboard();
    this.setVisible(true);
    this.dispose();
}
```

**Reproduction note** — The archive references a Dashboard class that is missing from the supplied source and uses local image paths. The screenshots document the original interface. To reproduce it, restore the missing class and update the image paths before building.

ChronoSphere is a practical, intelligent system developed entirely in Java using OOP principles. With its GUI and drag-and-drop design, it provides users with a friendly and efficient environment for performing various time-based operations. 
