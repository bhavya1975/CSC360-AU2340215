# Class Reflection --- 5 November 2026

**Subject areas:** Vector and raster images, rasterization, and spatial
filtering

------------------------------------------------------------------------

## Session Overview

The class explored how digital images are represented and displayed,
beginning with the differences between vector and raster formats. It
then examined the process of converting geometric descriptions into
pixels and concluded with techniques for modifying raster images through
neighborhood-based filters.

The three main topics were:

1.  Comparing SVG and PNG image representations.
2.  Understanding the stages involved in rasterization.
3.  Exploring spatial filters and convolution-based image processing.

------------------------------------------------------------------------

## 1. Understanding Vector and Raster Image Formats

Digital images can be represented in different ways. Two common
approaches are vector graphics, which describe shapes mathematically,
and raster graphics, which store images as grids of pixels.

### 1.1 Scalable Vector Graphics (SVG)

SVG is an XML-based format that describes visual objects through
geometric information. Its content can include paths, curves, polygons,
and coordinate values rather than a fixed collection of pixels.

**Important characteristics:**

-   **Resolution independence:** Shapes are calculated again when
    displayed, so an SVG can be enlarged or reduced without the
    pixelation normally associated with bitmap images.
-   **Element-level control:** SVG content is represented as individual
    elements in a document tree. This makes it possible to style,
    animate, or attach event listeners to separate shapes.

### 1.2 Portable Network Graphics (PNG)

PNG is a raster format in which an image is stored as a two-dimensional
arrangement of pixels. Each pixel contains color information and may
also include an alpha value for transparency. Common representations
include 24-bit RGB and 32-bit RGBA.

**Important characteristics:**

-   **Lossless storage:** PNG compression retains the original pixel
    values, avoiding the visual artifacts associated with lossy
    compression.
-   **Transparency support:** Alpha channels make PNG useful for
    interface graphics and other images that need transparent areas.
-   **Fixed resolution:** A PNG has a specific width and height.
    Enlarging it beyond its original dimensions requires interpolation,
    which can make edges appear blurred or uneven.

### 1.3 SVG and PNG compared

  -----------------------------------------------------------------------
Property                SVG                     PNG
  ----------------------- ----------------------- -----------------------
Representation          Mathematical shapes and Grid of individual
paths                   pixels

Scaling                 Can scale without       Enlargement may reduce
pixelation              sharpness

Editing                 Individual elements can Changes are made to
be targeted             pixel data

File complexity         Depends on the number   Depends mainly on
and complexity of       dimensions and color
vector elements         depth

Typical use             Logos, icons, diagrams, Screenshots, raster
scalable illustrations  artwork, transparent UI
assets
  -----------------------------------------------------------------------

### Technical details

**How PNG compression works**

PNG uses the DEFLATE compression method to reduce file size without
losing image information. The process involves two important stages:

1.  **Scanline filtering:** Pixel data is transformed using predictions
    based on neighboring pixels. This can make repeated patterns or
    differences easier to compress.
2.  **DEFLATE:** The transformed data is compressed using LZ77-style
    dictionary matching together with Huffman coding.

**Storage considerations**

The amount of data in an SVG is influenced by how complex its geometry
is---for example, how many paths, points, and control nodes it contains.
A raster image, on the other hand, is strongly influenced by its width,
height, and bits per pixel, even when the visual content is relatively
simple.

------------------------------------------------------------------------

## 2. From Vector Geometry to Pixels: Rasterization

### 2.1 Why rasterization is needed

Screens display images using physical pixel grids. Vector graphics,
however, describe shapes using continuous mathematical coordinates.

**Rasterization** is the process that converts this geometric
information into discrete pixels that can be displayed on a screen or
stored in an image buffer.

The process applies to different kinds of visual content, including SVG
paths, text glyphs, and polygons used in 3D graphics.

### 2.2 Main stages of the rasterization process

``` text
        Vector or geometric description
                    |
                    v
          Coordinate transformation
                    |
                    v
          Scan conversion and coverage
                    |
                    v
             Shading and blending
                    |
                    v
             Final pixel buffer
```

**Stage 1 --- Coordinate transformation**

The original scene coordinates are mapped to screen coordinates. The
transformation takes into account factors such as the viewport size,
position, and zoom level.

**Stage 2 --- Scan conversion and coverage**

The rasterizer determines which pixels are covered by a shape or
intersect its boundary. This step converts continuous geometry into
locations on the discrete pixel grid.

**Stage 3 --- Shading and blending**

The covered pixels receive their final color and alpha values. When
transparent objects overlap, their values are combined with the existing
image to produce the final appearance.

### 2.3 Aliasing and anti-aliasing

A basic rasterization method may decide whether a pixel is inside a
shape by checking only its center. This simple inside-or-outside
decision can produce jagged edges, especially along diagonal lines and
curves. This visual effect is known as **aliasing**.

Anti-aliasing reduces the problem by considering multiple sample
locations within a pixel.

-   **Supersampling:** Evaluates the image at a higher sampling
    resolution and combines the samples to produce the final pixel.
-   **Multi-sample anti-aliasing (MSAA):** Uses multiple coverage
    samples to improve the appearance of polygon edges.
-   **Fractional coverage:** Determines how much of a pixel is covered
    by a shape and uses that information when calculating its alpha
    contribution.

These techniques produce smoother transitions around geometric
boundaries.

### 2.4 Caching rasterized content

Rendering complicated vector scenes repeatedly can require significant
computation. To reduce this cost, graphics systems may convert static
SVG content into an off-screen bitmap or texture and reuse it later.

