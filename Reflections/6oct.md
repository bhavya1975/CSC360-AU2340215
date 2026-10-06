# Class Reflection --- 6 October 2026

**Session focus:** Milestone presentation, interactive tree
visualization, and architectural review

------------------------------------------------------------------------

## Session Overview

This session marked an important project checkpoint. The focus was on
presenting a working software system, demonstrating the behavior of the
interactive tree visualizer, and learning from the different
implementation approaches used by other teams.

The discussion covered three main areas:

1.  Presenting the completed mid-semester milestone and demonstrating a
    usable software deliverable.
2.  Showing the tree visualizer's operations, rendering process, and
    layout behavior.
3.  Comparing software architectures and gathering insights from faculty
    and peer evaluations.

------------------------------------------------------------------------

## 1. Mid-Semester Presentation and Software Delivery

### Completing the milestone

The mid-semester presentation brought together the work completed during
the earlier planning, implementation, and testing stages.

The expectation was to demonstrate a functioning application to faculty
members and classmates. The evaluation focused on the actual software
rather than static interface designs, unfinished code, or partial
demonstrations.

### Checking delivery readiness

The presentation also emphasized whether the application could run
reliably from beginning to end. This involved checking that the build
process, development environment, configuration, and packaging were all
working together to produce a stable deliverable.

### Engineering perspective

**Milestone demonstrations and Agile releases**

An academic milestone presentation has similarities to an Agile sprint
review or a product release demonstration. In both situations, the team
presents working functionality and shows how it satisfies the
requirements and acceptance conditions established earlier.

**Reliability during live execution**

A live demonstration can expose problems that may not appear during
ordinary development. The application therefore needs appropriate
safeguards, including input validation, null checks, and listeners for
layout or boundary changes. These measures help prevent unexpected
failures when the system is tested with unfamiliar inputs.

------------------------------------------------------------------------

## 2. Demonstrating the Interactive Tree Visualizer

### Showing the complete processing cycle

The team demonstrated how the visualizer responds to user actions and
updates the displayed tree.

The main processing sequence was:

``` text
       User provides input
               |
               v
       Input is received
               |
               v
       Tree data is modified
               |
               v
       Node positions are recalculated
               |
               v
       JavaFX canvas is refreshed
               |
               v
       Updated tree is displayed
```

The demonstration covered the creation and manipulation of both ordinary
Binary Trees and Binary Search Trees (BSTs).

### Interface responsiveness and layout behavior

The visualizer was tested to show that the canvas remained responsive
while the tree structure changed. The layout calculations adjusted node
positions and spacing as the number of nodes and the depth of the tree
increased.

A key part of the demonstration was verifying that nodes remained
visually separated instead of colliding as the structure became wider or
deeper.

### Engineering perspective

**Keeping rendering separate from computation**

A live demonstration helps verify that tree operations and layout
calculations do not make the interface unresponsive. The JavaFX event
dispatch thread should remain available to process user interactions
while the application updates its visual representation.

**Consistent model updates**

The underlying tree model should act as the authoritative source of
application state. When nodes are inserted or the structure changes, the
layout and rendered view should be updated from that model. This makes
the displayed result consistent with the current tree state and helps
avoid mismatches between the data and the interface.

------------------------------------------------------------------------

## 3. Comparing Architectures and Learning from Peer Reviews

### Observing different implementation styles

The session also provided an opportunity to examine how other teams
approached similar computational and graphical problems.

Different groups used different methods for organizing their code and
building their interfaces. The comparisons included:

-   How packages and modules were arranged.
-   How user events were processed.
-   How application data was connected to the visual layer.
-   Which interface and interaction patterns were selected.

### Learning from faculty feedback

Faculty questions and comments during other presentations offered useful
examples of design strengths and weaknesses. The observations included
potential architectural problems, interface bottlenecks, and areas where
performance could be improved.

These discussions helped identify practices that could also be relevant
to our own project.

### Engineering perspective

**Comparing architectural approaches**

Different teams may use patterns such as:

-   **Model--View--Controller (MVC):** Separates application data,
    presentation, and control logic.
-   **Model--View--Adapter:** Uses an adapter layer to connect the model
    with the presentation components.
-   **Custom event bus:** Allows different parts of an application to
    communicate through events rather than relying on direct
    dependencies.

Reviewing these alternatives helps reveal the trade-offs between a
highly structured architecture and the flexibility needed during
implementation.

**Evaluating usability and resilience**

Observing other applications also highlights the importance of smooth
rendering and robust interaction handling. Visual delays, jitter, and
unhandled exceptions can reduce the quality of an otherwise functional
application.

Efficient layout algorithms are important as tree size grows. For
example, an (O(N)) coordinate-layout procedure can avoid the extra cost
of repeatedly traversing the same structure. Input validation and safe
handling of unusual UI states are equally important for reliable
behavior.

------------------------------------------------------------------------

## 4. Session Outcomes

  -----------------------------------------------------------------------
Area                                Main points covered
  ----------------------------------- -----------------------------------
Milestone delivery                  Presented a working application
representing the completed
development cycle

Build reliability                   Considered environment
configuration, integration, and
packaging

Tree visualization                  Demonstrated Binary Tree and BST
creation and manipulation

Rendering pipeline                  Traced input, tree updates,
coordinate calculation, and canvas
drawing

Layout stability                    Checked node spacing as tree depth
and breadth increased

Peer comparison                     Observed different modular
structures, event-handling methods,
and UI choices

Faculty feedback                    Identified architectural and
performance considerations from
project evaluations
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 5. Key Takeaways

1.  **Demonstrate working software:** A milestone presentation should
    show a functional application that satisfies the intended
    requirements, not merely design sketches or incomplete
    implementation.
2.  **Prepare for live evaluation:** Reliable configuration, packaging,
    validation, and exception handling are important when software is
    executed under unfamiliar conditions.
3.  **Understand the complete rendering pipeline:** User input leads to
    changes in the tree model, followed by coordinate recalculation and
    canvas updates.
4.  **Keep the interface responsive:** Computational and rendering work
    should be organized so that user interactions are not unnecessarily
    blocked.
5.  **Use the model as the source of truth:** The visual representation
    should be generated from the current application state to keep the
    displayed tree consistent.
6.  **Learn from alternative architectures:** Reviewing how other teams
    structure their applications helps identify useful design patterns
    and understand their trade-offs.
7.  **Prioritize performance and resilience:** Efficient layout
    calculations, appropriate validation, and careful exception handling
    improve the experience as the tree becomes more complex.

------------------------------------------------------------------------

*Class reflection --- 6 October 2026*
