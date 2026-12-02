# GAH Facilities System

A Java application for managing facilities maintenance tasks. Residents report problems with their rooms, and staff assign and complete them. Email notifications are sent when tasks change.

## Features

- **Residents:** log in, report a task, view or recant their tasks, view notifications, change password
- **Staff:** view tasks sorted by name, room or priority, assign and complete tasks, create resident accounts
- Email notifications (task created, assigned, completed, recanted)
- Data saved automatically between runs

## How to run

**1. Get the code from GitHub:**

```bash
git clone https://github.com/AntonetteRobinson/GAHsystem.git
cd GAHsystem
```

**2. Requirements:** Java 10 or newer, plus the `javax.mail` and `javax.activation` jars in a `lib` folder.

**3. Run it.**

**Default login:** username `admin`, password `admin` (staff). Change it after first use.

## Technical skills

- **Java:** object-oriented design (inheritance, encapsulation, polymorphism)
- **Data structures:** collections, comparators and lambdas for sorting and searching
- **Persistence:** file storage with Java serialization
- **Email:** JavaMail with Gmail SMTP
- **Date and time:** `java.time` for task time tracking
- **Tools:** IntelliJ IDEA, Git and GitHub
