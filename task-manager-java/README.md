# Task Manager CLI — Java

A command-line task management app built in Java. Add, complete, delete, and list tasks — all saved to a local file so your tasks persist between sessions.

Built as part of my software engineering portfolio. This project demonstrates core Java concepts including OOP design, file I/O, collections, streams, and unit testing with JUnit 5.

---

## Features

- Add tasks with a title
- Mark tasks as completed
- Delete tasks by ID
- List all tasks or only pending ones
- Tasks automatically saved to `tasks.txt` (persist after closing)
- Input validation and error handling
- 7 unit tests with JUnit 5

---

## Demo

```
============================
  Java Task Manager CLI
============================

Commands:
  add <title>     - Add a new task
  list            - Show all tasks
  pending         - Show incomplete tasks only
  complete <id>   - Mark a task as done
  delete <id>     - Delete a task
  help            - Show this menu
  exit            - Quit the app

> add Learn Java streams
Task added: [    ] #1 - Learn Java streams

> add Push code to GitHub
Task added: [    ] #2 - Push code to GitHub

> complete 1
Task completed: [DONE] #1 - Learn Java streams

> list

--- Your Tasks ---
[DONE] #1 - Learn Java streams
[    ] #2 - Push code to GitHub
------------------
1/2 completed
```

---

## How to Run

**Requirements:** Java 17+, Maven

```bash
# Clone the repo
git clone https://github.com/phebron28/task-manager-java.git
cd task-manager-java

# Run the app
mvn compile exec:java -Dexec.mainClass="taskmanager.Main"

# Or build a JAR and run it
mvn package
java -jar target/task-manager.jar

# Run tests
mvn test
```

---

## Project Structure

```
task-manager-java/
├── src/
│   ├── main/java/taskmanager/
│   │   ├── Main.java          # Entry point, handles user input
│   │   ├── Task.java          # Task model with file serialization
│   │   └── TaskManager.java   # Core logic: add, complete, delete, list
│   └── test/java/taskmanager/
│       └── TaskManagerTest.java  # 7 unit tests
├── pom.xml                    # Maven build config
└── README.md
```

---

## What I Learned

- Designing classes with single responsibility (Task vs TaskManager vs Main)
- Reading and writing to files with BufferedReader/BufferedWriter
- Using Java Streams for filtering and counting
- Writing unit tests that don't depend on each other (setup/teardown)
- Structuring a Maven project

---

## Author

**phebron28** — [GitHub Profile](https://github.com/phebron28)

Part of my self-taught software engineering portfolio. Building toward a junior developer role.
