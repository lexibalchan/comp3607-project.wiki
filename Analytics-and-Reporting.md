# Purpose 
The analytics and reporting layer processes the telemetry events collected during a BlueJ development session and converts them into meaningful statistics and reports.

Analytics is separated from the collection: collection listeners record what happened during the development session, while the analytics components interpret those events to calculate statistics, estimate activity and prepare information for reporting. 

The reporting component provides two export formats: JSON for structured telemetry data and PDF for a readable summary of the student's development activity.

# What the analytics component measures
| Area  | Calculated Information |
| ------------- | ------------- |
| Session Statistics  | Total number of recorded telemetry events  |
| Compilation  | Total compilation attempts, successes, failures and success rate  |
| Program Execution | Number of completed program runs |
| Class Activity | Number of recorded class creation events |
| Compiler Errors | Frequency of compiler errors grouped by their descriptions |
| Compilation Intervals | Time between consecutive compilation start events |
| Editor Activity | Number of editor changes and estimated active and idle time |

These calculations provide an overview of the student's development process and the change made throughout a session.

# Analytics Boundaries
The analytics component operates using the telemetry events available in the current session. It does not independently monitor student activity or collect additional information from outside BlueJ.

Compilation intervals represent the time between consecutive compilation start events, not the duration of each compilation.

Editor activity is estimated using document-change notifications rather than individual keystrokes. Each edit marks the following 30 seconds as active time. Overlapping activity periods are merged so that the same time is not counted twice. 

Idle time is calculated by subtracting estimated active time from the total session duration. This means idle time represents time outside the estimated editing periods, rather than confirmed inactivity.

# How analytics and reporting work
The analytics and reporting later processes a telemetry session before generating the requested report.

```
TelemetrySession
        |
        v
SessionAnalytics
Calculates session statistics
        |
        v
ActivityAnalytics
Estimates active and idle time
        |
        v
AnalyticsSummary / ActivitySummary
Stores calculated results
        |
        v
ExportService
Selects the reporting strategy
        |
        +-------------------+
        |                   |
        v                   v
JSON Export             PDF Export
Structured data         Readable report
```

# Responsibilities
* SessionAnalytics: Processes telemetry events and calculates session statistics, compiler-error frequencies and compilation intervals.
* AnalyticsSummary: Stores calculated session statistics and provides the compilation success rate.
* ActivityAnalytics: Estimates active and idle development time using editor-change events.
* ExportService: Manages the selected export strategy and delegates report generation.
* JSONExportStrategy: Converts the telemetry session and additional analytical information into a structured JSON report.
* PDFExportStrategy: Generates a two-page PDF summary of the development session.

# Main Analytics Components

**SessionAnalytics**
The SessionAnalytics class processes the events stored in a TelemetrySession to calculate the overall development statistics.

Its **analyse()** method calculates:
* Total recorded events.
* Compilation attempts, including successful and failed attempts.
* Compilation failures.
* Completed program runs.
* Classes Created.

The class also provdes additional methods for examining compilation activity.

The **countErrorsByMessage()** method groups compiler errors by their descriptions and counts how frequently each error occurs. This makes it possible to identify recurring compilation problems.

The **calculateCompileIntervalsSeconds()** method calculates the time between consecutive **COMPILE_STARTED **events. These intervals can help illustrate how frequently a student attempts to compile their project.

# AnalyticsSummary
The **AnalyticsSummary** class stores the statistics calculated by **SessionAnalytics**.

It provides the **getCompilationSuccessRate()** method, which calculates the percentage of successful compilation attempts.

The calculation is:  **Success Rate= (Successful Compilations / Total Compilation Attempts) x 100.**

Successful compilations are calculated by subtracting compilation failures from the total compilation attempts.
If no compilation attempts have been recorded, the method returns 0.0 to avoid division by zero.

# ActivityAnalytics and ActivitySummary
The ActivityAnalytics class estimates the amount of time spent editing during a development session.
It uses a configurable idle threshold, with the report generation currently using 30 seconds.

The process works as follows:
1. Editor-change events are retrieved from the telemetry session.
2. Events are filtered to include those occurring within the session period.
3. Each editor change marks the following 30 seconds as active.
4. Overlapping active periods are merged to prevent duplicate time calculations.
5. Active periods are restricted to the session's end time.
6. Estimated idle time is calculated by subtracting active time from the total session duration.

The resulting **ActivitySummary** stores the number of editor-change events, estimated active time, and estimated idle time.

# Report Generation
The reporting component uses the Strategy pattern to support different export formats.

The **ExportService** maintains an **ExportStrategy** and delegates the export operation to the currently selected strategy. This allows the system to generate different report formats without changing the underlying analytics calculations.

#JSONExportStrategy
The **JSONExportStrategy** class uses the Jackson library to generate a structured JSON report.

The JSON report includes:
* Original telemetry session information.
* Recorded telemetry events.
* Compilation intervals in seconds.
* Editor activity measurements.
* Estimated active and idle time.
* The activity measurement rule and threshold used.

The report uses formatted JSON output and includes date/time information in a readable format.

Unlike the PDF report, the JSON report preserves the more complete telemetry information, making it useful for further processing or examination.

# PDFExportStrategy
The ** PDFExportStrategy** class uses Apache PDFBox to generate a two-page PDF report.

The PDF is divided into two sections: 
### Page 1 - Session Summary
* Overall session statistics.
* Compilation outcomes and success rate.
* Estimated active and idle time.
* A visual representation of activity.
* The five most frequent compiler errors.

### Page 2 - Class and Method Progression
* Class creation and removal activity.
* Method additions and removals.
* A chronological progression timeline.

To maintain a readable two-page layout, the PDF displays a maximum of five compiler-error messages and eighteen class/method progression events. The JSON report retains the more complete event information.

# Worked Example : Compilation Analysis
Consider a development session where a student attempts to compile their project twice.

During the first attempt, a missing semicolon causes the compilation to fail. The student corrects the error and successfully compiles the project on the second attempt.

The relevant telemetry events are:
1. **COMPILE_STARTED** - The first compilation begins.
2. **COMPILE_ERROR** - BlueJ supplies the compiler diagnostic.
3. **COMPILE_FAILURE** - The first compilation fails.
4. **COMPILE_STARTED** - The second compilation begins.
5. **COMPILE_SUCCESS** - The corrected project compiles successfully.

The analytics component calculates:
* Two compilation attempts.
* One compilation failure.
* One successful compilation.
* A compilation success rate of 50%

The **COMPILE_ERROR** event provides additional diagnostic information, but it does not count as another compilation attempt.

# Source Code
The analytics classes are located in:
 
[src/main/java/tt/uwi/analytics](https://github.com/lexibalchan/comp3607-project/tree/main/src/main/java/tt/uwi/analytics)

The telemetry session and event models are located in: 

[src/main/java/tt/uwi/telemetry] (https://github.com/lexibalchan/comp3607-project/tree/main/src/main/java/tt/uwi/telemetry/model)

The export strategies and reporting implementation are located in:

[src/main/java/tt/uwi/export] (https://github.com/lexibalchan/comp3607-project/tree/main/src/main/java/tt/uwi/export)

The export commands are located in:

[src/main/java/tt/uwi/commands] ( https://github.com/lexibalchan/comp3607-project/tree/main/src/main/java/tt/uwi/commands)

