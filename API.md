# API Reference

Source root: `src/main/java/com/comp3607/telemetry`. Each class name links to its source on GitHub.

Base URL: `https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/`

## Packages

| Package | Responsibility |
|---|---|
| `extension` | Plugin entry point loaded by BlueJ |
| `listeners` | Collect events from BlueJ and from polling the editors |
| `events` | The telemetry event data model |
| `factory` | Creates events |
| `repository` | Stores events during a session |
| `session` | Session identity, timing and compile attempt counts |
| `nalytics` | Analytics: activity tracking, change detection, report statistics |
| `exporters` | Export strategies and the JSON serialiser |
| `reports` | PDF report generation |

## extension

### [TelemetryExtension](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/extension/TelemetryExtension.java)
**Author:** TODO

Entry point. Extends BlueJ's `Extension` class (manifest `Main-Class`).

| Method | Description |
|---|---|
| `startup(BlueJ bluej)` | Creates the repository, session, tracker, factory and export strategies, registers the BlueJ listeners, starts the editor and lifecycle monitors and adds the **Tools > BJTrace** menu |
| `terminate()` | Stops the monitors, unregisters the listeners, ends the session and writes a final JSON file and PDF report |
| `isCompatible()`, `getName()`, `getVersion()`, `getDescription()` | Standard BlueJ extension metadata |

## listeners

### [BlueJEventListener](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/listeners/BlueJEventListener.java)
**Author:** TODO

Implements `PackageListener`, `ClassListener`, `CompileListener` and `InvocationFinishedListener`. Each callback builds an event with the factory and stores it in the repository.

| Method | Records |
|---|---|
| `packageOpened`, `packageClosing` | Project opened and closing |
| `classStateChanged`, `classNameChanged`, `classRemoved` | Class changes, renames and removals |
| `compileStarted`, `compileSucceeded`, `compileFailed` | Compilation lifecycle (success and failure update the compile attempt count) |
| `compileError`, `compileWarning` | Compiler message, class and line number |
| `invocationFinished` | A program or method run finishing, including runtime exceptions |

### [EditorActivityMonitor](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/listeners/EditorActivityMonitor.java)
**Author:** TODO

Polls open editors every 2 seconds, compares source snapshots, records editor change events and feeds `CodingActivityTracker`. `start()` begins polling and `stop()` ends it.

### [LifecycleMonitor](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/listeners/LifecycleMonitor.java)
**Author:** TODO

Polls the open projects every 5 seconds and uses `LifecycleChangeDetector` to find classes that were created or removed. `start()` and `stop()` control it.

## events

### [TelemetryEvent](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/events/TelemetryEvent.java)
**Author:** TODO

Immutable record of one thing that happened: `getEventType()`, `getTimestamp()`, `getDescription()` and `getDetails()` (a map of extra fields such as `className` or `lineNumber`).

## factory

### [TelemetryEventFactory](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/factory/TelemetryEventFactory.java)
**Author:** TODO

| Method | Description |
|---|---|
| `createEvent(type, description, details)` | General event with the current timestamp |
| `createClassCreatedEvent(className)` | `CLASS_CREATED` |
| `createCompilationSuccessEvent(className)` | `COMPILATION_SUCCESS` |
| `createCompilationErrorEvent(className, errorMessage, lineNumber)` | `COMPILATION_ERROR`; rejects null values and negative line numbers |
| `createExecutionEvent(className)` | `PROGRAM_EXECUTED` |

## repository

### [TelemetryRepository](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/repository/TelemetryRepository.java)
**Author:** TODO

Thread-safe event store: `addEvent`, `getEvents`, `getEventCount`, `getEventsByType` and `clearEvents`.

## session

### [SessionManager](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/session/SessionManager.java)
**Author:** TODO

Created with a student ID and a repository. `startSession()` and `endSession()` mark the session boundaries, `getSessionDurationSeconds()` returns its length, `getTotalCompilationAttempts()` counts compile attempts, and `getStudentId()`, `getStartTime()`, `getEndTime()` and `isActive()` expose its state.

## nalytics

### [CodingActivityTracker](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/nalytics/CodingActivityTracker.java)
**Author:** TODO

Created with a start time and an idle threshold in milliseconds (the threshold must be positive). `recordEdit(nowMillis)` registers an edit and `snapshot(nowMillis)` returns an `ActivitySummary` record with active seconds, idle seconds, observed seconds, detected edits, edits per minute, average edit interval and the idle threshold.

### [LifecycleChangeDetector](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/nalytics/LifecycleChangeDetector.java)
**Author:** TODO

`compare(previous, current)` takes two sets of names and returns a `Changes` record with the names that were `added` and `removed`.

### [ReportAggregator](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/nalytics/ReportAggregator.java)
**Author:** TODO

`aggregate(events)` returns a `ReportData` record: compilation attempts, successful and failed compilations, success rate, error frequencies (by message), the timeline and the runtime exception count.

## exporters

### [ExportStrategy](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/exporters/ExportStrategy.java)
**Author:** TODO

Interface with one method, `Path export(SessionManager, TelemetryRepository, CodingActivityTracker, Path outputFile)`.

### [JsonExportStrategy](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/exporters/JsonExportStrategy.java) and [PdfExportStrategy](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/exporters/PdfExportStrategy.java)
**Author:** TODO

Implementations of `ExportStrategy` that delegate to `JsonExporter` and `PdfReportGenerator`.

### [JsonExporter](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/exporters/JsonExporter.java)
**Author:** TODO

Serialises the session using Gson. `toJson(...)` returns the JSON text and `export(...)` writes it to a file. The document has `schemaVersion`, `sessionMetadata`, `codingActivity` and `events`.

## reports

### [PdfReportGenerator](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/reports/PdfReportGenerator.java)
**Author:** TODO

`generate(...)` builds the PDF with Apache PDFBox and returns the file path. Sections: session overview, compilation statistics, coding activity, compilation errors and event timeline. Long timelines continue onto extra pages. It uses `ReportAggregator` for its numbers.

## Event types

`CLASS_CREATED`, `CLASS_RENAMED`, `CLASS_REMOVED`, `CLASS_STATE_CHANGED`, `PACKAGE_OPENED`, `PACKAGE_CLOSING`, `COMPILATION_STARTED`, `COMPILATION_SUCCESS`, `COMPILATION_ERROR`, `COMPILATION_WARNING`, `INVOCATION_FINISHED`, `PROGRAM_EXECUTED`, `RUNTIME_EXCEPTION_DETECTED`, `EDITOR_CHANGE_DETECTED`, `SOURCE_SNAPSHOT`, `METHOD_OBSERVED`.