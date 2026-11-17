# Design

All code is under `src/main/java/com/comp3607/telemetry`. Links on this page point to the source on GitHub.

Base URL used below: `https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/`

## 1. Architecture overview

BJTrace has four layers:

1. **Collection:** `BlueJEventListener`, `EditorActivityMonitor` and `LifecycleMonitor` watch BlueJ and create events.
2. **Model and storage:** `TelemetryEvent`, `TelemetryEventFactory`, `TelemetryRepository` and `SessionManager`.
3. **Analytics:** `ReportAggregator`, `CodingActivityTracker` and `LifecycleChangeDetector` turn raw events into numbers.
4. **Output:** the `ExportStrategy` implementations produce the JSON file and the PDF report.

`TelemetryExtension` is the entry point. BlueJ loads it, and it creates and connects everything else.

### Overall class diagram

```mermaid
classDiagram
    class TelemetryExtension {
        -ExportStrategy jsonStrategy
        -ExportStrategy pdfStrategy
        +startup(BlueJ)
        +terminate()
    }
    class BlueJEventListener
    class EditorActivityMonitor
    class LifecycleMonitor
    class TelemetryEventFactory {
        +createEvent(type, description, details) TelemetryEvent
        +createCompilationErrorEvent(className, message, line) TelemetryEvent
    }
    class TelemetryEvent {
        -String eventType
        -LocalDateTime timestamp
        -String description
        -Map details
    }
    class TelemetryRepository {
        +addEvent(event)
        +getEvents() List
        +getEventsByType(type) List
    }
    class SessionManager {
        +startSession()
        +endSession()
        +getSessionDurationSeconds() long
        +getTotalCompilationAttempts() int
    }
    class CodingActivityTracker {
        +recordEdit(nowMillis)
        +snapshot(nowMillis) ActivitySummary
    }
    class LifecycleChangeDetector {
        +compare(previous, current) Changes
    }
    class ReportAggregator {
        +aggregate(events) ReportData
    }
    class ExportStrategy {
        <<interface>>
        +export(session, repository, tracker, outputFile) Path
    }
    class JsonExportStrategy
    class PdfExportStrategy
    class JsonExporter
    class PdfReportGenerator

    TelemetryExtension --> BlueJEventListener : registers
    TelemetryExtension --> EditorActivityMonitor : starts
    TelemetryExtension --> LifecycleMonitor : starts
    TelemetryExtension --> ExportStrategy : uses
    BlueJEventListener --> TelemetryEventFactory : creates events with
    EditorActivityMonitor --> TelemetryEventFactory
    LifecycleMonitor --> TelemetryEventFactory
    EditorActivityMonitor --> CodingActivityTracker : records edits
    LifecycleMonitor --> LifecycleChangeDetector : compares snapshots
    TelemetryEventFactory ..> TelemetryEvent : creates
    BlueJEventListener --> TelemetryRepository : stores events
    EditorActivityMonitor --> TelemetryRepository
    LifecycleMonitor --> TelemetryRepository
    TelemetryRepository o-- TelemetryEvent
    ExportStrategy <|.. JsonExportStrategy
    ExportStrategy <|.. PdfExportStrategy
    JsonExportStrategy --> JsonExporter : delegates to
    PdfExportStrategy --> PdfReportGenerator : delegates to
    PdfReportGenerator --> ReportAggregator : uses
    JsonExporter --> SessionManager
    JsonExporter --> TelemetryRepository
    JsonExporter --> CodingActivityTracker
```

### Event flow

```mermaid
sequenceDiagram
    participant S as Student in BlueJ
    participant L as BlueJEventListener
    participant F as TelemetryEventFactory
    participant R as TelemetryRepository
    participant X as ExportStrategy
    S->>L: compiles a class (CompileEvent)
    L->>F: createCompilationErrorEvent(class, message, line)
    F-->>L: TelemetryEvent (time-stamped)
    L->>R: addEvent(event)
    S->>X: Tools > BJTrace > Export JSON
    X->>R: getEvents()
    X-->>S: JSON file written
```

## 2. Design patterns

The solution uses three non-Singleton patterns (Observer, Strategy and Factory Method style creation), supported by a Repository.

### 2.1 Observer


**Where:** [`BlueJEventListener`](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/listeners/BlueJEventListener.java), registered in [`TelemetryExtension`](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/extension/TelemetryExtension.java).

BlueJ is the subject. It publishes events when a project opens, a class changes, a compile finishes or a program is invoked. `BlueJEventListener` is the observer: it implements BlueJ's listener interfaces and reacts to each notification.

```java
// BlueJEventListener.java
public class BlueJEventListener implements
        PackageListener,
        ClassListener,
        CompileListener,
        InvocationFinishedListener {
```

```java
// TelemetryExtension.java: the observer subscribes to the subject
bluej.addPackageListener(listener);
bluej.addClassListener(listener);
bluej.addCompileListener(listener);
```

`terminate()` unsubscribes with the matching `remove...Listener` calls.

