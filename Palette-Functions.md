## Intro:

This page lists a series of utility functions for working with Palettes. While Palettes are fairly simple, i recommend you use these functions for manipulating them, rather than doing it manually. These functions are stored under the namespace, `paletteUtilsPS`. 

An example of using the namespace to call the `getPaletteColor()` function:

```C
paletteUtilsPS::getPaletteColor( myPalette, 0); //returns the color at the 0th index in "myPalette"
```

The namespace includes a variety of functions, including those to retrive Palette colors, set Palette colors, create simple Palettes, and more.

_You can also find these functions in "paletteUtilsPS.h" and "paletteUtilsPS.cpp"._

Note that when getting and setting colors, Palettes wrap. So if you ask for a color at an index that is greater than the Palette's length, the code will wrap back to the start of the Palette (using `mod`) so that some color is always returned. This helps prevent crashes and also makes blending Palettes of different lengths together much easier. For example, if I have a Palette with 3 colors, and I ask for a 4th color, the code wraps the request back to the start of the palette, so I'd actually get the 1st color back. If I asked for a 5th, I'd get the 2nd, etc. 

## Functions for Getting Colors from Palettes:

These functions return a color from a Palette. While this includes just getting the plain color from a certain Palette index, there are also functions for getting colors that are a blend between two Palette colors, choosing a color at random, etc.

* Returns the color in the Palette at the specified `index`. Note that Palettes wrap, see the intro for more.
  ```C++
  CRGB getPaletteColor(palettePS &palette, uint8_t index);
  ```

* Returns a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers) to the Palette color at the specified `index`. Useful for binding an external color to a Palette color. You could then blend the Palette using one of the Palette utility classes, and external color would change too.
  ```C++
  CRGB *getColorPtr(palettePS &palette, uint8_t index); 
  ```

*
  ```C++
  CRGB getShuffleColor(palettePS &palette, CRGB &currentPaletteVal);
  ```

*
  ```C++
  
  ```

*
  ```C++
  
  ```

*
  ```C++
  
  ```



