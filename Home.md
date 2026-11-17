BJTrace: BlueJ Telemetry Plugin (Group 20)

Repository: https://github.com/masao-hub/comp3607-project-group20

Wiki contents

| Page | What it covers |
|---|---|
| [Home](Home) | Team, roles, scope and purpose (this page) |
| [API](API) | Package and class reference, with links to the source |
| [Design](Design) | Class diagrams, design patterns and SOLID |
| [How to Run](How-to-Run) | Build, install and use the plugin |
| [Testing and Evaluation](Testing-and-Evaluation) | Test suite, coverage and the demo video |

Team

| Member
| Brandon David
| Masao Romano
| Adil Jokhan

Purpose

Instructors and students using BlueJ in OOP1 have no easy way to see how a student actually works: how often they compile, which errors they hit, and how long they spend coding versus sitting idle. BJTrace is a plugin that runs inside BlueJ. It records what the student does as they work and, at the end of a session or on request, produces:

- a **JSON file** with time-stamped telemetry events and session metadata, and
- a **PDF report** that summarises the session in tables and charts.

Scope

Scope area: BlueJ telemetry data collection, formatting and reporting.

What the plugin does

- **Project and class lifecycle:** records package (project) opened and closing, classes created, renamed and removed, and class state changes.
- **Editor interactions:** polls open editors every 2 seconds and compares source snapshots, so edits are recorded as timestamped bursts of activity rather than individual keystrokes. It derives active time, idle time and edit frequency from these edits (a student is idle after 10 seconds without an edit).
- **Compilation events:** records compilation started, succeeded and failed, with the class, the compiler message and the line number.
- **Execution events:** records program invocations and runtime exceptions.
- **JSON export:** serialises every event plus session metadata (student ID placeholder, start and end time, session duration, total compilation attempts) into one time-stamped file.
- **PDF report:** session overview, compilation statistics, coding activity (active versus idle time), compilation error frequency and an event timeline.
- **Menu and automatic export:** `Tools > BJTrace > Export JSON` and `Export PDF`, and a final export when BlueJ shuts down.

What the plugin does not do

- It does not capture individual keystrokes. BlueJ's extension API does not provide them, so typing activity is inferred from source changes.
- It does not record console output summaries or javac error codes. Compilation errors are grouped by the compiler message text.
- It does not upload data anywhere or provide a dashboard. Output stays in local files.
- The student ID is a fixed placeholder (`STUDENT_001`), as the handout allows.

Technology

Java 21, Maven, BlueJ Extensions API, JavaFX (for the BlueJ menu and timers), Gson (JSON), Apache PDFBox (PDF), JUnit 5 and JaCoCo (testing and coverage).