The cached image can be stored at a suitable display-density resolution.
This approach uses additional memory but can make repeated display
operations faster because the scene does not need to be rasterized from
scratch every time.

------------------------------------------------------------------------

## 3. Spatial Image Processing and Convolution

Once an image has been converted into raster form, its pixel values can
be modified using spatial filters.

### 3.1 Neighborhood-based processing

A spatial filter calculates a new pixel value using information from
nearby pixels. The operation commonly uses a small matrix called a
**kernel** or **filter mask**.

The kernel moves across the image. At each position, its weights are
combined with the corresponding neighborhood pixel values to calculate
an output value for the target location.

``` text
        Example 3 × 3 neighborhood

        +-----+-----+-----+
        | p1  | p2  | p3  |
        +-----+-----+-----+
        | p4  |  p5 | p6  |
        +-----+-----+-----+
        | p7  | p8  | p9  |
        +-----+-----+-----+

              Kernel
                 |
                 v
        Weighted neighborhood
                 |
                 v
          New center pixel
```

### 3.2 Common types of spatial filters

  -----------------------------------------------------------------------
Filter category         Examples                Main purpose
  ----------------------- ----------------------- -----------------------
Smoothing / low-pass    Gaussian, Box           Reduces noise and
softens rapid intensity
changes

Non-linear order filter Median                  Removes impulse noise
while retaining edge
details

Edge detection /        Sobel, Laplacian        Highlights boundaries
high-pass                                       and rapid changes in
intensity
  -----------------------------------------------------------------------

**Smoothing filters --- Gaussian and Box**

These filters combine nearby pixel values to reduce sudden intensity
variations. They are commonly used to soften an image and reduce
high-frequency noise.

**Median filter**

The median filter sorts the intensity values in a local neighborhood and
replaces the center value with the middle value. It is particularly
useful for removing salt-and-pepper noise while preserving edges better
than simple averaging in many cases.

**Edge detection --- Sobel and Laplacian**

These filters emphasize changes in image intensity.

-   **Sobel:** Estimates intensity gradients in horizontal and vertical
    directions to highlight edges.
-   **Laplacian:** Uses second-order intensity changes to identify
    regions where image intensity changes sharply.

### 3.3 Applying filters to vector graphics

SVG supports filter effects through elements such as `<filter>` and
`<feGaussianBlur>`. Although these effects are declared within a vector
document, pixel-based operations still need raster data to work on.

A typical rendering process is:

``` text
          SVG vector object
                  |
                  v
        Rasterize to temporary
           bitmap buffer
                  |
                  v
        Apply spatial filter
          (e.g. Gaussian blur)
                  |
                  v
         Composite the result
          into the final scene
```

Thus, a vector object can use raster-based effects even though its
original representation is geometric.

### 3.4 Handling image boundaries

A convolution kernel may extend beyond the image when it reaches pixels
near the outer edges. The filter therefore needs a rule for dealing with
missing neighboring values.

Common boundary strategies include:

-   **Zero padding:** Treat pixels outside the image as having a value
    of zero.
-   **Edge clamping:** Reuse the nearest border pixel for positions
    outside the image.
-   **Mirror reflection:** Reflect the image values across the boundary
    to provide neighboring samples.

These methods prevent invalid memory access and allow the filter to
produce output values at the image edges.

------------------------------------------------------------------------

## 4. Session Summary

  -----------------------------------------------------------------------
Topic                               Main concepts
  ----------------------------------- -----------------------------------
SVG                                 XML-based geometric descriptions,
scalable rendering, and
element-level control

PNG                                 Pixel-based storage, lossless
compression, alpha transparency,
and fixed dimensions

Rasterization                       Coordinate mapping, pixel coverage,
shading, and blending

Anti-aliasing                       Multi-sample techniques and
fractional pixel coverage for
smoother edges

Raster caching                      Reusing bitmap or texture
representations to reduce repeated
rendering work

Spatial filtering                   Processing pixels using local
neighborhoods and kernels

Filter types                        Gaussian, Box, Median, Sobel, and
Laplacian

Boundary handling                   Zero padding, edge clamping, and
mirror reflection
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 5. Key Takeaways

1.  **Vector and raster formats store images differently:** SVG
    represents geometry through mathematical descriptions, whereas PNG
    stores a fixed grid of pixel values.
2.  **SVG is resolution-independent:** Its shapes can be recalculated at
    different display sizes without the pixelation associated with
    enlarging a raster image.
3.  **PNG preserves pixel information:** Its lossless compression and
    transparency support make it suitable for screenshots and interface
    assets.
4.  **Rasterization connects geometry to display hardware:** It
    transforms vector descriptions into discrete pixel values through
    coordinate mapping, coverage calculation, and blending.
5.  **Anti-aliasing improves edge quality:** Sampling multiple locations
    within a pixel helps reduce the jagged appearance of diagonal and
    curved boundaries.
6.  **Caching can improve rendering speed:** Reusing rasterized versions
    of static vector content reduces repeated computation at the cost of
    additional memory.
7.  **Convolution uses neighboring pixels:** A kernel applies weighted
    operations to local image regions to produce effects such as
    smoothing and edge detection.
8.  **Different filters serve different purposes:** Gaussian and Box
    filters smooth images, Median filtering removes impulse noise, and
    Sobel or Laplacian operators emphasize edges.
9.  **Boundary rules are essential:** Padding, clamping, and reflection
    define how filters behave when their kernels reach the edges of an
    image.

------------------------------------------------------------------------

*Class reflection --- 5 November 2026*
