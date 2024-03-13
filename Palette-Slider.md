See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

## Description:
A utility that takes an input palette and produces an output palette that is a "window" of the input. The window shifts across the input palette over time, smoothly blending between its colors. For example, lets say you have a palette that contains a bunch of themed colors, like for Christmas, Halloween, etc. You also have an effect that you'd like to use with the palette, but not use all the colors at once. Maybe you'd only like to have two colors at a time, such as red/green for Christmas, and then cycle through pairs of colors. This utility allows you to do that by creating an output palette that shifts through sections of the input over time.

To set up the utility, you feed it a input [palette](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Basics), a [pattern](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Basics) with order you want the colors to blend (this can be created automatically), and the number of colors you want in the output palette, and the utility will create a palette that cycles through your input palette colors according to the pattern.

The output palette of the utility is named `sliderPalette`.

You can use it in your effects like:

```C++
//Sets an effect's palette to your palette slider's output palette
//Note that this assumes that the effect's "palette" var is a pointer (true in most effects)
//So we need to pass the palette slider's palette by address (using the "&")
yourEffect.palette = &yourPaletteSlider.sliderPalette;
```
You can also pass `&yourPaletteSlider.sliderPalette` as part of the effect's constructor.

### Sliding Modes:
There are two modes of shifting through palette colors, using a "single shift", and shifting the whole palette length (controlled by `singleShift`):
* When single shifting:
  
  The palette colors all follow the same pattern, with each one being offset from the others. For example, if I had a palette of {red, green, blue, orange} and a slider palette of length 2 (assume the pattern is just the palette in order). The first set of slider palette colors would be {red, green} transitioning to {green, blue} then to {blue, orange}, etc. So each color follows the one after it. 
  
  Think of it like you're sliding a window along the palette, each color moves into the window, and out of it one at a time.

* When shifting the whole palette length:

  The palette colors transition as a full group, with each color targeting the color that is a palette length away from it. Using the same example palettes from the single shifting: the slider palette would transition as {red, green} to {blue, orange} then back to {red, green}, transitioning in pairs. If the slider palette were length 3, it would go {red, green, blue} -> {orange, red, green} -> {blue, orange, red}. The target color is 3 away from the starting color.
  
  Think of this like you're taking snapshots of the palette, picking a new set of colors for each snapshot.

Note that you can switch between shifting modes freely during run time.

### Other Notes:

* The utility always loops, wrapping around the input palette.

* You can use a custom [pattern](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Basics) to "re-order" your input palette's colors. For example, with a palette of { red, green, blue } and a pattern of {0, 2, 1} the utility would treat the palette as being { red, blue, green }. Note that the pattern is optional, if it is omitted, a pattern matching the order of the palette will be created for you.

* You can have the blending pause either at the beginning or end of each blend, with a configurable pause time, `pauseTime`. When paused, the palettes will not be blended, giving you time to reflect/absorb the current palette (and effect) colors, before cycling to a new palette. 

* You cannot change the length of the slider palette without resetting the utility (it needs have its memory checked and possibly reallocated). If you do need to change the length on the fly, you can initialize the palette with the highest length you want, and then manually reduce its `length`. This ensures that your palette always has enough memory. You'll also need to call `setPaletteAsPattern()` or manually adjust your pattern. Note that this is an advanced and possibly dangerous technique, you should read the [Memory Management](https://github.com/AlbertGBarber/PixelSpork/wiki/Effects-Advanced#managing-dynamic-memory-and-fragmentation) wiki entry first.

## Example Calls: 
```PHP
PaletteSliderPS paletteSlider(cybPnkPal_PS, 2, true, false, 0, 20, 80);
/*  Creates a slider palette of length 2, using the cybPnkPal_PS palette as the target palette.
    The pattern will match the order of the cybPnkPal_PS palette.
    The colors will be cycled in singles (see single shift explanation above).
    The utility will pause the blend after each blend is finished (startPaused is false).
    The pause time is 0ms.
    Each blend will take 20 blend steps with 80ms between each step. */

uint8_t pattern_arr = {0, 2, 1};
patternPS pattern = {pattern_arr, SIZE(pattern_arr), SIZE(pattern_arr)};

PaletteSliderPS paletteSlider(cybPnkPal_PS, pattern, 2, false, true, 3000, 20, 80);
/*  Creates a slider palette of length 2, using the cybPnkPal_PS palette as the target palette.
    The pattern will match the "pattern" above.
    The colors will be cycled in whole palette lengths (see single shift explanation above)
    so the palette will blend from {0, 2} to {1, 0} to {2, 1} back to {0, 2}
    The utility will start paused (startPaused is true), and pause for 3000ms, before blending. 
    Each blend will take 20 blend steps with 80ms between each step. */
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

* bool **[active]()** (default true) -- If false, the utility/effect will be disabled (updates() will be ignored). See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `active` entry for more details.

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
  void setPatternAsPattern(patternPS &inputPattern, uint16_t colorLength, uint16_t spacing);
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