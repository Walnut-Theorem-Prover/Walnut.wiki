##  Build process

Walnut is currently built with the [Gradle](https://gradle.org)
build system, and supports:
- Unit testing via [JUnit](https://junit.org)
  - Unit tests are stored in `src/test/`
  - Integration testing is done via the unit testing process, to show code coverage
  - To rebuild integration test files, uncomment the `@Test` attribute before `createTestCases()` in IntegrationTests.java
- Code coverage reports via [JaCoCo](https://jacoco.org/jacoco)
  - Code coverage is somewhere around 95%.
- Static analysis via [SpotBugs](https://spotbugs.github.io)
  - Disabled by default, since it flags a few issues which fail the build. Uncomment the SpotBugs code in the `build.gradle` file to enable. 

To build Walnut, run `build.sh`. (Note additional comments in the file.)

To test Walnut (unit and integration tests), run `build.sh -t`.

To run Walnut, run `walnut.sh.` (Note additional comments in the file.)

## Generated files

`build.sh` will create a `build/` directory.
There are many files there, but in particular:
- build/libs contains the "thin" and "fat" [JAR](https://en.wikipedia.org/wiki/JAR_(file_format)) files. The fat JAR (Walnut-all.jar) packages up dependent libraries which are necessary for execution.
- build/reports/tests/test/index.html shows output of unit tests.
- build/jacocoHtml/index.html shows code coverage results.
- build/reports/spotbugs/main.html shows SpotBugs output (if enabled).

## Libraries

Walnut uses the following libraries:
- [AutomataLib](https://github.com/LearnLib/automatalib) - DFA/NFA implementation, BA format
- [dk.brics.automaton](https://brics.dk/automaton) - Regex implementation
- [fastutil](https://github.com/vigna/fastutil): memory-efficient collections library for Java
- [OTF](https://github.com/jn1z/OTF) - On-The-Fly determinization algorithms, sometimes useful for (drastically) faster determinization

## IDEs

Gradle is supported by several IDEs including [Eclipse](https://eclipse.org) and [IntelliJ](https://www.jetbrains.com/idea).
In particular, in IntelliJ you can simply open the Gradle file to create a project.

