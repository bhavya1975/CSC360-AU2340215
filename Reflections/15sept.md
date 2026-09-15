# Geometry Analysis in Java --- Class Notes

**Session date:** 15 September 2026\
**Focus:** Computational geometry, linear algebra, JavaFX, and software
design

------------------------------------------------------------------------

## 1. What Was Presented?

Group 1 showcased a Java application that combines mathematical
problem-solving with a graphical interface. The project was organized
around four main tasks:

1.  **Triangle detection:** Determine whether three supplied coordinates
    form a genuine triangle.
2.  **Line analysis:** Find where two lines meet, or identify whether
    they are parallel or represent the same line.
3.  **Three-line analysis:** Represent three equations as an
    overdetermined system and inspect their geometric relationship.
4.  **GUI implementation:** Provide a JavaFX interface for entering
    equations, checking values, and displaying the outcome.

The project illustrated how mathematical procedures can be translated
into modular, testable software.

------------------------------------------------------------------------

## 2. Triangle Detection Using Coordinates

Suppose three points are given in a two-dimensional plane:

\[ P_1=(x_1,y_1), `\quad `{=tex}P_2=(x_2,y_2),
`\quad `{=tex}P_3=(x_3,y_3) \]

The task is to check whether these points enclose a region with non-zero
area.

### 2.1 When is a triangle valid?

A triangle can be formed only when the three points are distinct and do
not lie on one straight line. Collinear points produce zero enclosed
area, so they cannot define a proper triangle.

``` text
       Valid configuration                 Degenerate configuration

             P2                                      P2
            /  \                                    /
           /    \                                  /
          /      \                                /
        P1--------P3                            P1--------P3

        Area is non-zero                         Area is zero
```

### 2.2 Computing the signed area

The Shoelace formula gives the area from the coordinates:

\[ A=`\frac{1}{2}`{=tex}`\left`{=tex}\|
x_1(y_2-y_3)+x_2(y_3-y_1)+x_3(y_1-y_2) `\right`{=tex}\| \]

It is useful to first calculate the doubled signed area:

\[ D=x_1(y_2-y_3)+x_2(y_3-y_1)+x_3(y_1-y_2) \]

The ordinary area is then:

\[ A=`\frac{|D|}{2}`{=tex} \]

### 2.3 Reading the orientation

The sign of (D) also tells us the order in which the vertices are
arranged:

  -----------------------------------------------------------------------
Condition                           Interpretation
  ----------------------------------- -----------------------------------
(D\>0)                              Counterclockwise order: (P_1
`\rightarrow `{=tex}P_2
`\rightarrow `{=tex}P_3)

(D\<0)                              Clockwise order

(D=0)                               Points are collinear or include
repeated coordinates
  -----------------------------------------------------------------------

Thus, the same calculation checks both triangle validity and vertex
orientation.

### 2.4 Handling precision in Java

A direct comparison such as `value == 0.0` is unreliable for
floating-point calculations. Small rounding differences can make a value
that should be zero appear slightly positive or negative.

A tolerance value, usually called epsilon, can be used instead:

``` java
public final class GeometryUtils {

    public static final double EPSILON = 1.0e-9;

    private GeometryUtils() {}

    public static boolean formsTriangle(
            double x1, double y1,
            double x2, double y2,
            double x3, double y3) {

        double twiceSignedArea =
                x1 * (y2 - y3)
                + x2 * (y3 - y1)
                + x3 * (y1 - y2);

        return Math.abs(twiceSignedArea) > EPSILON;
    }
}
```

**Important observation:** If two vertices are identical, the area
expression becomes zero automatically. The same test therefore rejects
duplicate points without a separate equality check.

------------------------------------------------------------------------

## 3. Finding the Intersection of Two Lines

The way a line is represented affects how conveniently it can be
processed by a program.

### 3.1 Choosing a suitable equation format

The slope-intercept representation is:

\[ y=mx+c \]

Although convenient for many cases, it is unsuitable for vertical lines
because their slope is undefined. Trying to represent such a line using
an infinite slope can introduce numerical problems.

The project instead used the general form:

\[ ax+by=c \]

This representation works for vertical and horizontal lines and can be
placed directly into a matrix equation.

  -----------------------------------------------------------------------
Feature                 Slope-intercept         General form (ax+by=c)
(y=mx+c)
  ----------------------- ----------------------- -----------------------
Vertical line           Cannot represent it     Represented with (b=0)
directly

Horizontal line         Represented with (m=0)  Represented with (a=0)

Matrix representation   Needs rearrangement     Directly usable

