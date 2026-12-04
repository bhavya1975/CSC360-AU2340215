
# Class Reflection – 18th August 2026

## Topics Covered

- Calculating Square Vertices Using Center Coordinates
- Understanding Java Project Configuration and Execution
- Creating Swing Windows and Managing Graphics Colors

---

## 1. Square Geometry: Finding Corner Coordinates from the Center

### Converting Center Coordinates into Corner Positions

A square can be represented using its center point `(cx, cy)` and its side length `l`. However, Java's standard drawing methods, such as `drawRect()`, use the top-left corner as the starting position instead of the center.

To determine the four corners, we calculate an offset equal to half of the square's side length (`l / 2`) and apply it to the center coordinates.

The resulting coordinates are:

- **Top-Left:** `(cx - l/2, cy - l/2)`
- **Top-Right:** `(cx + l/2, cy - l/2)`
- **Bottom-Left:** `(cx - l/2, cy + l/2)`
- **Bottom-Right:** `(cx + l/2, cy + l/2)`

The top-left coordinate is particularly important because it is used as the starting anchor when calling Java's `drawRect()` method.

### Additional Technical Understanding

**1. Understanding the Screen Coordinate System**

In computer graphics, the coordinate system generally starts at the upper-left corner of the screen. Unlike the conventional Cartesian plane, the Y-axis increases as we move downward.

Therefore:
- Moving upward requires subtracting `l/2` from `cy`.
- Moving downward requires adding `l/2` to `cy`.

This explains why the upper corners use `cy - l/2`, whereas the lower corners use `cy + l/2`.

**2. Integer Division and Precision in Java**

When the side length `l` is stored as an integer, dividing it by `2` performs integer division. Any fractional part is discarded.

For example, if `l = 7`, then `l / 2` evaluates to `3` instead of `3.5`.

To retain fractional precision during coordinate calculations, we can use `l / 2.0`. This allows floating-point arithmetic and helps maintain symmetry when positioning shapes. The final coordinates can be rounded when integer drawing coordinates are required.

---

## 2. Java Project Configuration and Execution

### Understanding the `pom.xml` File

The `pom.xml` file is the main configuration file used by Maven-based Java projects. POM stands for **Project Object Model**.

It contains XML-based definitions that describe the project, including:

- Project identification and metadata.
- Compiler configuration and Java version.
- External libraries and dependencies.
- Build-related settings.

Its structure consists of XML elements and tags, making it somewhat similar in appearance to HTML, although its purpose and rules are different.

### JDK Libraries and the Java Execution Process

Java provides built-in packages that can be accessed through `import` statements.

For example:
- `javax.swing` provides classes for building graphical user interfaces.
- `java.awt` contains classes for graphics, colors, and other GUI-related functionality.

These packages are provided by the installed Java development environment.

The general Java execution process involves the following stages:

1. Java source code is written in `.java` files.
2. The Java compiler (`javac`) converts the source code into bytecode stored in `.class` files.
3. The `java` launcher starts the JVM.
4. The JVM loads and executes the compiled bytecode.

### Additional Technical Understanding

**1. Maven Configuration and XML Schema**

Although `pom.xml` uses XML syntax, it is not simply a document describing a visual layout like HTML.

Maven interprets this file according to its defined configuration structure and XML schema rules. It uses the information to manage dependencies, including their transitive dependencies, and configure consistent builds.

For example, the property `<maven.compiler.source>` can specify the Java language version used during compilation.

**2. Difference Between JDK and JRE**

The JDK (Java Development Kit) provides the tools required to develop and compile Java applications. These include the `javac` compiler and the necessary Java libraries and modules.

The Java runtime environment provides the functionality required to execute compiled programs. The `java` command launches the JVM, which loads the required classes and runs the bytecode.

In short:
- **JDK:** Used for developing and compiling Java programs.
- **JRE:** Provides the runtime environment for executing Java applications.
- **JVM:** Responsible for loading and executing Java bytecode.

---

## 3. Swing GUI Development and Color Management

### Creating Application Windows with `JFrame`

In Java Swing, `JFrame` is used to create the primary window of a desktop application.

It acts as a top-level container where GUI components and graphical content can be placed. Without a suitable window container, a standalone Swing interface cannot be displayed as a normal desktop window.

### Working with Colors Using `java.awt.Color`

Java provides the `Color` class through the `java.awt` package. It allows developers to specify colors while drawing shapes and designing graphical interfaces.

Some commonly available predefined colors are:

- `Color.RED`
- `Color.BLUE`
- `Color.GREEN`
- `Color.BLACK`

Apart from predefined values, custom colors can also be created by providing RGB components.

For example, `new Color(255, 0, 0)` represents pure red.

### Additional Technical Understanding

**1. How the Graphics Object Maintains Color State**

The `Graphics` object maintains a current drawing state, including the color that will be used for rendering subsequent shapes.

For example:

```java
g.setColor(Color.RED);
g.drawRect(50, 50, 100, 100);
g.drawLine(50, 50, 150, 150);
```

Here, both the rectangle and the line will be drawn in red.

This happens because calling `setColor()` updates the active drawing color. The selected color remains active for later drawing operations until another `setColor()` call changes it.

The same behavior applies to methods such as `drawOval()`, `drawLine()`, and `drawRect()`.

**2. Predefined Colors and Custom RGB Values**

The `Color` class contains predefined color constants that can be directly accessed without creating new objects manually.

For example, `Color.RED` is a predefined static and immutable color instance equivalent to:

```java
new Color(255, 0, 0);
```

Custom RGB values can also be supplied through the `Color` constructor. Each component represents the intensity of red, green, or blue, with values ranging from `0` to `255`.

This provides flexibility when selecting colors beyond the standard predefined options.

---

## Conclusion

This class covered the mathematical approach to positioning a square using its center coordinates, the organization and execution of Java projects through Maven and the JDK, and the fundamentals of creating graphical interfaces using Swing.

It also introduced important graphics concepts, including screen coordinate orientation, integer division, RGB color representation, and the stateful behavior of Java's `Graphics` object.
