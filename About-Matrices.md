## Overview:

On this page I'll discuss using LED matrices with Pixel Spork and give an example of a segment set for an 8x8 matrix. 

## Pixel Spork and Matrices:

Firstly, while Pixel Spork is perfectly capable of creating matrices using segment sets, they are not the focus of the library. Pixel Spork is generalized to map more varied LED shapes and arrangements, and so matrix support is more limited than with other, matrix-based libraries.
 
Specifically, this means that:

* Representing both orientations of a matrix requires two separate segment sets (see the example below). Due to the general nature of segment sets, it's currently not possible to easily re-orient a matrix using a single segment set. 

* There is no native support for drawing text. Text is a quite complicated to implement, and while I'd like to add it to Pixel Spork, I have no timeline/plans to do so at this time. Note that you can create and scroll your own text messages manually using [Shift Patterns](https://github.com/AlbertGBarber/PixelSpork/wiki/Shift-Patterns) and the [Pattern Shifter](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Shifter-(Seg-Line)) effect, but this is a bit tedious because you need to create all the letters by hand. 

* Like with text, there is no support for drawing 2D shapes in Pixel Spork (circles, squares, etc).

* There is no support for using a matrix like a display to draw more complex objects or animated gifs, aside from using Shift Patterns as mentioned above. I do not have plans to add this kind of feature. 

* Currently, Pixel Spork doesn't have any "matrix" effects. Although effects can be drawn in 2D, all the current effects do this by extending themselves along segment lines or segments. For most effects, this is fine, and is what you would expect the effect to look like in 2D, but they aren't truly using the matrix as a 2D coordinate plane. For an example of what I mean by a "matrix" effect, checkout the [WLED "Black Hole"](https://kno.wled.ge/features/effects/ effect sample (scroll down to see it)). Eventually I plan to implement some of these effects, and have included some helper drawing functions [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Drawing-Functions#functions-for-gettingsetting-pixel-colors-treating-the-segment-set-as-a-matrix), which should make porting effects from elsewhere a bit easier.

Overall, while Pixel Spork's matrix support may be limited, keep in mind that the library is a companion to FastLED, and doesn't prevent you from using native FastLED code or other libraries alongside it. So you are free to use a library with better matrix support, such as [FastLED NeoMatrix](https://github.com/marcmerlin/FastLED_NeoMatrix) to fill in the gaps in Pixel Spork. (Note that I have not used/tested FastLED NeoMatrix, and linked it mainly as an example, and because it looks well featured. You may need to do your own Googling to find something that fits your specific needs). 

## 8x8 Matrix Segment Set Example:


