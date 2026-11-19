# Purpose 
This section explains how to configure the development environment, build the BlueJ Telemetry Plugin, install it into BlueJ and use its reporting functionality.

The project uses Java and Maven for development and packing. Once built, the plugin can be installed into BlueJ and use its reporting functionality.

These instructions are written for Windows.

# Software Requirements
The following software and tools are required to build and run the project.

| Software | Version | Purpose |
| ----- | ----- | ---- |
| BlueJ |6.0.1 | IDE in which the telemetry plugin operates |
| JDK | 25 | Java development envinronment |
| Apache Maven | 3.10.0 | Builds the project and manages dependencies |
| Git | Optional | Cloning the project repository |

The project also uses several external libraries:
| Library | Purpose |
| ------- | ------- |
| BlueJ Extensions API | Provides access to BlueJ extension functionality |
| Jackson | JSON report generation |
| Apache PDFBox | PDF report generation |
| JUnit 5 | Automated testing |
| Mockito | Mocking dependencies during tests |
| JaCoCo | Test coverage reporting |

The project uses Maven to manage these dependencies automatically.

Note: The README specifies JDK 25 as the development environment, while the **pom.xml** configures the Java compiler release as 17. These are separate settings: the JDK is the installed development tool, while the compiler release determines the Java language/API compatibility targeted by the build.

# Obtaining the project
The project source code is hosted on GitHub 

Repository: [COMP 3607 Group 17 Project](https://github.com/lexibalchan/comp3607-project.git)

To obtain the project:
1. Open the GitHub repository.
2. Select the green CODE button.
3. Select the Download ZIP, or clone the repository using Git.
4. Extract the downloaded project.
5. Open the extract project folder.

The project folder should contain the pom.xml file, which Maven uses to identify and build the project.

# Checking the Development Environment
Before building the plugin, verify that Java, the Java compiler and Maven are installed correctly.

Open PowerShell or a terminal and execute:
1. java -version
2. javac -version
3. mvn -version

Each command should display the installed version of its respective tool.
If maven cannot be recognized, verify that it has been installed and added to the system PATH.

# Building the Plugin
The project uses Maven to compile the source code, execute automated tests, and package the plugin.

### Installing the BlueJ dependency
Before building the project for the first time on a device, the local BlueJ library must be installed into Maven's local repository.

This is necessary because the BlueJ dependency is configured with provided scope in the project's **pom.xml**.

From the project directory, execute:
_**mvn install:install-file "-Dfile=C:\Program Files\BlueJ\lib\bluej.jar" "-DgroupId=org.bluej" "-DartifactId=bluej" "-Dversion=6.0.1" "-Dpackaging=jar"**_

If BlueJ is installed in antoher location, update the file path to match the location of its bluej.jar file.

This step only needs to be completed once per computer, unless the local Maven installation is removed or the BlueJ dependency chagnes.

### Compiling and Testing
Once the BlueJ dependency has been installed, execute the following command from the directory containing pom.xml: _mvn clean verify_
This command : 
1. Removes previously generated build files.
2. Compiles the project.
3. Executes the automated tests.
4. Packages the plugin. 
5. Generates the JaCoCo test coverage report.

If the build completes successfully, Maven will display a **BUILD SUCCESS** message.

### Generated Files

After a successful build, the following files are available:

| File/Location | Description |
| ------------- | ----------- |
| target/bluej-telemetry-plugin-1.0-SNAPSHOT.jar | Packaged plugin ready for installation |
| target/site/jacoco/index.html | HTML test coverage report |
| target/ | Directory containing generated build files |

The JAR file is the main artifact required to install the extension into BlueJ.

# Installing the plugin in BlueJ

Once the project has been built successfully, the generated JAR must be copied into BlueJ's extension directory.

Before installing or replacing the plugin, close all running BlueJ instances. 

Open PowerShell from the project directory and execute:

_New-Item -ItemType Directory -Force "$env:USERPROFILE\bluej\extensions2" | Out-Null

Copy-Item ".\target\bluej-telemetry-plugin-1.0-SNAPSHOT.jar" "$env:USERPROFILE\bluej\extensions2\" -Force_

These commands:
1. Create the BlueJ extension directory if it does not already exist.
2. Copy the generated plug JAR into the directory.
3, Replace an existing version of the JAR if necessary.

After copying the file, restart BlueJ.

The plugin should load automatically when BlueJ starts, beginning a new telemetry session.

# Using the Plugin
Once installed, the plugin operates in the background while the user works in BlueJ.

To use the plugin: 
1. Start BlueJ.
2. Open an existing BlueJ project or create a new one.
3. Work normally by editing, compiling and executing classes.
4. Allow the plugin to record the supported development events.

### Manually exporting a report
The currecnt telemetry session can be exported without closign BlueJ.\

From the BlueJ menu, select :
Tools --> Export telemetry report\

This triggers a manual export of the current session.

Manual exporting creates a snapshot of the session at the point in time. The live session continues collecting events, so subsequent exports can include events recorded after the previous snapshot,

### Automatic Exporting
When BlueJ is close normally, the plugin requests a final export of the telemetry session.

Report generation is handled by a background worker, so the generated files may take a short time to appear.

# Report Output Location
Generated reports are stored in the following Windows directory: 

_C:\Users\<your-Windows-username>\bluej-telemetry-output_

Each export produces two files: 
* A JSON report containing structured telemetry information.
* A PDF report containing a summary of the development session.

Both reports share the same filename prefix, which includes: 
* A project label.
* The snapshot timestamp.
* A unique identifier.

For sessions containing multiple projects, the project label is **multiple-projects**. If no project has been registered, the label is **no-project**.

# Troubleshooting
The following are common issues that may occur when building or using the plugin.

### Maven cannot find a POM file
**Problem** : The build fails because Maven cannot locate the BlueJ library.

**Solution**: Ensure that the terminal is currently inside the extracted project directory containing **pom.xml**

### Maven cannot resolve the BlueJ dependency
**Problem** : The build fails because Maven cannot locate the BlueJ library.

**Solution**: : Execute the local BlueJ installation command again and verify that the path to **bluej.jar** is correct.

### BlueJ loads an older version of the plugin
**Problem**: Changes made to the source code do not appear after restarting BlueJ.

**Solution**: 
1. Close all BlueJ instances.
2. Rebuild the project usign **mvn clean verify**.
3. Copy the newly generated JAR into the **extensions2** directory.
4. Restart BlueJ.

### Reports do not appear immediately
**Problem**: The JSON and PDF reports are not immediately visible after exporting.

**Solution**: Allow some time for the background export process to complete. Then check the output directory for the generated files.

If the reports still do not appear, inspect the BlueJ debug log using:

_Get-Content "$env:USERPROFILE\bluej\bluej-debuglog.txt" -Tail 80_

Look for the export completion message or errors.

### Reports contain unexpected or missing information 
**Problem**: The generated reports do not contain the expected events.

**Solution** Check the session timestamps and confirm that the relevant activity occurred after the plugin started collecting telemetry. Separate BlueJ instances maintain separate telemetry sessions.

# Important Considerations
There are several implementation details to keep in mind when running the plugin:

* The student ID is currently set to **STUDENT-PLACEHOLDER**.
* Timestamps use the local date and time of the computer.
* Telemetry events are held in memory until exported. 
* Unexpected termination may result in the loss of events that have not yet been exported.
* Graceful shutdown waits up to 30 seconds for queued exports, but completion is not guaranteed if that period expires.
* Manual exports create snapshots without ending the active session.

These considerations are important when testing the plugin and evaluating the generated reports.

Source Code:
The project configuration and build dependencies are defined in:
[pom.xml](https://github.com/lexibalchan/comp3607-project/blob/main/pom.xml)

The main extension entry point is located in: 
[TelemetryExtension.java](https://github.com/lexibalchan/comp3607-project/blob/main/src/main/java/tt/uwi/TelemetryExtension.java)

The report generation and export functionality can be found in:
[src/main/java/tt/uwi/export](https://github.com/lexibalchan/comp3607-project/tree/main/src/main/java/tt/uwi/export)

The project README also contains the original installation and usage instructions:
[README.md](https://github.com/lexibalchan/comp3607-project/blob/main/README.md)


