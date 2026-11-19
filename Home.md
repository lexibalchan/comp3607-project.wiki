# BlueJ Telemetry - Group 17

## Team information

**Course**: COMP3607 Object-Oriented Programming 2
**Group:** 17

| Team Member | Student ID | Role |
|-------------|------------|------|
| Nicholai Narine | 816010224 | Collection and Telemetry test |
| Lexi Balchan | 816044304 |  Integration and Performance |
| Valmikki Ramnath| 816045504 | Analytics and Reporting |

## Project Overview

BlueJ Telemetry is a Java extension that records development
activity within BlueJ and exports session data as JSON and PDF
reports.

The plugin collects compilation events and error details,
class and method changes, completed method invocations and
editor document change notifications.

The JSON preserves detailed events and session metadata.
The PDF summarizes compilation outcomes, estimated active
and idle time, compiler error frequencies and class and 
method progression.

## Documentation

Use the following pages to explore the project:

- [Introduction](https://github.com/lexibalchan/comp3607-project/wiki/Introduction)
- [How to Run Setup](https://github.com/lexibalchan/comp3607-project/wiki/How-to-Run-Setup)
- [Analytics and Reporting](https://github.com/lexibalchan/comp3607-project/wiki/Analytics-and-Reporting)
- [Collection and Telemetry](https://github.com/lexibalchan/comp3607-project/wiki/Collection-and-Telemetry)
- [System Design](https://github.com/lexibalchan/comp3607-project/wiki/System-Design)
- [Generated JavaDoc for API](https://github.com/lexibalchan/comp3607-project/wiki/Generated-JavaDoc-for-API)
- [Testing and Validation](https://github.com/lexibalchan/comp3607-project/wiki/Testing-and-Validation)
- [Demonstration Video](https://github.com/lexibalchan/comp3607-project/wiki/Demonstration-Video)

## Session and activity measurements

One session is tracked per BlueJ instance. Reports can be
exported manually or when BlueJ shuts down normally.

Active and idle time are estimates based on recorded editing
events. They do not measure attention or productivity.
The plugin does not store the source text entered during editing.

## Repository

[View the source code and README](https://github.com/lexibalchan/comp3607-project)