**Benefit:** the plugin never has to poll BlueJ for compile results or class changes, and it does not change BlueJ's own code. Collecting a new kind of event means adding one more listener method, and the other collection code does not change.

The editor and lifecycle monitors work differently. BlueJ's API has no editor event, so [`EditorActivityMonitor`](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/listeners/EditorActivityMonitor.java) and [`LifecycleMonitor`](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/listeners/LifecycleMonitor.java) poll on timers (every 2 seconds and every 5 seconds) and compare snapshots.

### 2.2 Strategy


**Where:** [`ExportStrategy`](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/exporters/ExportStrategy.java), [`JsonExportStrategy`](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/exporters/JsonExportStrategy.java) and [`PdfExportStrategy`](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/exporters/PdfExportStrategy.java).

`ExportStrategy` defines one operation, `export`. Each implementation produces a different output from the same session data.

```java
// ExportStrategy.java
public interface ExportStrategy {
    Path export(
            SessionManager session,
            TelemetryRepository repository,
            CodingActivityTracker tracker,
            Path outputFile
    ) throws IOException;
}
```

```java
// TelemetryExtension.java: the context holds the strategies behind the interface type
private ExportStrategy jsonStrategy;
private ExportStrategy pdfStrategy;
...
jsonStrategy = new JsonExportStrategy(jsonExporter);
pdfStrategy = new PdfExportStrategy(pdfReportGenerator);
```

**Benefit:** the menu code calls `jsonStrategy.export(...)` or `pdfStrategy.export(...)` without knowing how the file is built. A new format (for example CSV) needs a new class that implements `ExportStrategy` and one line in `TelemetryExtension`. The existing exporters do not change.

### 2.3 Factory


**Where:** [`TelemetryEventFactory`](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/factory/TelemetryEventFactory.java).

All collectors create events through the factory instead of calling `new TelemetryEvent(...)` themselves. The factory sets the timestamp, fixes the event type name and validates input.

```java
// TelemetryEventFactory.java
public TelemetryEvent createCompilationErrorEvent(
        String className,
        String errorMessage,
        int lineNumber) {

    Objects.requireNonNull(className);
    Objects.requireNonNull(errorMessage);

    if (lineNumber < 0) {
        throw new IllegalArgumentException(
                "Line number cannot be negative");
    }

    return createEvent(
            "COMPILATION_ERROR",
            "Compilation failed for " + className,
            Map.of(
                    "className", className,
                    "errorMessage", errorMessage,
                    "lineNumber", String.valueOf(lineNumber)
            )
    );
}
```

**Benefit:** every event has a consistent shape and a timestamp from one place. Invalid data is rejected at creation time, and the listeners and monitors stay short.

### 2.4 Repository (supporting pattern)


[`TelemetryRepository`](https://github.com/masao-hub/comp3607-project-group20/blob/main/src/main/java/com/comp3607/telemetry/repository/TelemetryRepository.java) is the single place where events are stored (`addEvent`, `getEvents`, `getEventsByType`, `clearEvents`). Its methods are `synchronized` because BlueJ listeners and JavaFX timers add events from different threads. Exporters read from it and never touch the collectors.

## 3. SOLID

**Single responsibility.** Each class has one job. `TelemetryEvent` holds data, `TelemetryEventFactory` creates it, `TelemetryRepository` stores it, `SessionManager` tracks session timing, `ReportAggregator` computes statistics, and the exporters format output. Two classes do more than they should: `PdfReportGenerator` (about 590 lines) handles both layout and chart drawing, and `TelemetryExtension` wires the plugin, builds the menu and runs the exports. Splitting those is the main improvement we would make.

**Open/closed.** Adding an output format means adding an `ExportStrategy` implementation, and new event kinds can be created through `createEvent` without editing existing classes. This is not fully open: `ReportAggregator` identifies events by string type names, so a new event type that should appear in the report needs an edit there.

**Liskov substitution.** `JsonExportStrategy` and `PdfExportStrategy` can be used wherever an `ExportStrategy` is expected. Both return the path they wrote and throw `IOException` on failure, as the interface states.

**Interface segregation.** `ExportStrategy` has a single method. `BlueJEventListener` implements four BlueJ interfaces, but those interfaces are defined by BlueJ's API, and each one is small.

**Dependency inversion.** `TelemetryExtension` depends on the `ExportStrategy` abstraction for exporting. The exporters themselves still depend on concrete classes (`SessionManager`, `TelemetryRepository`, `CodingActivityTracker`). Introducing interfaces for those would make the exporters easier to test in isolation.

## 4. Threading and data flow

- BlueJ calls the listener methods on its own threads. Events go straight into the synchronized `TelemetryRepository`.
- The editor and lifecycle monitors run on JavaFX `Timeline` timers.
- `CodingActivityTracker` is also synchronized, so the timers and the exporters can read it safely.
- Exports happen when the user chooses `Tools > BJTrace > Export JSON` or `Export PDF`, and automatically in `terminate()` when BlueJ shuts down.