## Overview:

> Jump to [color mode list](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes#the-color-modes).

Color modes are a special setting included in many effects. They replace the effect's colors with either a rainbow or custom gradient. See the video below for an example of an effect using a color mode. 

<video here>

Before continuing, you should be familiar with [Segment Sets](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics).

The rainbow/custom gradient can be set to extend across the effect's segment set in four directions:

* Linearly across all the LEDs in the segment set, so that the rainbow gradient starts at the first LED and ends at the last.

* Radially, so that each whole segment is a single color. For the rings shown in the video above, each ring would be a separate color from the rainbow.

* Linearly, but using segment lines, so that each line is a single color, this is used in the video above. 

* With time (4D?), so that the whole segment set is a single color, but that color cycles through the rainbow over time.

Color modes work best for segment sets with multiple segments because you have more options for 2D gradients. For segment sets with a single segment, you can really only use a linear or time-based gradient (radial and gradients along segment lines will look the same as time based or linear gradients). 

The gradient direction/type is set in each effect, while the length of the gradient is set in each segment set. This was done to minimize the number of variables in each effect. 

### The segment set length settings are:

* `gradLenVal` -- The gradient length for linear gradients. Defaults to the number of LEDs in the segment set.

* `gradSegVal` -- The gradient length for radial gradients. Defaults to the number of segments in the segment set.

* `gradLineVal` -- The gradient length for linear segment lines gradients. Defaults to the length of the number of lines in the segment set (ie the length of the longest segment)

The defaults of each of these settings are set so that one whole rainbow fits across the segment set. You can reset to the defaults at anytime by calling: `yourSegmentSet.resetGradVals();`

Gradients can have any positive length you wish, up to 65535. For example, lets say your segment set is has 50 LEDs, but you set its `gradLenVal` to 100. This means that only half the rainbow gradient would show up on the set, while setting it to 25 would make two rainbows. You can change the position of the gradient using gradient offsets (see Shifting Gradients Over Time below).

You can also change the rainbow's [HSV](https://github.com/FastLED/FastLED/wiki/FastLED-HSV-Colors) saturation and value via the `rainbowSatur` and `rainbowVal` in the segment set. Both are defaulted to 255 for a full strength rainbow. 

### For the time varying gradient:

* `*offsetRate` and `offsetRateOrig` (default 30ms) -- `offsetRate` is the speed, in ms, at which the time-based gradient changes color. Note that offset rate is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect), by default it is bound to `offsetRateOrig`. Note that 256 steps will be used for the rainbow/gradient. 

### You can change all gradient settings in the segment set, for example: 

    yourSegmentSet.gradLineVal = 50; //Changes the gradLenVal (the gradient length for the linear gradient) to 50
    yourSegmentSet.offsetRateOrig = 60; //Changes the offsetRate for the time-based gradient to 60ms

## The Color Modes:

There are 10 different color modes in total (5 unique modes doubled up for both rainbow and custom gradients). Each effect can use any color mode (if supported), although, as stated above, the length of each color mode gradient is tied to the effect's segment set. 

Note that the modes come in pairs. Each pair does the same type of gradient, but the higher mode value will use the segment set's custom gradient palette for the colors (more on that [below](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes#custom-gradients)).

### Color Mode list:

* **0** (default) -- No rainbow gradient is used; the effect uses colors as normal.

* **1 or 6** -- The rainbow/gradient is spread across all _pixels_ in the segment set. Uses the set's `gradLenVal` for length.

* **2 or 7** -- The rainbow/gradient is spread across all _segments_ in the set (each segment will be a single color). Uses the set's `gradSegVal` for length.

* **3 or 8** -- The rainbow/gradient is spread across all _segment lines_ in the set (each segment line will be a single color). Uses the set's `gradLineVal` for length.

* **4 or 9** -- A single color that cycles through the rainbow or gradient at the segment set's `offsetRate`. Note that 256 steps are used for the rainbow/gradient.

* **5 or 10** -- Same as mode 4 & 9, but the direction of the gradient is reversed.

***

To set the color mode for an effect, you change its `colorMode` variable:

    yourEffect.colorMode = 1; //Change the colorMode to 1

Some effects also have a `bgColorMode` setting. This is exactly the same as the `colorMode`, but is applied to the effect's background pixels. 

Each effect's wiki page will state if it supports colorModes. 

## Custom Gradients:

You also have the option of using a palette to create a custom gradient. Like with the gradient lengths, the gradient palette, `gradPalette`, is part of the segment set. As with other effect palettes, `gradPalette` is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#2-object-pointers-within-effect-such-as-palettes-patterns-etc), by default, it is bound to `paletteTemp` within the segment set. 

Gradient lengths (`gradLenVal`, `gradLineVal`, `gradSegVal`) apply just as they do for rainbow gradients, with gradient transitioning through the whole palette across the gradient length. 

Note that using custom gradients is more computationally heavy than using rainbow gradients. 

## Gradient Limits:

In PixelSpork and FastLED, a rainbow contains a maximum of 256 unique colors, so extending the gradient lengths past 255 will start to "stretch out" the rainbow into areas where colors don't change. For example, setting `gradLenVal` to 510 (double 255) will stretch each rainbow color to occupy two pixels. 

Custom gradients can have more than 256 unique colors depending on how many colors they have and how different the colors are. By default, custom gradients are given 256 gradient steps, just like rainbows. These are spread equally between all the colors in the palette, so each color will have  gradient of `256 / (number of colors in the palette)` steps. In my experience, 20+ gradient steps per color looks fine, so 256 should be enough for palettes with up to 13 colors (13 ~= 256/20). You can change the number of gradient steps by adjusting the segment set's `gradOffsetMax` (default 256) setting. **This only applies to custom gradients!** 

## Shifting Gradients Over Time:

Each segment set has a `gradOffset` variable (default value of 0). This sets a constant offset for rainbows and gradients by changing what gradient step each pixel is on. For rainbows there are 256 gradient steps, while the number of steps for custom gradients is set by `gradOffsetMax` (default 256) (see gradient limits above). For example, to shift a gradient half-way along your segment set, you would set `gradOffset` to 128 (256/2) for rainbows or `gradOffsetMax/2` for custom gradients. This changes the first pixel to have a gradient step of 128, the next, 129, etc. The gradient steps cycle back to 0 once they hit the final step, which causes the gradient to wrap. 

By itself, `gradOffset` is only marginally useful. However, by varying it with time, you can create a flashy moving rainbow/gradient. 

> Note that this doesn't apply to the time-based modes: 4, 5, 9, 10. 

Setting `runOffset` in your segment set to `true` will set your gradient to move at the segment set's 'offsetRate` (see notes in overview). By default, the gradient will move positively along your segment set, this can be changed by using `offsetDirect` in the segment set (`true` is positive, `false` is negative). 

The gradients are updated whenever an effect is updated (if it's using a color mode other than 0). This is great because you get cool shifting rainbows for very little extra code, but you can only shift gradients at the same rate as your effect updates. Most of the time that's fine, but occasionally you might want to speed up your gradients. 

To increase gradient speed you can:

* Change `offsetStep` (default 3, min 1, max 255) -- `offsetStep` controls how many steps `gradOffset` is increased by when it updates. Larger values make your gradient move faster. 

* Use the [Segment Offset Cycler](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Offset-Cycler) utility class -- 
