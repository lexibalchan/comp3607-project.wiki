# Collection and Telemetry

## Purpose

The collection layer receives notifications from BlueJ ad 
converts them into timestamped telemetry events. These events
are stored in the current session for later analysis and export.

Collection is separated from analytics and reporting: listeners
record what happened, while other components calculate summaries
and generate JSON and PDF files.

## What the plugin collects

| Area | Recorded Information |
|------|----------------------|
| Compilation | Start, success and failure events, timestamps, and source-file paths |
| Compiler errors | Error messages and line numbers when available |
| Packages | Package opening and closing notifications, with project and package details when available |
| Classes | Detected creation, deletion, renaming, and compiled/error state changes |
| Methods | Detected additions and removals from compiled method inventories |
| Execution | Completed invocations, their outcomes, and class/method names when supplied by BlueJ |
| Editing | Document-change notifications, timestamps, and the associated class |

## Collection Boundaries

The plugin does not collect mouse movements, file navigation
history, console output, or activity outside BlueJ. It does not
store inserted source text or individual keystrokes.

Class and method inventories establish a baseline on their first 
observation. Existing items are not reported as newly created.
Later comparisons detect changes at scanning points.

Method inventory comparisons use compiled method signatures.
They do not identify changes inside a method body.

## How events move through the collection layer

The collection layer uses the Observer pattern to separate
event producers from the component that stores events.

```text
BlueJ notification
        |
        v
Collection listener
Creates a TelemetryEvent
        |
        v
TelemetrySubject.publish(event)
Notifies registered observers
        |
        v
TelemetrySession
Keeps events in memory for analysis and export
```

## Responsiblities

- **Collection listeners:** translate BlueJ notifications into
  telemetry events.
- **TelemetrySubject:** distributes each published event to
  its registered observers.
- **TelemetryCollector:** receives events and adds them to
  the session.
- **TelemetrySession:** stores the recorded events and session
  metadata.

## Registering the collector

During extension startup, the collector is registered with
the subject:

```java
subject = new TelemetrySubject();
TelemetryCollector collector = new TelemetryCollector(session);
subject.addObserver(collector);
```

`addObserver(collector)` connects the collector to the event
source. When a listener publishes an event, the subject passes
it to the registered collector.

This allows listeners to publish events without directly 
managing session storage or generating reports.

### Threading boundary

Observer notifications are delivered synchronously in the 
current implementation. Background report exporting is handled
separately by BackgroundExporter.

## Main collection components

### BlueJCompileListener

Receives compilation notifications and publishes events for
compilation starts, successes, failures, and compiler errors.

Compiler-error events preserve the message, source-file
information and a positive line number when available.

An error diagnostic and failed compilation are separate events.
Therefore, the number of recorded events is not the same as the 
number of compilation attempts.

### BlueJPackageListener

Records package opening and closing notifications. It also
coordinates inventory scans and cleanup when packages close.

Package details identify the associated project when available.

### BlueJClassScanner and ClassInventoryTracker

The scanner reads class inventories from BlueJ. The tracker
compares those inventories with previously observed class names.

The first observation establishes a baseline, Later comparisons
detect class additions and removals.

### BlueJClassListener

Records class-renaming and compiled/error-state notifications.
Rename handling also updates the tracked class inventory.

### BlueJMethodScanner and MethodInventoryTracker

The scanner reads declared methods from compiled classes.
The tracker compares their signatures against earlier observations
to detect additions and removals.

For example, adding divide() and compiling successfully allows
the new method to be detected. Changing only its implementation
does not change its signature and is not reported as a method
addition or removal.

### BlueJExecutionListener

Records completed invocations and their execution outcomes.
An exceptional completion also produces a runtime-exception event.

Class and method information is included when supplied by BlueJ.
A missing method name is preserved as unavailable rather than
guessed.

### BlueJEditorListener and EditorListenerRegistry

The editor listener records document-change notifications.
The registry manages editor-listener registrations and detaches
them during cleanup.

These events provide input for activity estimates. One notification
does not necessarily represent one keystroke.

## Worked example: compilation error and recovery

Consider a session in which a student removes a required
semicolon, compiles, restores it, and compiles again.

The compilation related events are:

1. COMPILE_STARTED - the first compilation begins.
2. COMPILE_ERROR - BlueJ supplies the diagnostic message and 
location information.
3. COMPILE_FAILURE - the first compilation fails.
4. COMPILE_STARTED - compilation begins after the correction.
5. COMPILE_SUCCESS - the corrected code compiles successfully.

Other notifications, such as editing or class state changes,
may appear between these events.

For this example, the analytics layer counts:

- Two completed compilation attempts.
- One failed compilation.
- One successful compilation.
- A compilation success rate of 50%

The COMPILE_ERROR event describes the diagnostic. It does not
count as another compilation attempt.

## Source code

The collection classes are located in:

[src/main/java/tt/uwi/collection](https://github.com/lexibalchan/comp3607-project/tree/main/src/main/java/tt/uwi/collection)

The event and session models are located in:

[src/main/java/tt/uwi/telemetry/model](https://github.com/lexibalchan/comp3607-project/tree/main/src/main/java/tt/uwi/telemetry/model)

Listener registration and extension startup are handled in:

[TelemetryExtension.java](https://github.com/lexibalchan/comp3607-project/blob/main/src/main/java/tt/uwi/TelemetryExtension.java)
