# Purpose 
The system design describes the architecture of the BlueJ Telemetry Plugin and explains how its components interact to collect, process, analyse and export telemetry information.

The application is organised into separate packages, with each package responsible for a particular part of the system. This separation helps prevent individual classes from becoming responsible for unrelated operations.

The project uses three main design patterns:
* Observer Pattern: Separates telemetry event producers from the components responsible for receiving and storing events.
* Strategy Pattern: Allows different report formats to be generated using interchangeable export strategies.
* Command Pattern: Encapsulates report export operations into individual command objects.

# System Architecture
The project is organized into the following main packages:

| Package | Responsibility |
| ------- | -------------- |
| tt.uwi | Contains the main extension entry point and BlueJ menu integration. |
| tt.uwi.collection | Receives BlueJ notifications and converts them into telemetry events. |
| tt.uwi.telemetry.model | Contains the telemetry event and session data models. |
| tt.uwi.analytics | Processes collected events and calculates session statistics. |
| tt.uwi.export | Handles report generation and export strategies. |
| tt.uwi.commands | Encapsulates JSON and PDF export operations |

Each package has a defined responsibility, allowing components to interact without combining all functionality into a single class. 

# Design Patterns

### Observer Pattern

The Observer pattern is implemented in the collection layer to separate the components that produce telemetry events from those that receive and store them.

The implementation consists of three main components:
* TelemetrySubject: Maintains a list of registered observers and distributes published telemetry events.
* TelemetryObserver: Defines the **onTelemetryEvent()** operation that observers must implement.
* TelemetryCollector: Implements **TelemetryObserver** and adds received events to the current **TelemetrySession**.
When a collection listener publishes an event using **TelemetrySubject.publish()**, the subject forwards it to its registered observers.

Why this pattern was used:
* Collection listeners do not need to manage session storage directly.
* Additional observers can be registered without changing the event-producing classes.
* Event distribution is centralized within **TelemetrySubject**.
* Event collection and session storage remain separate responsibilities.

#### Annotated implementation

In TelemetrySubject:

```java
public void publish(TelemetryEvent event) {
    for (TelemetryObserver observer : observers) {
        observer.onTelemetryEvent(event);
    }
}
```

- The loop visits each registered observer.
- Calling `onTelemetryEvent(event)` delivers the event through
  the TelemetryObserver interface.
- The subject does not need to know how each observer handles
  the event.
- These calls are synchronous; this method does not create a
  background task.

In TelemetryCollector:

```java
@Override
public void onTelemetryEvent(TelemetryEvent event) {
    session.addEvent(event);
}
```

TelemetryCollector is the concrete observer. It receives the event
and stores it in the session. This keeps event distribution in
TelemetrySubject separate from event storage in TelemetryCollector.

This supports the Single Responsibility Principle and allows
additional observers to be registered without changing the
event-producing listeners.

### Strategy Pattern

The Strategy pattern is implemented in the export layer to support different report formats.

The implementation consists of:
* ExportStrategy: Defines the common **export()** operation.
* JsonExportStrategy: Implements JSON report generation.
* PdfExportStrategy: Implements PDF report generation.
* ExportService: Maintains the selected strategy and delegates the export operation to it.

Both concrete strategies implement the **ExportStrategy** interface.

The **ExportService** can change its selected strategy using **setStrategy()**. This allows the application to select the appropriate report format without changing the export service itself.

Why this pattern was used:
* Different export formats share a common interface.
* Additional export formats can be introduced without rewriting the existing export service.
* Report-generation logic remains separated by format.
* Strategies can be changed at runtime.

#### Annotated implementation

In ExportService:

```java
private ExportStrategy strategy;

public void setStrategy(ExportStrategy strategy) {
    this.strategy = strategy;
}

public void export(TelemetrySession session, Path outputFile)
        throws IOException {

    strategy.export(session, outputFile);
}
```

- The field uses the ExportStrategy interface rather than a
  particular report implementation.
- `setStrategy()` changes the selected export behaviour.
- `export()` delegates the work to that selected strategy.
- JsonExportStrategy and PdfExportStrategy supply the
  format-specific behaviour.

This supports Dependency Inversion because ExportService depends
on an abstraction. It also supports Open/Closed: another strategy
can be implemented without changing ExportService. The calling
code must still select or configure the new strategy.

### Command Pattern

The Command pattern is implemented in the commands package to encapsulate report export operations into individual objects.

