# How to Run

This page takes you from a fresh clone to a working plugin inside BlueJ.

## 1. Prerequisites

| Tool | Version | Check with |
|---|---|---|
| JDK | 21 or newer | `java -version` and `javac -version` |
| Apache Maven | 3.9 or newer | `mvn -version` |
| BlueJ | 5 or newer (the project is built against 6.0.1) | BlueJ, Help > About |
| Git | any recent version | `git --version` |

`JAVA_HOME` must point to a JDK (not just a JRE), and Maven's `bin` folder must be on your `PATH`.

## 2. Get the code

```
git clone https://github.com/masao-hub/comp3607-project-group20.git
cd comp3607-project-group20
```

You can also use **Code > Download ZIP** on the repository page and unzip it. Open the folder that contains `pom.xml`.

## 3. Add the BlueJ library

The plugin is compiled against classes that ship with BlueJ, and that file is not stored in the repository (it is listed in `.gitignore`).

1. Find `bluej.jar` in your BlueJ installation, in its `lib` folder. On Windows this is usually `C:\Program Files\BlueJ\lib\bluej.jar`.
2. Create a folder named `lib` in the project root, next to `pom.xml`.
3. Copy `bluej.jar` into it, so the path is `lib/bluej.jar`.

## 4. Build and test

```
mvn clean verify
```

This compiles the code, runs the JUnit tests, builds the plugin jar and checks code coverage (minimum 75 percent). You should see `BUILD SUCCESS`.

- Plugin jar: `target/bluej-telemetry-plugin-1.0-SNAPSHOT.jar`
- Coverage report: `target/site/jacoco/index.html`

To run only the tests: `mvn clean test`. To run one test class: `mvn -Dtest=ReportAggregatorTest test`.

## 5. Install the plugin in BlueJ

1. Close BlueJ.
2. Copy `target/bluej-telemetry-plugin-1.0-SNAPSHOT.jar` into an `extensions2` folder:
   - **One project only:** create a folder named `extensions2` inside your BlueJ project folder and put the jar there.
   - **All projects:** put the jar in the `lib/extensions2` folder of your BlueJ installation (this may need administrator rights).
3. Start BlueJ and open **Help > Installed Extensions**. The telemetry plugin should be listed.

If you rebuild the plugin, replace the jar in `extensions2` and restart BlueJ. BlueJ keeps using the old copy otherwise.

## 6. Use the plugin

1. Open or create a project in BlueJ and work as normal: create classes, edit them, compile and run.
2. Open **Tools > BJTrace** and choose **Export JSON** or **Export PDF** at any time.
3. When BlueJ closes, the plugin ends the session and writes a final JSON file and PDF report automatically.

### Where the files go

Files are written to a `telemetry-exports` folder inside BlueJ's user configuration directory. The plugin prints the exact path to BlueJ's console when it starts (look for the line starting `[BlueJ Telemetry] JSON exports:`). Each file name contains a date, a time and a short random suffix, so exports from different sessions do not overwrite one another.

Example JSON file name: `telemetry-20261116-143012-1a2b3c4d.json`. The PDF uses the same name with the `.pdf` extension.

### What is in the output

- **JSON:** `schemaVersion`, `sessionMetadata` (student ID placeholder, start and end time, duration, total compilation attempts), compilation statistics, `codingActivity` (active time, idle time and edit frequency) and the full list of time-stamped `events`.
- **PDF:** session overview, compilation statistics, coding activity, compilation error frequency and an event timeline.

## 7. Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| `mvn` is not recognised | Maven is not installed or not on `PATH`. Install it, then reopen your terminal or editor. |
| Build fails with a missing `bluej.jar` or `org.bluej` | The jar is not in `lib/`. See step 3. |
| `release version 21 not supported` | Your JDK is older than 21. Install JDK 21 or newer. |
| `Coverage checks have not been met` | Test coverage is under 75 percent. Open the JaCoCo report to see which classes are weak. |
| The plugin is not in Help > Installed Extensions | The jar is in the wrong folder, BlueJ was not restarted, or BlueJ's Java is older than 21 (check BlueJ's console for `UnsupportedClassVersionError`). |
| No export files appear | Check the path printed in BlueJ's console, and look in that folder. |