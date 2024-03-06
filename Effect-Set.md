See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

## Description:
This utility allows you to group and manage a set of effects and/or utilities (calling updates, setting a run time, etc). Specifically, updating the utility updates all of the grouped effects and utilities, reducing the tediousness of updating them individually. Also integrates with the [Effect Set Fader](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Set-Fader) utility for streamlining effect transitions.

See the [Effect Set code example](https://github.com/AlbertGBarber/PixelSpork/wiki/Cycling-Using-EffectSets) for a working implementation of an effect set.

### Creating An Effect Set and Array Example:
Say I have a [Palette Blender](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Blender) utility and a [Streamer (Seg Line)](https://github.com/AlbertGBarber/PixelSpork/wiki/Streamer-(Seg-Line)) effect. Also say that I am using the Palette Blender's blended palette for the colors in the Streamer effect, so that the shift over time. I'd like to use an effect set to group the effect and utility so I can update them together.

To make things a little more complicated the Palette Blender and Streamer are created differently:
The Palette Blender, named "PB", is created with a direct variable (not a pointer) like:
```C++
//<Before Arduino setup()>
//Create a palette blender instance named "PB".
PaletteBlenderPS PB(firePalBlue_PS, firePal_PS true, 30, 100);
//Note that the palette's I've picked don't matter, so I just used some pre-made ones
```

While the Streamer is created dynamically with a pointer (`strem`) using `new` (See [Temporary Effects)](https://github.com/AlbertGBarber/PixelSpork/wiki/Temporary-Effects)):
```C++
//<Before Arduino setup()>
//create a pointer for our streamer effect, we'll create the effect instance dynamically during runtime.
StreamerSL *strem; 

//<In Arduino loop()>
//<some logic to prevent the Streamer from being re-created every loop> (see example on Temporary Effects wiki page)
//Create the streamer instance dynamically using "new", using the blend palette as a input.
strem = new StreamerSL(mainSegments, PB.blendPalette, 1, 2, 0, 30, 20);
```
    
Before we can add the effect and utility to an effect set, we need to create an array to store them:
```C++
EffectBasePS *effArray[2] = {nullptr, nullptr};
//Note that the array is an array of pointers to effects/utils.
```
All effect sets require an effect array -- this is how the effects are grouped together. In the example above, thearray is length 2; one space for the Palette Blender and the Streamer. 

Note that the effect array is an array of [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers) to effects. This mainly changes how you add effects to the array (as I'll show below), but is useful to know. Also note that we initialize the array with `nullptr`'s, which is a safety measure to prevent crashes. The effect set is programmed to automatically skip over any `nullptr` array entries.

Now we need to add the Streamer and Palette Blender to the array:

```C++
//<<in the Arduino setup() function>>
//Because the Palette Blender is a direct variable, we add it to the array via its address (using "&"):
effArray[0] = &PB;

//Because the Streamer variable is already a pointer, we can add it to the array directly:
effArray[1] = strem;
```


    For a full example of this in code see <EffectGroup example in the library>

    To manage the effect and util, you'd probably want to put the array into an EffectGroup.
    Examples of setting one up are shown below:

### Updating Effects:
To update the utility's effects, call the effect set's `update()` function. Effects/utils will be updated in order matching their placement in the utility's effect array (see "Creating an Effect Array" below) so if you have multiple effects on one segment, make sure the order is correct to prevent overwriting the wrong effect. The first time you call the update function, the "started" flag will be set, and a start time (ms) will be recorded.

### Setting A Run Time:
You can set a fixed run time for the utility using `runtime`. After the run time is reached the effects/utils will not be updated and the utility's `done` flag will be set. So you can run effect(s) for a fixed time, and then stop, allowing you to switch in new effects and reset, or do whatever.

You can also set the effects to run continuously either by setting the `infinite` setting to true, or by passing 0 as the `runTime` in the utility constructor.

Destructing Effects: 
    I've designed the the general way to operate the library is that you create/destroy effects on the fly.
    This helps keep memory usage down, since you don't need to every effect's variables all at once.
    EffectSet is designed with this in mind, and includes functions for destructing the effects in the group
    and setting new effects. 

    However, you probably don't want to destruct and re-create your utils 
    (since things like faders, palette blending, etc can be used across multiple effects)
    So, to make it easy to avoid destructing your utils, I've added a effectDestLimit, which limits
    the you to only destructing items AT and above the effectDestLimit index in the array.
    For example:
    If the effectDestLimit is 2 and the number of effects in the array is 5 -> [0, 1, 2, 3, 4]
    then effects/utils at indexes 2, 3, and 4 will be destructed, while those at 0 and 1 will not.

    destructEffsAftLim() is the function to call to destruct the effects using the limit.
    There are also other destructor functions (see below)

Notes:
    To allow multiple effects to be held in the array, they all inherit from (and have the type of) EffectBasePS.
    So if you access any effects via the effect array, you'll only be able to access the vars listed in EffectBasePS.h
    Ie if you effect has a var called "fillBg" you won't be able to access it from here b/c "fillBg" is not in EffectBasePS.
    Instead you'll need a pointer of the same type as your effect:
    Ie if your effect is FireworksPS, you'll need a pointer like FireworksPS *yourPointer, which you manage yourself.

    The length of the effectSet array, this is public so you can do shenanigans,
    like only having a single array for all your effects, but manipulating the "length" 
    so that you only use part of it at one time
    Ie if you some times have 5 effects/utils, mostly only have 2, you could make an array
    of length 5, but change the length in the set to 2 as needed.

    If you want to create an effect array on the fly do:
    effArray = new EffectBasePS*[<<numEffects>>];
    You should initialize the array members to nullptr's at first.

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