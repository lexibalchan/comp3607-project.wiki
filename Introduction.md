# Team Information

**Course**: COMP3607 Object-Oriented Programming 2
**Group:** 17

| Team Member | Student ID | Role |
|-------------|------------|------|
| Nicholai Narine | 816010224 | Collection and Telemetry test |
| Lexi Balchan | 816044304 |  Integration and Performance |
| Valmikki Ramnath| 816045504 | Analytics and Reporting |

# Project Roles and Contributions
## Nicholai Narine: 
* Contributed to the sections Collection and Testing in the demo video
* Contributed to Collection classes within the code as well as testing of code
* Contributed to different parts of the wiki (Home Page, Collection, Telemetry and Testing, Validation)
* Edited demo video

## Lexi Balchan:
* Contributed to the section Integration and Performance in the demo video
* Contributed to Integration classes within the code
* Contributed to different parts of the wiki (Introduction, production of JavaDoc comments as well as the generation of JavaDoc API documentation)

## Valmikki Ramnath:
* Contributed to the sections Analytics and Reporting in the demo video
* Contributed to Analytics classes within the code
* Contributed to different parts of the wiki (How to Run page, Setup Page, System Design)

# Scope Objectives

1. Telemetry Data Collection Boundaries

The plugin will record IDE state changes, such as whether projects are opened or closed, class renames and changes within its compiled state, as well as editor history, with close attention to edit frequency and estimated active and idle time. Class creation and deletion will be detected by comparing a package class lists at key points, such as compiles. Each compile start, success and failure will be timestamped, and error counts, messages and line numbers will be noted. Compile intervals will be calculated by subtracting timestamps and held in memory until export. For execution, it will record when and how each run ended, and which class and method were involved. Console output, file navigation, mouse movements and activity outside BlueJ are excluded from the scope of the plugin function.

2. Deliverables and Report Specifications

With respect to deliverables, the plugin will export timestamped telemetry events to JSON with session metadata, including values such as student_id (placeholder), session_start, session_end, session_duration, total_compilations, successful_compilations, failed_compilations, total_runs and an events array of timestamped entries. The PDF report will be a maximum of two pages. It will contain two tables: compile outcomes with success rate and a timeline of class creations. Additionally, two charts will be included, showing the active versus idle time, and compilation error frequency by message. Reports will be generated automatically at session end or through manual export.

3. Technical Integration and Performance

In order to be seamlessly integrated with BlueJ, the plugin will be a Java Maven project built on the BlueJ Extensions API. Telemetry will be buffered through an in-memory list while the user works, so nothing is written to disk during typing. Basic multi-threading will be used: listeners will only hand events to a background worker, and report generation will also run off the GUI thread, keeping BlueJ responsive. One session will be tracked per BlueJ instance. On graceful shutdown, the plugin will save the JSON and PDF. If BlueJ closes unexpectedly, unsaved data may be lost, and the next launch will start a new session.

# Project Purpose
The purpose of this project is to design and develop a BlueJ telemetry plugin that captures and analyzes programming activity within the IDE. The plugin should collect key development events such as project management actions, compilation attempts, class modifications and program executions. It should transform this data into structured JSON exports and concise PDF reports. By providing insights into coding behavior and compilation patterns, the system should support the analysis of programming practices while maintaining BlueJ performance through efficient integration and background processing.