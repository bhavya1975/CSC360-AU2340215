# Class Review --- 1 October 2026

**Focus areas:** Codebase evaluation, repository standards, testing
practices, and learning from peer reviews

------------------------------------------------------------------------

## Session Overview

The session concentrated on checking the quality of the completed
application beyond its visible features. Attention was given to the
internal code structure, the reliability of communication between
modules, the completeness of project documentation, and the
effectiveness of automated tests.

The class also provided an opportunity to learn from the feedback given
to other teams and use those observations to improve our own
implementation before similar problems appeared.

The discussion covered three major areas:

1.  Faculty inspection of the implementation and its architecture.
2.  Repository checks, including documentation and automated test
    coverage.
3.  Using feedback from other groups to guide further improvements.

------------------------------------------------------------------------

## 1. Faculty Review of the Codebase and Architecture

### Reviewing the implementation

The application was examined with the faculty at code level, rather than
limiting the demonstration to its graphical output. The walkthrough
focused on how the different modules were organized and how the main
algorithms were implemented.

The review considered whether:

-   Responsibilities were divided clearly between modules.
-   Components could operate without unnecessary dependencies on one
    another.
-   The algorithmic steps followed a consistent design.
-   Object-oriented principles were applied appropriately.

### Checking communication between components

The integration between the application's subsystems was also examined.
Particular attention was paid to how information moves between modules,
whether input is validated at suitable boundaries, and whether runtime
errors are handled safely.

### Technical perspective

A detailed code review involves more than observing whether the
application produces the expected result.

-   **Runtime evaluation:** Looks at behavior while the program is
    executing, including responsiveness, memory use, and the handling of
    user interactions.
-   **Structural evaluation:** Examines code organization, complexity,
    naming practices, encapsulation, and the clarity of module
    responsibilities.

A project intended to move beyond a basic prototype should also avoid
unnecessary hardcoded values. Configuration should be used where
appropriate, code should be understandable without excessive
explanation, and unusual execution paths should be handled without
leaving the application in an unstable state.

------------------------------------------------------------------------

## 2. Repository Standards, Documentation, and Automated Tests

### Improving project onboarding

The repository's `README.md` was reviewed to make sure that a new
developer or external evaluator could understand the project and run it
without unnecessary setup difficulties.

The documentation should clearly provide:

-   Required software versions, including the Java runtime and Maven.
-   Instructions for compiling and launching the application.
-   An overview of the directory and package structure.
-   A brief explanation of the main architectural components.

A well-organized README reduces the need for someone to inspect the
source code just to understand how the project is arranged.

### Reviewing automated test coverage

The contents of the `test/` directory were considered to assess whether
the important application behaviors were being checked automatically.

The review emphasized testing the core logic independently, especially
operations involving:

-   Tree balancing.
-   Inserting nodes.
-   Calculating node positions and layout coordinates.

These checks help confirm that the underlying algorithms behave
correctly without depending on the graphical interface.

### Technical perspective

**Testing boundary conditions**

A tree visualizer should be tested with more than ordinary input. Useful
cases include:

-   Adding a node to an initially empty tree.
-   Attempting to insert a duplicate key.
-   Creating a highly skewed or degenerate tree.
-   Calculating node positions for trees with different depths.

The mathematical and data-structure logic should be testable without
starting the JavaFX application thread. This keeps unit tests focused
and avoids introducing unnecessary UI dependencies.

**Preparing tests for continuous integration**

Keeping tests in a standard location such as `src/test/java` allows
Maven and other build systems to discover and execute them consistently.

For example:

``` bash
# Execute the automated test suite
mvn test
```

Running tests as part of the normal build process helps detect
regressions early, before changes are packaged or delivered.

------------------------------------------------------------------------

## 3. Improving the Project Through Peer Feedback

### Learning from other teams

During the lab session, the evaluations and technical discussions
involving other groups were also observed. Their feedback provided
useful examples of common implementation problems, interface weaknesses,
and missing documentation.

Rather than treating these comments as relevant only to the teams being
evaluated, we considered how the same issues could affect our own
application.

### Applying lessons before problems arise

The observations were used as a reference for reviewing our codebase and
identifying areas that could be strengthened in advance. This proactive
approach helps reduce the number of problems discovered during a later
evaluation.

### Technical perspective

**Recognizing common design problems**

Feedback on other projects can reveal recurring software design
mistakes, including:

-   **God classes:** Classes that take on too many unrelated
    responsibilities.
-   **Tight coupling:** Data models depending directly on canvas or
    rendering components.
-   **Insufficient error handling:** Missing safeguards for unusual
    input or window-resizing conditions.

Identifying these patterns early makes it easier to prevent similar
weaknesses in our own implementation.

**Continuous improvement through review**

In collaborative software development, code reviews and discussions
about other implementations are useful learning opportunities. Applying
those lessons to related work encourages defensive programming and
improves the overall quality of the team's codebase.

------------------------------------------------------------------------

## 4. Session Outcomes

  -----------------------------------------------------------------------
Review area                         Main focus
  ----------------------------------- -----------------------------------
Faculty code inspection             Examined implementation details,
modularity, and object-oriented
design

Component integration               Checked validation boundaries and
runtime error handling

Documentation                       Reviewed setup requirements, build
instructions, and package
organization

Automated testing                   Considered coverage of tree
operations and layout calculations

Boundary testing                    Included empty trees, duplicate
keys, skewed structures, and
varying depths

Peer feedback                       Observed issues identified in other
teams' projects

Proactive refinement                Used those observations to identify
possible improvements in our own
code
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 5. Key Takeaways

1.  **Review the implementation, not just the output:** A working
    interface does not automatically mean the underlying architecture is
    well designed.
2.  **Keep modules independent:** Clear responsibilities and limited
    coupling make the application easier to modify and maintain.
3.  **Handle errors at system boundaries:** Validate incoming data and
    ensure that unexpected runtime conditions do not cause uncontrolled
    failures.
4.  **Make the repository easy to use:** The README should explain
    dependencies, setup steps, execution commands, and the project
    structure.
5.  **Test unusual inputs:** Empty structures, duplicate values, highly
    skewed trees, and different layout depths are important test cases.
6.  **Integrate testing into the build process:** Standard test
    organization and commands such as `mvn test` help identify
    regressions early.
7.  **Learn from feedback beyond your own team:** Observing other
    groups' reviews can expose design weaknesses that may otherwise go
    unnoticed.
8.  **Improve the codebase proactively:** Addressing likely issues
    before they are raised makes the project more robust and easier to
    evaluate.

------------------------------------------------------------------------

*Class reflection --- 1 October 2026*