Numerical handling      Vertical slopes create  Avoids slope-based
difficulties            division
  -----------------------------------------------------------------------

For example: - (x=k) can be written as (1x+0y=k). - (y=k) can be written
as (0x+1y=k).

### 3.2 Applying Cramer's Rule

Consider the two equations:

\[ a_1x+b_1y=c_1 \] \[ a_2x+b_2y=c_2 \]

Their matrix representation is:

\[
```{=tex}
\begin{bmatrix}
a_1 & b_1\\
a_2 & b_2
\end{bmatrix}
\begin{bmatrix}
x\\y
\end{bmatrix}
```
=
```{=tex}
\begin{bmatrix}
c_1\\c_2
\end{bmatrix}
```
\]

First, calculate the determinant:

\[ D=a_1b_2-a_2b_1 \]

Next, calculate the two replacement determinants:

\[ D_x=c_1b_2-c_2b_1 \]

\[ D_y=a_1c_2-a_2c_1 \]

If (D`\neq0`{=tex}), the system has one unique solution:

\[ x=`\frac{D_x}{D}`{=tex}, `\qquad `{=tex}y=`\frac{D_y}{D}`{=tex} \]

### 3.3 Classifying the result

The determinant values distinguish the possible relationships between
the two lines.

  -----------------------------------------------------------------------
Determinant condition               Geometric result
  ----------------------------------- -----------------------------------
(D`\neq0`{=tex})                    Lines meet at one unique point

(D=0), but at least one of          Distinct parallel lines
(D_x,D_y) is non-zero

(D=D_x=D_y=0)                       Coincident lines; infinitely many
common points
  -----------------------------------------------------------------------

In an implementation using floating-point values, treat a determinant as
zero when its absolute value is within the chosen epsilon tolerance.

``` text
Unique intersection       Parallel lines          Coincident lines

       \ /                   /   /                    /
        X                   /   /                    /
       / \                 /   /                    /
   One common point       No common point        Same geometric line
```

### 3.4 Representing geometric objects with Java records

Java records provide a compact way to store immutable data. They are
useful for objects such as points and lines.

``` java
public record Point(double x, double y) {}

public record Line(double a, double b, double c) {
    public Line {
        if (Math.abs(a) <= GeometryUtils.EPSILON
                && Math.abs(b) <= GeometryUtils.EPSILON) {
            throw new IllegalArgumentException(
                "Invalid line: coefficients 'a' and 'b' cannot both be zero."
            );
        }
    }
}
```

The validation prevents an invalid equation in which both variable
coefficients are zero.

------------------------------------------------------------------------

## 4. Studying Three Lines as an Overdetermined System

The next part of the project considered three equations in two unknowns:

\[ a_1x+b_1y=c_1 \] \[ a_2x+b_2y=c_2 \] \[ a_3x+b_3y=c_3 \]

These equations can be combined into:

\[ A=
```{=tex}
\begin{bmatrix}
a_1&b_1\\
a_2&b_2\\
a_3&b_3
\end{bmatrix}
```
, `\quad`{=tex} X=
```{=tex}
\begin{bmatrix}
x\\y
\end{bmatrix}
```
, `\quad`{=tex} B=
```{=tex}
\begin{bmatrix}
c_1\\c_2\\c_3
\end{bmatrix}
```
\]

Therefore:

\[ AX=B \]

Here, (A) has dimensions (3`\times2`{=tex}), while (X) is
(2`\times1`{=tex}) and (B) is (3`\times1`{=tex}).

### 4.1 Why is it called overdetermined?

There are three equations but only two unknown coordinates. Such a
system is described as overdetermined. Three arbitrary lines will not
usually pass through one common point.

Possible geometric arrangements include:

-   All three lines meet at one point (concurrent lines).
-   The lines intersect pairwise and enclose a triangle.
-   One or more pairs are parallel or coincident.

``` text
  Concurrent lines          Triangle enclosure          Parallel arrangement

       \ | /                    \     /                    /     /
        \|/                      \   /                    /     /
   ------X------                  \ /                    /     /
        /|\                       / \                  /     /
       / | \                     /   \                /     /
```

### 4.2 A procedure for classifying the lines

The application can determine the configuration by examining pairwise
intersections.

``` text
Start
  |
  v
Calculate determinants for (L1,L2), (L2,L3), and (L3,L1)
  |
  v
Check whether any pair is parallel or coincident
  |
  +---- Yes ---> Classify the affected pair
  |
  +---- No ----> Calculate all three pairwise intersections
                    |
                    v
             Are the intersection points
                 approximately equal?
                 /             \
               Yes              No
                |                |
                v                v
          Concurrent       Check the area formed
          at one point     by the three points
                              |
                         +----+----+
                         |         |
                      Non-zero    Zero
                         |         |
                         v         v
                      Triangle  Degenerate
```

