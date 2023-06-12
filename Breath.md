See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

## Description:
Classic breathing/heartbeat effect. The segment set slowly fades between a main color and a background color. The effect is set to use multiple colors based on a given pattern and palette. The effect will cycle through the colors with each "breath". There are also a few random color modes and a rainbow mode (more on those below).

Based on code by found [ldirko](https://www.reddit.com/user/ldirko/) code found here: https://pastebin.com/gqxUnmMa

The background color is a pointer so you can bind it to an external variable. By default it is bound to `bgColorOrig`. See [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect) and [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) for more details..

The speed of the breathing is set by `breathFreq`. I've set this to be a pointer like the effect update rate. So you can bind it externally. By default the `breathFreq` will be bound to `breathFreqOrig`, so change that if you want to change the speed directly. See [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect).

I recommend a `breathFreq` between 5 and 20, otherwise it gets quite slow.

Your update rate should not be too much more than your breathing freq, or the effect will look choppy.

You can also set how far the breath fades by setting `maxBreath` (default 255) to mimic more of a pulse kind of look by preventing the breath from fading all the way to the background. Note that this works best when using a single color, otherwise the effect will look "jumpy" since colors will change without fully fading.

Note that you can change variables freely while the effect is running.

Does not work with [colorModes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes).

#### `randModes` (uint8_t):
  * 0: Colors will be chosen in order from the pattern (not random)
  * 1: Colors will be chosen completely at random
  * 2: Colors will be chosen randomly from the palette (not allowing repeats)
  * 3: Colors will be chosen randomly from the palette (allowing repeats)
  * 4: Colors will be from the rainbow (the hue is offset by `rainbowRate` each time a color is chosen)

## Example Calls: 
``` C
    uint8_t pattern_arr = {0, 1, 2};
    patternPS pattern = {pattern_arr, SIZE(pattern_arr)};

    BreathPS breath(mainSegments, pattern, cybPnkPal, 0, 10, 50);
    //Does a breathing cycle using the colors from the cybPnkPal, following the pattern above
    //The background is blank
    //The breathFreq is 10, the effect updates at 50ms

    BreathPS breath(mainSegments, cybPnkPal, 0, 5, 50);
    //Does a breathing cycle using the colors from cybPnkPal in order
    //The background is blank
    //The breathFreq is 5, the effect updates at 50ms

    BreathPS breath(mainSegments, CRGB::Red, CRGB::Blue, 200, 5, 50);
    //Does a breathing cycle in red only
    //The background is blue
    //The maximum fade amount is capped at 200
    //The breathFreq is 5, the effect updates at 50ms

    BreathPS breath(mainSegments, 0, 25, 10, 50);
    //Does a breathing cycle using a rainbow
    //The background is blank
    //The rainbow hue advances 25 steps with each breath
    //(the rainbowRate is how the rainbow's color changes with each breath, out of 255)
    //The breathFreq is 10, the effect updates at 50ms
```

## Constructor Definitions:
``` C
     //Constructor for using a pattern and palette
     BreathPS( SegmentSet &SegSet, patternPS &Pattern, palettePS &Palette, CRGB BgColor, uint8_t BreathFreq, uint16_t Rate );

     //Constructor for using palette as pattern
     BreathPS( SegmentSet &SegSet, palettePS &Palette, CRGB BgColor, uint8_t BreathFreq, uint16_t Rate );

     //Constructor for a single color breath (pass in 0 as the color to trigger randMode 2, fully random)
     BreathPS( SegmentSet &SegSet, CRGB color, CRGB BgColor, uint8_t MaxBreath, uint8_t BreathFreq, uint16_t Rate ); 

     //Constructor for rainbow mode
     BreathPS( SegmentSet &SegSet, CRGB BgColor, uint8_t RainbowRate, uint8_t BreathFreq, uint16_t Rate );
```
## Constructor Inputs:

* palettePS **[palette]()** (optional, see constructors) -- The set of colors the effect will use. See [palettes](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Basics). It is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect).

* patternPS **[pattern]()** (optional, see constructors) -- The color pattern the effect will use. See [patterns](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Basics). It is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect).

* CRGB **[color]()** (optional, see constructors) -- Will do the breathing in a single color. 
                                         Note that the color will be placed in a palette called `paletteTemp`.
                                         If you pass in 0 as the color then the effect will switch to `randMode` 1 (full random).

* uint8_t **[maxBreath]()** (optional, default 255) -- How far the breath color will fade towards the background. Only used as a constructor input when creating a single color breath. Using lower than 255 with multiple colors causes the colors to jump with each breath. **Must be** greater than `minBreath` (default 60, see other settings below).

* uint8_t **[rainbowRate]()** (optional, default 20) -- How the rainbow's color changes with each breath, out of 255.
                                         Only used for the rainbow `randColor` mode (4).

* CRGB **[bgColor]()** -- The color that the breaths will fade to (usually blank). See `bgColorOrig` below for more info. 

* uint8_t **[breathFreq]()** -- The speed of the breathing, between 5 and 20 works well. It is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect)

* uint16_t **[rate]()** -- Update rate (ms). See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) for more. It is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect).

## Class Functions:
* void **[setPaletteAsPattern()]()** -- Sets the effect pattern to match the current effect palette. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) for more. 

* void **[reset()]()** -- Restarts the effect. Note that the effect may start mid breath after resetting.

* void **[update()]()** -- Updates the effect.

## Other Settings:
* CRGB **[bgColorOrig]()** -- The default target of the effect's `bgColor` pointer variable. Will be set to the passed in `bgColor` from the constructor. See [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect) and [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) for more details.

* uint8_t **[randMode]()** (default 0, unless set by a constructor) -- see mode notes above.

* uint8_t **[minBreath]()** (default 60, min 0) -- The minimum breath fade amount. Should be less than `maxBreath` (see constructors above). 60 was taken from the original code by ldirko.

* uint8_t **[breathFreqOrig]()** -- The default target of the effect's `breathFreq` pointer variable.
                      Will be set to the passed in `breathFreq` from the constructor.
                      (see `breathFreq` notes above).

* uint8_t **[breathEndOffset]()** (default 5) -- The brightness threshold difference from `maxBreath` for changing breath colors,
                                   shouldn't need to change this, see comments in update() function.

* uint8_t **[rainbowSat]()** (default 255) -- The saturation of the rainbow mode.

* uint8_t **[rainbowVal]()** (default 255) -- The value of the rainbow mode (as part of setting the rainbow color).

## Reference Vars:

* uint16_t **[breathCount]()** -- The number of breath cycles we've gone through.
