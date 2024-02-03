See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

## Description:

The goal of the effect is to fade a random set of pixels in and out, between a color, `glimmerColor` and the background,
choosing different pixels for each fade. (Note that the background color is the dominant color in the effect).

Each pixel fades a random amount towards `glimmerColor`, but all pixels fade together (their fades finish at the same time). The fade amounts are customizable a min and max fade amount, `fadeMin` and `fadeMax`.

The effect can be set so that one or two sets of pixels are fading in/out at any one time. With one set, the pixels are faded in then out before choosing a new set, while with two sets, one set is faded in while the other is faded out. Controlled by the `twoPixelSets` setting.

#### `twoPixelSets` (bool):

* true -- Two sets of pixels will be fading at once, with one set fading in while the other is fading out.

* false -- Only one set of pixels will be faded at a time, with the set being fully faded in then out before a new set is picked.

#### `lineMode` (bool):
The effect is adapted to work on segment lines for 2D use, but has a 1D operating mode controlled by the bool, `lineMode`.

* true (default) -- The effect will use whole segment lines for fading.

* false -- The effect will use individual pixels for fading, which is useful for using multi-segment color modes, while still only glimmering individual pixels.

Both `glimmerColor` and `bgColor` are pointers, so you can bind them to external color vars. See Constructor Inputs below for more.

Supports [color modes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) for both the glimmer and background colors.

You can change most settings on the fly, with the exception to the number of fading pixels, `numGlims`, and the `twoPixelSets` setting.

Note that the effect needs a pair of uint16_t and uint8_t arrays. With one set of pixels, the array lengths are the number of fading pixels, but with two sets fading, the length is doubled. These arrays are allocated dynamically, so, to avoid memory fragmentation, when you create the effect, you should set `numGlims` to the maximum value you expect to use. See [Memory Management](https://github.com/AlbertGBarber/PixelSpork/wiki/Effects-Advanced#managing-dynamic-memory-and-fragmentation) for more details. 

## Example Calls: 
```PHP
GlimmerSL glimmer(mainSegments, 8, CRGB::Blue, 0, true, 10, 50);
/* Will choose 8 pixels to cycle to/from off to CRGB::Blue with a blank background
   Two sets of pixels will be faded in/out at one time, going through 10 fade steps, with 50ms between each step */

GlimmerSL glimmer(mainSegments, 10, CRGB::Blue, CRGB::Red, false, 20, 100, 255, 60);
/* Will choose 10 pixels to to cycle to/from CRGB::Red to CRGB::Blue (red is the background)
   One set of pixels will be faded in then out before a new set is chosen
   The range of the fades will be between 100 and 255, with 20 fade steps, with 60ms between each step */
```

## Constructor Definitions:
```C++
//Constructor using default fade in and out values
GlimmerSL(SegmentSetPS &SegSet, uint16_t NumGlims, CRGB GlimmerColor, CRGB BgColor, bool TwoPixelSets, 
          uint8_t FadeSteps, uint16_t Rate);

//Constructor for setting maximum fade in and out values
GlimmerSL(SegmentSetPS &SegSet, uint16_t NumGlims, CRGB GlimmerColor, CRGB BgColor, bool TwoPixelSets, 
          uint8_t FadeSteps, uint8_t FadeMin, uint8_t FadeMax, uint16_t Rate);
```
## Constructor Inputs:

* SegmentSetPS* **[segSet]()** -- The Segment Set the effect will draw on. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `segSet` entry for more details.

* uint16_t **[numGlims]()** -- The number of random pixels chosen for fading for each cycle, can be set later using `setNumGlims()`.

* CRGB* **[glimmerColor]()** -- The color the pixels will be faded towards. Like bgColor, it is a pointer, allowing you to bind it to an external color. By default it's bound the effect's local, `glimColorOrig` color. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `bgColor` entry for more details.

* CRGB* **[bgColor]()** -- The color used for background pixels. Is a pointer, allowing you to bind it to an external color. By default it's bound the effect's local, `bgColorOrig` color. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `bgColor` entry for more details.

* bool **[twoPixelSets]()** -- Sets if one or two sets of pixels will be fading in/out at once (see notes in Intro), can be set later using `setTwoSets()`.

* uint8_t **[fadeMin]()** (optional, max 255, default 50) -- The minimum amount that a pixel will fade by.

* uint8_t **[fadeMax]()** (optional, max 255, default 255) -- The maximum amount that a pixel will fade by.

* uint8_t **[fadeSteps]()** -- The number of steps it takes a pixel to fade (one step every update cycle).

* uint16_t* **[rate]()** -- Update rate (ms). Is a pointer, allowing you to bind it to an external variable. By default it's bound the effect's local variable, `rateOrig`. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `rate` entry for more. 

## Other Settings:

* uint8_t **[colorMode]()** (default 0) -- The [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) use for the glimmer pixels, also see [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `colorMode` entry for more details.

* uint8_t **[bgColorMode]()** (default 0) -- The [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) used for the background pixels, also see [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `colorMode` entry for more details.

* bool **[fillBg]()** (default false) -- If true, then all pixels will be re-colored with each update(), rather than just drawing those that have changed. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `fillBg` entry for more details.

* bool **[showNow]()** (default true) -- Controls if the effect "draws" during each update cycle by calling `FastLED.show()`. Common to all effects. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `showNow` entry for more details.

* bool **[lineMode]()** (default true) -- See notes in intro.

## Class Functions:

* ```C++
  void setNumGlims( uint16_t newNumGlims );
  ```
  Changes the number of pixels fading, will reset the effect if the new number is different from the current.

* ```C++
  void setTwoSets( bool newSetting );
  ```
  Changes the `twoPixelSets` setting (see intro notes), if different, it will reset the effect.

* ```C++
  void reset(); 
  ```
  reset() -- Resets the effect, restarting it. Fills in the background to clear any existing pixels.

* ```C++
  void update();
  ```
  Updates the effect. 

## Reference Vars:

* uint8_t **[step]()** -- Tracks the fade step we're on, max value is `fadeSteps`, is reset once a fade is finished.

* bool **[twoPixelSets]()** -- See notes in Intro, set using `setTwoSets()`.

* uint16_t **[numGlims ]()** -- The number of glimmering pixels, set using `setNumGlims()`.

## Flags:

* bool **[fadeIn]()** -- Tracks if the current set of pixels is fading in or not, for two sets, this variable will be toggled mid-cycle.

