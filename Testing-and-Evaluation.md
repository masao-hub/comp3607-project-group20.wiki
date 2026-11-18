# Testing and Evaluation

## Summary

- **Framework:** JUnit 5, run by Maven Surefire.
- **Result:** 38 tests in 6 test classes, all passing.
- **Coverage:** measured by JaCoCo. `mvn verify` fails if instruction coverage is below 75 percent, and the current build passes this check.

Run everything with `mvn clean verify` (see [How to Run](How-to-Run)).

## 1. Automated tests

Tests are in `src/test/java/com/comp3607/telemetry`. They run without BlueJ, as the handout requires.

| Test class | Tests | What it checks |
|---|---|---|
| `CodingActivityTrackerTest` | 9 | Active versus idle time, the idle threshold, repeated edits, edit frequency, invalid thresholds, time never moving backwards, and that the totals add up |
| `JsonExporterTest` | 6 | Output is valid JSON, session metadata, compilation statistics, event details, the file is written to disk, and the coding activity block is present |
| `LifecycleChangeDetectorTest` | 5 | Class creation and removal are detected between two snapshots, no change, several changes at once, and null inputs are rejected |
| `PdfReportGeneratorTest` | 5 | The PDF file is created, and it contains the student information, compilation statistics and activity statistics. A long timeline spills onto extra pages |
| `ReportAggregatorTest` | 7 | Empty input, compilation counts, success rate, error frequencies, timeline order and filtering, and runtime exception counting |
| `TelemetryTest` | 6 | Event creation, the factory building the right event, the repository storing and filtering events, session management and counting compilation attempts |

### Mapping to the handout's required test areas

| Handout area | Covered by |
|---|---|
| Telemetry parser and event listeners (actions map to internal data models) | `TelemetryTest` (factory and events), `LifecycleChangeDetectorTest`, `CodingActivityTrackerTest` |
| JSON serialiser | `JsonExporterTest` |
| Report data aggregators (active time sums, error ratios, compile success rates) | `ReportAggregatorTest`, `CodingActivityTrackerTest` |
| PDF generation | `PdfReportGeneratorTest` |

### Coverage and exclusions

JaCoCo reports on 15 classes. Four classes are excluded from coverage because they cannot run without a live BlueJ and JavaFX environment:

- `extension/TelemetryExtension`
- `listeners/BlueJEventListener`
- `listeners/EditorActivityMonitor`
- `listeners/LifecycleMonitor`

These classes are checked by running the plugin inside BlueJ, using the scenarios in the next section. The exclusion is configured in `pom.xml` (the JaCoCo plugin `<excludes>` block).

### Latest build result

Running `mvn clean verify` on 18 November 2026 finished with `BUILD SUCCESS` in about 4.6 seconds. All 38 tests passed with no failures, errors or skipped tests. JaCoCo analysed 15 classes and reported "All coverage checks have been met". The build produced the plugin jar `target/bluej-telemetry-plugin-1.0-SNAPSHOT.jar` and a coverage report at `target/site/jacoco/index.html`.

## 2. Manual test scenarios in BlueJ

The plugin's BlueJ-dependent behaviour is checked with three scenarios. Each one produces a JSON file and a PDF report.

| Scenario | What the student does | What we expect to see |
|---|---|---|
| **A. Fully correct** | Creates a class, writes correct code, compiles successfully, runs it | Compilation success events, a program execution event, no errors, high active time |
| **B. Partially correct** | Compiles with errors, fixes some, then runs and hits a runtime exception | Compilation errors with class and line number, a later success, a runtime exception event, an error frequency table |
| **C. Completely incorrect** | Writes code that never compiles | Only compilation errors, no successful compilation, no execution events |

Each scenario also checks that the project and class events are recorded, that idle time grows when the student stops editing, and that the JSON and PDF files can be exported from **Tools > BJTrace** and are written automatically when BlueJ closes.

## 3. Known limitations

- Console output summaries and compiler error codes are not recorded. Compilation errors are grouped by message text.
- Edits are detected by comparing source snapshots every 2 seconds, so very short edits between polls are merged.
- Listener and monitor logic that depends on BlueJ is checked manually rather than with unit tests.