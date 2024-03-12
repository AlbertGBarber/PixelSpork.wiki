See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

## Description:
Similar to the classic [breathing/heartbeat effect](https://github.com/AlbertGBarber/PixelSpork/wiki/Breath) where segment set slowly fades between a main color and a background color. But instead of the whole segment set being one color, a gradient is used from a central point. This creates something akin to a robotic glowing eye that fades in and out. Other than that, the effect is largely identical to [BreathPS](https://github.com/AlbertGBarber/PixelSpork/wiki/Breath). 

* You can set the eye's center position and how large it is.
* The effect is set to use multiple colors based on a given pattern and palette.
* The effect will cycle through the colors with each "breath".
* There are also a few random color modes and a rainbow mode (more on those below).

Note that the effect uses segment lines, so the eye will be 2d for a set with multiple segments.

The speed of the breathing is set by `breathFreq`. I've set this to be a pointer like the effect update rate. So you can bind it externally.  By default the `breathFreq` will be bound to `breathFreqOrig`, so change that if you want to change the speed directly. See [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect).

I recommend a `breathFreq` between 5 and 20, otherwise it gets quite slow.

Your update rate should not be too much more than your breathing freq, or the effect will look choppy.

You can also set how far the eye fades by setting `maxBreath` (default 255) to mimic more of a pulse kind of look by preventing the eye from fading all the way to the background. Note that this works best when using a single color with a fixed eye position, otherwise the effect will look "jumpy" since colors will change without fully fading. If you use a random eye position, be sure to set `fillBG` to true to clear out the previous eye fade.

Note that you can change variables freely while the effect is running.

Does not work with [colorModes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes).

### Eye Sizing and Position:
The eye is made of a center point and two "arms" sprouting from each side. The two arms fade to the background at their ends, while the center eye is fully bright (up to the current breath value). You can set the center point with `eyePos`, the center point size with `eyeCenterSize` (the actual center size will be double the value), and the arm length with `eyeHalfSize`. The `eyePos` can be set to be chosen randomly after every fade, making the eye jump around. If it's not chosen randomly, the `eyePos` will be defaulted to the center point of the longest segment. The `centerEyeSize` will be defaulted to 1/8 the `eyeHalfSize` (see `init()` in the code), which seemed to look good in my tests.

* Note that the total size of the eye is `eyeHalfSize * 2` (the arms always start from the eye center pos, so they will be overlapped if the `eyeCenterSize` is > 0)

You can also have the `eyeHalfSize` be set randomly for each eye cycle by setting `randEyeSize` true and setting a maximum `eyeHalfSize` by setting `eyeHalfSizeMax` (which is defaulted to `eyeHalfSize` on `init()`). The eyes will have a random size from `eyeHalfSize` to `eyeHalfSizeMax`.

You can either have the eye wrap or end if it runs off either end of the segment set. 

#### `randMode`'s (uint8_t) (default 0, unless set by a constructor):
* 0: Colors will be chosen in order from the pattern (not random).
* 1: Colors will be chosen completely at random.
* 2: Colors will be chosen randomly from the pattern (not allowing repeats).
* 3: Colors will be chosen randomly from the pattern (allowing repeats).
* 4: Colors will be from the rainbow (the hue is offset by `hueRate` each time a color is chosen).

### Eye Arm Fading:
By default, the eye arms dim quickly in a non-linear fashion. This makes the eye "head / center" brighter and standout more, which, in my opinion, looks better then just using a linear fade. You can control the linearity of the arm fades using the `dimPow` setting. A default of 80 is used in this effect. `dimPow` is borrowed from the particle based effects; you can read the `dimPow` notes in [Particle Utils](https://github.com/AlbertGBarber/PixelSpork/wiki/Particle-Utils#dimpow-int8_t)) for more.

## Example Calls: 
```PHP
uint8_t pattern_arr = {0, 2, 1};
patternPS pattern = {pattern_arr, SIZE(pattern_arr), SIZE(pattern_arr)};

BreathEyeSL breathEye(mainSegments, pattern, cybPnkPal_PS, 0, 10, true, true, 10, 50);
/* Does a breathing cycle using the colors from the cybPnkPal_PS palette, following the pattern above
   The background is blank
   The eyeHalfSize is 10, the eye wraps, and the eye position will be set randomly for each cycle.
   The breathFreq is 10, the effect updates at 50ms */

BreathEyeSL breathEye(mainSegments, cybPnkPal_PS, 0, 8, true, false, 5, 50);
/* Does a breathing cycle using the colors from the cybPnkPal_PS palette in order
   The background is blank
   The eyeHalfSize is 8, the eye wraps,
   The eye position will be fixed (defaulting to the center point of the longest segment),
   The breathFreq is 5, the effect updates at 50ms */

BreathEyeSL breathEye(mainSegments, CRGB::Red, CRGB::Blue, 200, 10, false, true, 5, 50);
/* Does a breathing cycle in red only
   The background is blue
   The maximum fade amount is capped at 200
   The eyeHalfSize is 10, the eye does not wrap, and the eye position will be set randomly for each cycle.
   The breathFreq is 5, the effect updates at 50ms */

BreathEyeSL breathEye(mainSegments, 0, 25, 5, true, true, 10, 50);
/* Does a breathing cycle using a rainbow
   The background is blank
   The rainbow hue advances 25 steps with each breath
   (the hueRate is how the rainbow's color changes with each breath, out of 255)
   The eyeHalfSize is 5, the eye wraps, and the eye position will be set randomly for each cycle.
   The breathFreq is 10, the effect updates at 50ms */
```

## Constructor Definitions:
```C++
//Constructor for using a pattern and palette
BreathEyeSL(SegmentSetPS &SegSet, patternPS &Pattern, palettePS &Palette, CRGB BgColor, uint16_t EyeHalfSize, 
            bool Wrap, bool RandEyePos, uint8_t BreathFreq, uint16_t Rate);

//Constructor for using palette as pattern
BreathEyeSL(SegmentSetPS &SegSet, palettePS &Palette, CRGB BgColor, uint16_t EyeHalfSize, bool Wrap, 
            bool RandEyePos, uint8_t BreathFreq, uint16_t Rate);

//Constructor for a single color breath (pass in 0 as the color to trigger randMode 2, fully random)
BreathEyeSL(SegmentSetPS &SegSet, CRGB color, CRGB BgColor, uint8_t MaxBreath, uint16_t EyeHalfSize, bool Wrap, 
            bool RandEyePos, uint8_t BreathFreq, uint16_t Rate); 

//Constructor for rainbow mode
BreathEyeSL(SegmentSetPS &SegSet, CRGB BgColor, uint8_t HueRate, uint16_t EyeHalfSize, bool Wrap, bool RandEyePos,
            uint8_t BreathFreq, uint16_t Rate);
```
## Constructor Inputs:

* SegmentSetPS* **[segSet]()** -- The Segment Set the effect will draw on. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `segSet` entry for more details.

* palettePS* **[palette]()** (optional, see constructors) -- The set of colors the effect will use. See [palettes](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Basics). It is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect). See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `palette` entry for more details.

* patternPS* **[pattern]()** (optional, see constructors) -- The color pattern the effect will use. See [patterns](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Basics). It is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect). See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `pattern` entry for more details.

