# Testing and Validation

## Testing approach

The project combines automated tests with manual demonstrations
inside BlueJ.

Automated test check individual components and expected outputs.
Manual demonstrations check the installed plugin's behavior
during actual editing, compilation, execution and report export.

## Automated testing tools

- **JUnit 5:** defines and runs tests, with assertions comparing
  actual results against expected results.
- **Mockito:** provides test doubles for dependencies, including
  BlueJ API objects, so listener behaviour can be tested.
- **JaCoCo:** measures which parts of the application code are
  executed during the automated tests.
- **Maven:** runs the build, tests, and configured verification steps.

## Running the tests

Follow the installation instructions first, including registering
the required BlueJ library in the local Maven repository.

From the project directory containing pom.xml, run:

```text
mvn clean verify
```

Check the test summary for the number of tests, failures, errors,
and skipped tests. A successful verification build ends with
BUILD SUCCESS.

The configured JaCoCo report is generated at:

```text
target/site/jacoco/index/html
```

Open this file in a browser to inspect coverage by package,
class and method.

## What the automated tests cover

The test suite includes checks for:

- Session data, snapshots, and project tracking.
- Event collection and listener behaviour.
- Class and method inventory comparisons.
- Compilation statistics and activity estimates.
- JSON and PDF generation.
- Background exporting and export filenames.
- Export commands.

## Interpreting coverage

Coverage measures code exercised by the automated tests.
It does not prove that all behaviour is correct.

Instruction coverage measures executed bytecode instructions.
Branch coverage measures exercised decision branches.
Line coverage measures source lines executed.

These measurements are reported separately and should not
be treated as interchangeable.