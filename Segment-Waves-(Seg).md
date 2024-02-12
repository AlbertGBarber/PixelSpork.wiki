See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

## Description:

Moves a set of colors across whole segments over time. The colors transition smoothly by blending, like a set of waves. The effect uses a pattern for colors. You can either input a custom pattern, or the effect can built one for you with a set color wave lengths and spaces between each wave. There is also a "rainbow mode" constructor that creates a rainbow wave, and a constructor for using a single wave color only.

This effect is adapted for 2D use. The wave colors will be drawn and move along whole segments. For a version of this effect for segment lines, see [Streamer (Seg Line)](https://github.com/AlbertGBarber/PixelSpork/wiki/Streamer-(Seg-Line)).

Because blending can take quite a bit of processing power, especially for longer segment sets, you can disable it using the `fadeOn` setting. If `fadeOn` is false, the waves will transition in one step, greatly simplifying the effect at the cost of some smoothness. There is also a "fast" version of this effect, [Segment Waves Fast (Seg)](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Waves-Fast-(Seg)), which requires less processing power to run, but has a few extra restrictions. 

This effect supports [color modes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) for both the wave and background colors, but to help make the effect faster you are restricted to modes 2, 4, 5, 7, 9, and 10. Also, in random modes (see `randMode`'s below), the wave colors are copied and shifted across the segments, so color modes will not function correctly.

## Inputs Guide & Notes:

### Patterns:
Patterns work the same as with other effects; they are a pattern of palette array indexes. ie a pattern of {0, 2, 1} would be the first three colors of a palette. However, in this effect, to indicate a background pixel (set it to the bgColor) we use 255 in the pattern. Make sure your palette doesn't have 255 colors (that would be waaaay to big!).

For example, lets say we wanted to do the first two colors of our palette, each as length 4 waves, with 3 background pixels in between each. We would make a pattern as: `{0, 0, 0, 0, 255, 255, 255, 1, 1, 1, 1, 255, 255, 255}`.

For simple patterns like the previous example, I have written a few constructors that automate the pattern creation for you (see constructor notes below). I have also included a shortcut for making a single wave (a wave of length 1, with only one wave active on the segment set a once) that sets the spacing automatically. You can trigger this with any of the constructors with a `waveThickness` input, just pass in 0, and a single wave pattern will be built for you.


### Random Modes: 
`randMode` controls how pattern colors are chosen. For `randMode`'s other than 0, colors are chosen at random as they enter the first segment, and are then shifted across the segments. 

`randMode` (default 0) (uint8_t): 
* 0 -- Colors will be chosen in order from the pattern (not random).
* 1 -- Colors will be chosen completely at random.
* 2 -- Colors will be chosen randomly from the palette (allowing repeats).
* 3 -- Colors will be chosen at random from the palette, but the same color won't be repeated in a row.

Note that switching from random modes to the fixed pattern mode (randMode 0) will cause a jump in colors
Also if you change the number of segments in your segment set, you'll need to reset the effect when using a random mode
(The random mode needs to use an array of length numSegs + 1)

Note that while each entry in the pattern is a uint8_t,
if you have a lot of colors, with long waves, your patterns may be quite large
so watch your memory usage. Likewise, if you re-size the waves, the pattern may also be dynamically re-sized.
(see alwaysResizeObj_PS in Include_Lists -> GlobalVars, and the Effects Advanced Wiki Page -> Managing Memory Fragmentation)

Likewise, the effect needs to store a CRGB array of size numSegs + 1 for random modes.

Also, remember that the pattern length is limited to 65,025 (uint16_t max), 
so make sure your (waveLength + spacing) * <num palette colors> is less than the limit.

This effect is fully compatible with color modes, but to help make the effect faster it's only
compatible with modes 2, 4, 5, 7, 9, and 10. In random modes, the colors do not change once the enter the segments
but the color modes will work as new colors are added.

Supports [color modes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) for both the main and background colors.

These are allocated dynamically, so, to avoid memory fragmentation, when you create the effect, you should set `numTwinkles` to the maximum value you expect to use. See [Memory Management](https://github.com/AlbertGBarber/PixelSpork/wiki/Effects-Advanced#managing-dynamic-memory-and-fragmentation) for more details. 

Warning, this effect uses dynamic memory allocation related to <<X>>. If you plan changing <<X>> during runtime you should set its length to the maximum expected value when you create the effect. This helps prevent memory fragmentation while ensuring that you have enough memory to run the effect. You can read more about memory management [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Effects-Advanced#managing-dynamic-memory-and-fragmentation). Also note that if you create this effect without a pattern (ie using your palette as the pattern), a pattern will be created dynamically. This is also true if you call `setPaletteAsPattern()` later.

## Inputs Guide & Notes:

## Example Calls: 
```PHP

```

## Constructor Definitions:
```C++

```
## Constructor Inputs:

* SegmentSetPS* **[segSet]()** -- The Segment Set the effect will draw on. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `segSet` entry for more details.

* palettePS* **[palette]()** (optional, see constructors) -- The set of colors the effect will use. See [palettes](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Basics). It is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect). See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `palette` entry for more details.

* patternPS* **[pattern]()** (optional, see constructors) -- The color pattern the effect will use. See [patterns](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Basics). It is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect). See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `pattern` entry for more details.

* uint8_t **[numColors]()** (optional, see constructors) -- The number of randomly chosen colors for the effect. The colors will be placed into the effect's local palette, `paletteTemp` for use.

* CRGB **[color]()** (optional, see constructors) -- A single color for the effect. The color will be placed into the effect's local palette, `paletteTemp` for use.

* CRGB* **[bgColor]()** -- The color used for background pixels. Is a pointer, allowing you to bind it to an external color. By default it's bound the effect's local, `bgColorOrig` color. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `bgColor` entry for more details.

* uint16_t **[Var]()** -- Blah.

* uint16_t* **[rate]()** -- Update rate (ms). Is a pointer, allowing you to bind it to an external variable. By default it's bound the effect's local variable, `rateOrig`. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `rate` entry for more. 

## Other Settings:

* uint8_t **[colorMode]()** (default 0) -- The [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) use for the effect, also see [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `colorMode` entry for more details.

* uint8_t **[bgColorMode]()** (default 0) -- The [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) used for the background pixels, also see [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `colorMode` entry for more details.

* CRGB **[bgColorOrig]()** -- The default target of the effect's `bgColor` pointer. Will be set to the passed in `BgColor` from the constructor. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `bgColor` entry for more details.

* CRGB **[rateOrig]()** -- The default target of the effect's `rate` pointer. Will be set to the passed in `Rate` from the constructor. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `rate` entry for more details.

* bool **[fillBg]()** (default false) -- If true, then all pixels will be re-colored with each update(), rather than just drawing those that have changed. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `fillBg` entry for more details.

* uint8_t **[sat]()** and **[val]()** (both default 255) -- HSV saturation and "value" values for rainbow mode. See [Common Vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) "sat and hue" entry for more.

* bool **[showNow]()** (default true) -- Controls if the effect "draws" during each update cycle by calling `FastLED.show()`. Common to all effects. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `showNow` entry for more details.

* type **[var]()** (default 255) -- desc

## Class Functions:

* ```C++
  void someFunction( uint16_t someArg ); 
  ```
  blah

* ```C++
  void setPaletteAsPattern();
  ```
  Sets the effect pattern to match the current effect palette. See [Common Functions](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions#common-functions) for more. 

* ```C++
  void setPatternAsPattern(patternPS &inputPattern, uint8_t colorLength, uint8_t spacing);
  ```
  Takes an input pattern and creates a color pattern from with streamers of `colorLength` and `spacing` background spaces in-between. A short-hand for turning a short pattern into a full pattern for the effect. See [Common Functions](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions#common-functions) for more. 

* ```C++
  void reset();
  ```
  Restarts the effect from its initial state.

* ```C++
  void update();
  ```
  Updates the effect. 

## Reference Vars:

* uint16_t **[numCycles]()** -- Tracks how many full cycles the effect has completed.

* type **[var]()** -- desc

## Flags:

* bool **[var]()** -- desc