* CRGB **[color]()** (optional, see constructors) -- Will do the breathing in a single color. Note that the color will be placed in a palette called `paletteTemp`. If you pass in 0 as the color then the effect will switch to `randMode` 1 (full random).

* uint8_t **[maxBreath]()** (optional, default 255) -- How far the breath color will fade towards the background. Only used as a constructor input when creating a single color breath. Using lower than 255 with multiple colors causes the colors to jump with each breath. **Must be** greater than `minBreath` (default 60, see other settings below).

* uint8_t **[hueRate]()** (optional, default 20) -- How the rainbow's color changes with each breath, out of 255.
                                          Only used for the rainbow `randColor` mode (4).

* CRGB* **[bgColor]()** -- The color used for background pixels. Is a pointer, allowing you to bind it to an external color. By default it's bound the effect's local, `bgColorOrig` color. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `bgColor` entry for more details.

* uint16_t **[eyeHalfSize]()** -- How long each arm of the eye is (see effect description above).

* bool **[wrap]()**` -- If the eye wraps or is cut off at either end of the segment set.

* bool **[randEyePos]()** -- If the eye position is chosen randomly each cycle (if not, it will default to the center point of the longest segment).

* uint8_t* **[breathFreq]()** -- The speed of the breathing, between 5 and 20 works well. It is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect)

* uint16_t* **[rate]()** -- Update rate (ms). Is a pointer, allowing you to bind it to an external variable. By default it's bound the effect's local variable, `rateOrig`. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `rate` entry for more. 

## Other Settings:

* uint16_t **[eyePos]()** -- The center position of the eye, defaulted to the center of the longest segment.

* uint16_t **[eyeHalfSizeMax]()** (default to `eyeHalfSize`) -- The upper limit of the `eyeHalfSize`, only used if `randEyeSize` is set to true.

* uint16_t **[eyeCenterSize]()** (default 1/8 of the `eyeHalfSize`) -- The size of the center eye portion (see description above).

* int8_t **[dimPow]()** (default 80, min -127, max 127) -- Adjusts the rate of dimming for the trails (see Fading notes in Intro)..

* bool **[randEyeSize]()** -- If true then the eyeHalfSize will be randomized between `eyeHalfSize` and `eyeHalfSizeMax` for each cycle.

* bool **[fillBg]()** (default false) -- If true, then all pixels will be re-colored with each update(), rather than just drawing those that have changed. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `fillBg` entry for more details.

* uint8_t **[randMode]()** (default 0, unless set by a constructor) -- See `randMode` notes in intro.

* uint8_t **[minBreath]()** (default 60, min 0) -- The minimum breath fade amount. Should be less than `maxBreath` (see constructors above). 60 was taken from the original code by ldirko.

* uint8_t **[breathFreqOrig]()** -- The default target of the effect's `breathFreq` pointer variable. Will be set to the passed in `breathFreq` from the constructor. (see `breathFreq` notes above).

* uint8_t **[breathEndOffset]()** (default 5) -- The brightness threshold difference from `maxBreath` for changing breath colors, shouldn't need to change this, see comments in update() function in the code.

* uint8_t **[sat]()** (default 255) -- HSV saturation value for rainbow mode. See [Common Vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) "sat and hue" entry for more.

* uint8_t **[val]()** (default 255) -- HSV "value" value for rainbow mode. See [Common Vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) "sat and hue" entry for more.

* bool **[showNow]()** (default true) -- Controls if the effect "draws" during each update cycle by calling `FastLED.show()`. Common to all effects. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `showNow` entry for more details.

## Class Functions:

* ```C++
  void setPaletteAsPattern();
  ```
  Sets the effect pattern to match the current effect palette. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) for more. 

* ```C++
  void reset();
  ```
  Restarts the effect. Note that the effect may start mid breath after resetting.
  
* ```C++
  void update();
  ```
  Updates the effect.

## Reference Vars:

* uint16_t **[breathCount]()** -- The number of breath cycles we've gone through. Does not have a capped value.