### 4.3 Step A --- Test whether all lines are concurrent

Start by selecting a pair that is not parallel. For example, if (L_1)
and (L_2) have a non-zero determinant, solve them to obtain:

\[ P^*=(x\^*,y^\*) \]

Substitute this point into the third line:

\[ R=`\left`{=tex}\|a_3x\^*+b_3y\^*-c_3`\right`{=tex}\| \]

If:

\[ R`\leq`{=tex}`\epsilon`{=tex} \]

the third equation also passes through the same point. All three lines
are therefore concurrent.

### 4.4 Step B --- Test whether a triangle is enclosed

If the lines do not share one common intersection, calculate the three
pairwise meeting points:

\[ P\_{12}=L_1`\cap `{=tex}L_2 \]

\[ P\_{23}=L_2`\cap `{=tex}L_3 \]

\[ P\_{31}=L_3`\cap `{=tex}L_1 \]

Use these coordinates as input to the triangle-area test. A non-zero
area indicates that the lines enclose a valid triangle; a zero area
indicates a degenerate configuration.

### 4.5 Exact solutions versus least-squares approximation

For some overdetermined problems, an approximate solution is obtained
through the normal equations:

\[ A\^TA X=A\^TB \]

When the required inverse exists, this gives:

\[ X=(A^TA)^{-1}A\^TB \]

This approach finds a best-fit solution rather than necessarily
satisfying every equation exactly.

For the geometric task in this project, the objective was to identify
exact relationships---such as concurrency or triangle formation. A
least-squares result could hide the fact that the lines do not share an
exact common point, so it was not the appropriate classification method.

------------------------------------------------------------------------

## 5. Building the JavaFX Interface

The mathematical operations were presented through a JavaFX graphical
interface. The goal was to make equation entry straightforward and to
show results in a readable format.

### 5.1 Arranging the equation fields

A `GridPane` layout was used to align the coefficients of the three line
equations. Each row represents one line, with fields for (a), (b), and
(c).

``` text
+--------------------------------------------------------------+
|                   GEOMETRY ANALYSIS TOOL                     |
+--------------------------------------------------------------+
|                                                              |
|          a × x       +       b × y       =       c           |
|                                                              |
|  Line 1     [ a1 ]           [ b1 ]              [ c1 ]      |
|  Line 2     [ a2 ]           [ b2 ]              [ c2 ]      |
|  Line 3     [ a3 ]           [ b3 ]              [ c3 ]      |
|                                                              |
|             [ Analyse ]             [ Clear Fields ]          |
|                                                              |
|  ANALYSIS OUTPUT                                              |
|  ----------------------------------------------------------  |
|  Three lines enclose a triangle.                             |
|  Vertices: (0,0), (4,0), (0,3)                               |
|  Area: 6 square units                                        |
|  Orientation: Counterclockwise                               |
+--------------------------------------------------------------+
```

The layout mirrors the mathematical structure, making it easier to enter
and verify the coefficients.

### 5.2 Validating user input

Text fields should not be passed directly into mathematical
calculations. The application first needs to check that each entry is
present, numeric, and finite.

The validation process should catch: - Empty or whitespace-only
fields. - Text that cannot be parsed as a number. - `NaN` and positive
or negative infinity. - Invalid line definitions where both (a) and (b)
are zero.

An example parser is shown below:

``` java
public class InputValidator {

    public static double parseField(TextField field, String fieldName) {
        String text = field.getText();

        if (text == null || text.trim().isEmpty()) {
            throw new IllegalArgumentException(
                "Field '" + fieldName + "' cannot be empty."
            );
        }

        double value;
        try {
            value = Double.parseDouble(text.trim());
        } catch (NumberFormatException ex) {
            throw new IllegalArgumentException(
                "Field '" + fieldName + "' must be a valid numerical value."
            );
        }

        if (!Double.isFinite(value)) {
            throw new IllegalArgumentException(
                "Field '" + fieldName + "' cannot be NaN or Infinite."
            );
        }

        return value;
    }

    public static Line parseLine(
            TextField aField,
            TextField bField,
            TextField cField,
            int lineNumber) {

        double a = parseField(aField, "Line " + lineNumber + " (a)");
        double b = parseField(bField, "Line " + lineNumber + " (b)");
        double c = parseField(cField, "Line " + lineNumber + " (c)");

        return new Line(a, b, c);
    }
}
```

