See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

## Description:

A utility effect that lights up random pixels to add "glitter" to an existing effect. The utility is specifically built to run on the same segment set as another effect and includes several mechanisms to help sync the effects.

Supports [color modes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) for the glitter colors.

**Warning!** The utility never removes any glitter, it assumes that the partnered effect will wipe any old glittering pixels out when it updates (you many need to turn on `fillBg` in your effect). This may clash with various "fast" effects, and any effects that rely on reading or adding pixel colors. Test any effects before assuming it works.

Note that the utility uses an uint16_t array sized to the number of glitter particles, `glitterNum`. It is allocated dynamically, so, to avoid memory fragmentation, when you create the effect, you should set `glitterNum` to the maximum value you expect to use. See [Memory Management](https://github.com/AlbertGBarber/PixelSpork/wiki/Effects-Advanced#managing-dynamic-memory-and-fragmentation) for more details. 

### Update Rate Syncing:

The utility has two rates: the `glitterRate` and the overall update `rate`. The `glitterRate` controls how often the glittering pixels change,
while the `rate` sets how often the glitter pixels are re-drawn. In practice, you bind your effect's update rate and the utility's `rate` to be the same, so that the effect and the utility draw at the same time, preventing them from over-writing each other. Meanwhile, you use `glitterRate` to control the look of the glitter. 

For example, lets say have an effect that updates every 100ms, and we want to add glitter, spawning it every 1000ms. The utility's `rate` would be 100ms, the same as the effect's, so that the glitter would be re-drawn in sync with the effect. Meanwhile, our `glitterRate` would be 1000ms, controlling how often the glitter pixels change location.

Note that the utility assumes that the glitter spawn rate is slower or equal to the effect's update rate. If `glitterRate` is the faster, then it will keep filling the segment set with glitter.

Both `glitterRate` and `rate` are pointers like in other effects, so you can bind them externally. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `rate` entry for more.

To keep the glitter change rate consistent, it may be helpful to make it a multiple of your effect's rate. For example, if your effect's rate is 80, glitter rates could be 160, 240, 320, etc. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `showNow` entry for more details.

### Updating and Showing:

Note that glitter does call show() like all other effects. 

To prevent the glitter from being written over, the glitter should be added to your segment set last. 
This means that the glitter should be always be updated AFTER your effects. You should also 
set the other effect's "showNow" variable to false so that only glitter actually shows():

ie your update setup should be:

yorEffect.update(); <---- with showNow = false;
glitter.update(); <---- showNow = true, so the pixels are displayed.

### Modes:
There are two  glitter modes:
    0: All the glitter particles get new locations each update
    1: The glitter particles are replaced one by one when new locations at each update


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