The implementation consists of:
* ExportCommand: Defines the **execute()** operation.
* JsonExportCommand: Encapsulates the JSON export operation.
* PdfExportCommand: Encapsulates the PDF export operation.
* CommandInvoker: Executes a supplied command through its **run()** method.

Each concrete command stores the required **ExportService**, **TelemetrySession**, and output file path.

When executed, the command selects its corresponding export strategy and requests the export service to generate the report.

The **BackgroundExporter** uses the **CommandInvoker** to execute the JSON and PDF export commands through its background worker.

Why this pattern was used:
* Export operations are represented as independent objects.
* The invoker does not need to know how each export is implemented.
* Additional export commands can be introduced without changing the invoker.
* Export execution is separated from the component that initiates the request.

#### Annotated implementation

In JsonExportCommand:

```java
@Override
public void execute() throws IOException {

    exportService.setStrategy(new JsonExportStrategy());

    exportService.export(session, outputFile);
}
```

The command stores its ExportService, session, and output path
through its constructor. Its `execute()` method selects JSON
export behaviour and asks the service to perform the export.

PdfExportCommand follows the same structure but selects
PdfExportStrategy.

In CommandInvoker:

```java
public void run(ExportCommand command) throws IOException {
    command.execute();
}
```

The invoker depends on the ExportCommand interface. It can execute
either concrete command without knowing its report format.

BackgroundExporter creates and runs the commands inside its
worker task. The Command pattern encapsulates the export request;
the executor in BackgroundExporter provides the background
execution. CommandInvoker itself does not create a thread.

# Class Diagram
Below you can open the PDF file containing the class diagram in order to zoom into the diagram since the text is small.

[Class Diagram.pdf](https://github.com/user-attachments/files/35070511/uml-class-diagram.pdf)


# SOLID Principles
The project also demonstrates the SOLID principles of object-oriented design.

| Principle | Application in the Project |
| --------- | -------------------------- |
| Single Responsibility Principle (SRP) | Classes have focused responsibilities. For example, **SessionAnalytics** calculates statistics while **JsonExportStrategy** handles JSON generation. |
| Open/Closed Principle (OCP) | New export formats can be added by implementing **ExportStrategy** without modifying the existing **ExportService.** |
| Liskov Substitution Principle (LSP) | Both concrete export strategies can be used wherever an **ExportStrategy** is expected. |
| Interface Segregation Principle (ISP) | Interfaces such as **TelemetryObserver**, **ExportStrategy** and **ExportCommand** define focused operations. |
| Dependency Inversion Principle (DIP) | **ExportService** depends on the **ExportStrategy** abstraction rather than a specific export implementation. |

These principles help make the system easier to maintain, test and extend.

# Design Considerations 

### Separation of concerns
Collection, analytics, reporting and command execution are handled by separate packages. This prevents individual classes from becoming responsible for unrelated functionality.

### Extensibility
The Strategy and Command patterns allow additional export formats and operations to be introduced without significantly changing existing components.

### Background processing
Report generation is delegated to BackgroundExporter, which uses a single-thread executor to process queued export requests separately from the main BlueJ interaction.

### Session snapshots
The TelemetrySession.snapshot() method creates a separate copy of the current session, including its recorded events and project information.

This allows manual exports to take place while the original telemetry session remains active.

# Source code
The main extension entry point is located in:

[TelemetryExtension.java](https://github.com/lexibalchan/comp3607-project/blob/main/src/main/java/tt/uwi/TelemetryExtension.java?utm_source=chatgpt.com)

The Observer pattern implementation is located in:

[src/main/java/tt/uwi/collection](https://github.com/lexibalchan/comp3607-project/tree/main/src/main/java/tt/uwi/collection?utm_source=chatgpt.com)

The telemetry models are located in:

[src/main/java/tt/uwi/telemetry/model](https://github.com/lexibalchan/comp3607-project/tree/main/src/main/java/tt/uwi/telemetry/model?utm_source=chatgpt.com)

The analytics implementation is located in:

[src/main/java/tt/uwi/analytics](https://github.com/lexibalchan/comp3607-project/tree/main/src/main/java/tt/uwi/analytics?utm_source=chatgpt.com)

The Strategy pattern implementation is located in:

[src/main/java/tt/uwi/export](https://github.com/lexibalchan/comp3607-project/tree/main/src/main/java/tt/uwi/export?utm_source=chatgpt.com)

The Command pattern implementation is located in:

[src/main/java/tt/uwi/commands](https://github.com/lexibalchan/comp3607-project/tree/main/src/main/java/tt/uwi/commands?utm_source=chatgpt.com)