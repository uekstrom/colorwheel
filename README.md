# A Color Map for the Color Wheel and Three-Way Mixtures
<img src="overview.png" width="600">
Figure: The colormaps in the colorwheel package.
This repository contains a cyclic color map, "Wheel", for the color
wheel.  It is suitable for color-mapping angles. The simple "HSV"
color wheel is shown below for reference, and it also shows several issues that
the new color map is designed to correct. This package also contains two
"unrolled" colormaps, "Floyd" and "Splash" derived from Wheel. In
addition it contains functions to apply 2D variants of the Wheel
colormap to the equilateral triangle (mixtures of three classes).

## Attribution
The colormaps are released under the CC BY 4.0 license, please include a link
to this repo if you use them in a setting where this is appropriate.

## How to use
Download the colorwheel.py file and use the `wheel`, `floyd` or `splash`
Matplotlib colormaps from the module. Use the cmap2d function (see below)
to use the 2D colormaps. You can point your coding agent directly at this
repo and it will figure things out for you.

## Development Approach

<img src="colorwheels.png" width="400">  
Figure: The basic "HSV" colormap, Goethes 1810 color wheel, the "Wheel" color map and a six uniform samples from "Wheel".  

The colormap was developed with the following goals:

* Perceptual uniformity.
* Smooth variation in luminosity and chrominance.
* Reasonable tradeoffs between high chrominance and luminosity.

The procedure involved creating a perceptually uniform colormap in the
Oklab colorspace, applying cyclic smoothing of chroma and luma and
then repeating the re-parameterization for perceptual uniformity. By
visual inspection is was decided that 32 color points followed by
interpolation in sRGB is enough to give good final results. The color
map data can be found in colorwheel.py in this repo.
 
A happy by-product of the procedure was that the final color map
strongly resembled Goethes 1810 color wheel (see figure). It's even
possible that the differences in purples is due to aging of Goethes
illustration. A discrete version of the colormap using seven colors
give gives particularly nice and, for most people and in most
languages, unambigously named colors: red, orange, yellow, green,
cyan, blue and purple.

<img src="wheel7.png" width="200">
Figure: Seven uniformly spaces samples from "Wheel".

The six color version shown in the first figure has too much purple in
the blue. It's not possible to correct this defect without violating
preceptual uniformity.

Additionally the package includes two linear colormaps which are
obtained from "unrolling" the colorwheels with two different cuts. The
"Floyd" colormap unrolls the colors in the spectral order, purple,
blue, green, yellow, orange red, and has a slightly darker yellow than
the original color wheel for perceptual uniformity. The "Splash"
colormap is divergent with yellow in the middle. This means that
purple is put together with red instead of the typical blue. The
yellow is slightly lighter in the Splash map than in the original
Wheel. Splash and Floyd are proposed as alternatives to the popular
Jet colormap in situations where the more uniform luminosity and
perceptual uniformity is advantageous. Since Splash and Floyd avoid
very dark colors it is more suitable for coloring 3D objects without
hiding shading. You can compare these colormaps to some standard maps
in the figure below.

<img src="floyd-splash.png" width="300">
Figure: Jet, Turbo, Spectral, Floyd and Splash colormaps used for scatterplotting on black and white backgrounds.

## 2D colormaps for three-way mixtures

The Wheel colormap has been adapted to display mixtures of three
different classes. This is essentially a colormap for the equilateral
triangle. The primaries yellow, red and blue are placed in the
corners, and each edge has a named intermediate color giving a
transition yellow-orange-red-purple-blue-green/cyan-yellow. The center
of the triangle, an even mixture of the three components, is either
transparent or a gray color set by the user.

For cases where one of the classes should be de-emphasized, for example for a Two-vs-Rest display,
there are three separate colormaps where the color of the third corner can be set by the user (typically to a gray color).
Apply the 2D colormaps to by using the cmap2d function in the python module. 

```python
def cmap2d(U:np.array, V:np.array, cmap:str = 'redyellowblue', center=[0.5, 0.5, 0.5]):
    """
    Apply a 2d colormap to U,V (numpy arrays of the same shape) and return the
    result as a rgb or rgba (if center=None) image suitable of plt.imshow.
    It is assume that 0 <= U, V <= 1, U+V <= 1. Values outside the range are mapped to
    random colors. Use np.nan as mask values if necessary.

    Valid cmap values are 'redyellowblue', grayyellowblue', 'redyellowgray', or 'redgrayblue'.
    """
```

The Wheel color map was developed by Ulf Ekström <uekstrom@gmail.com> 2025-2026.