This approach catches invalid values before they can cause errors during
computation.

### 5.3 Displaying meaningful outcomes

Rather than displaying only a generic success or failure message, the
interface can describe the actual geometric result.

  -----------------------------------------------------------------------
Result category                     Example message
  ----------------------------------- -----------------------------------
Concurrent                          All three lines pass through the
same point ((x,y)).

Triangle                            A triangle is formed by the three
pairwise intersections; its area is
(A).

Parallel                            Lines 1 and 2 are parallel and do
not intersect.

Coincident                          Lines 2 and 3 represent the same
geometric line.

Invalid input                       Line 1 is invalid because both
variable coefficients are zero.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 6. Code Organization and Separation of Responsibilities

One of the important design decisions was to keep the mathematical
calculations separate from the JavaFX interface.

If all calculations are written directly inside button-click handlers,
the application becomes difficult to maintain and test. Testing the
mathematics would also require the JavaFX runtime to be initialized.

A layered structure avoids this problem.

### 6.1 Suggested project structure

``` text
src/main/java/
|
+-- application/
|   +-- GeometryApp.java
|
+-- controller/
|   +-- GeometryController.java
|
+-- model/
|   +-- Point.java
|   +-- Line.java
|   +-- AnalysisReport.java
|
+-- service/
    +-- GeometryService.java
```

Responsibilities of each part:

  -----------------------------------------------------------------------
Layer                               Main responsibility
  ----------------------------------- -----------------------------------
`application`                       Starts the JavaFX application and
initializes the main window.

`controller`                        Reads user input, responds to
button actions, and updates the
interface.

`model`                             Defines the data structures used to
represent points, lines, and
results.

`service`                           Performs the actual mathematical
operations, including determinants
and intersections.
  -----------------------------------------------------------------------

### 6.2 How the layers interact

``` text
       GeometryApp.java
               |
               v
     GeometryController.java
               |
               | Sends validated input
               v
       GeometryService.java
               |
               | Uses
               v
        Point.java / Line.java

       JUnit 5 Tests
               |
               +------> GeometryService.java
```

The controller handles interaction, while the service performs
calculations. The service can be tested independently because it does
not depend on JavaFX components.

### 6.3 Testing the mathematical service

JUnit tests can verify the calculations without launching the GUI.

  -----------------------------------------------------------------------------
Test scenario           Input                    Expected outcome
  ----------------------- ------------------------ ----------------------------
Valid triangle          ((0,0),(4,0),(0,3))      Triangle accepted; area
(=6.0)

Collinear coordinates   ((1,1),(2,2),(3,3))      Triangle rejected

Repeated vertex         ((2,5),(2,5),(7,9))      Triangle rejected

Single intersection     (x+y=4, x-y=0)           ((2,2))

Parallel lines          (2x+4y=8, 2x+4y=12)      Parallel; no intersection

Same line               (x+2y=3, 2x+4y=6)        Coincident

Three concurrent lines  (x+y=4, x-y=0, 2x+y=6)   Common point ((2,2))

Triangle from three     (y=0, x=0, x+y=2)        Vertices ((0,0),(2,0),(0,2))
lines

Invalid equation        (0x+0y=5)                `IllegalArgumentException`
-----------------------------------------------------------------------------

This testing arrangement makes it possible to check edge cases and
verify the mathematical service separately from the user interface.

------------------------------------------------------------------------

## 7. Final Review: Main Concepts to Remember

1.  **Triangle validity:** Three points form a proper triangle when
    their signed area is non-zero. The sign also indicates clockwise or
    counterclockwise ordering.
2.  **General line equation:** The form (ax+by=c) handles vertical and
    horizontal lines without relying on slope calculations.
3.  **Determinants:** A non-zero determinant gives one unique
    intersection. A zero determinant requires further checks to
    distinguish parallel and coincident lines.
4.  **Overdetermined systems:** Three line equations with two unknowns
    form a (3`\times2`{=tex}) system. The lines may be concurrent,
    enclose a triangle, or contain parallel/coincident pairs.
5.  **Floating-point accuracy:** Use an epsilon threshold, such as
    (10\^{-9}), instead of testing floating-point values for exact
    equality with zero.
6.  **Input safety:** Validate empty fields, invalid numeric strings,
    non-finite values, and degenerate line coefficients before
    calculations begin.
7.  **Separation of concerns:** Keep mathematical operations inside a
    standalone service class. This makes the logic easier to test,
    maintain, and reuse.

------------------------------------------------------------------------

*End of class notes --- 15 September 2026*
