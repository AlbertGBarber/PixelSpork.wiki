> Jump to:
  * [Color Modes List](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes#the-color-modes).
  * [Segment Set Gradient Length Settings](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes#the-segment-set-length-settings-are).
  * [Setting an Effect's Color Mode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes#setting-an-effects-color-mode).
  * [Custom Gradients](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes#custom-gradients).
  * [Gradient Length Limits](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes#gradient-length-limits).
  * [Shifting Gradients Over Time](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes#shifting-gradients-over-time).

## Overview:

Color modes are a special setting included in many effects. They replace the effect's colors with either a rainbow or custom gradient. See the images and gifs below for an example of the different color modes. You can also try out the modes yourself in the [Color Modes code example](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes-Example).

Before continuing, you should be familiar with [Segment Sets](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics).

While color modes change the colors of an effect, how the color mode gradient is displayed depends both on the effect's segment set and what color mode is chosen. Most color modes work best with a 2D segment set. 

The rainbow/custom gradient can be set to extend across the effect's segment set in four directions:

* Linearly across all the LEDs in the segment set, so that the rainbow gradient starts at the first LED and ends at the last. 

* Radially, so that each whole segment is a single color from the rainbow gradient.

* Linearly, but using segment lines, so that each line is a single color.

* With time (4D?), so that the whole segment set is a single color, but that color cycles through the rainbow over time.

The images and gifs below show the four gradient types above, as applied to the 2D Disk segment set from the [rings segment example](https://github.com/AlbertGBarber/PixelSpork/wiki/Ring-Segments-Example). Please note that these show the whole gradient. When you use a color mode with an effect, the gradient is used for the effect's colors. In other words, whenever the effect colors an LED, it will use the color from the gradient in place the normal color.

Also note that the gradients in these images look _a lot_ better in real life, the simulation cannot capture their transitions smoothly.

<table>
<tr>
<td align="center" colspan="4">Color Modes 1 to 4 on a <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Ring-Segments-Example#example-2-2d-disk">2D Disk</a> Segment Set</td>
</tr>
<tr>
<td align="center">1: Linearly Across all LEDs (Rings Spiral Inward Clockwise)</td>
<td align="center">2: Radial Gradient</td>
<td align="center">3: Linearly Across Segment Lines</td>
<td align="center">4: Gradient Varying with Time (gif)</td>
</tr>
<tr>
<td align="center">
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Images/Color%20Mode%201.PNG" alt="1: Linearly Across all LEDs">
</td>
<td align="center">
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Images/Color%20mode%202.PNG" alt="2: Radial Gradient">
</td>
<td align="center">
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Images/Color%20Mode%203.PNG" alt="3: Radial Gradient">
<td align="center">
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Color%20Modes/Color%20Modes%204%20%26%205.gif" alt="4: Changing with Time">
</td>
</table>

>Note that color modes work best for segment sets with multiple segments because you have more options for 2D gradients. For segment sets with a single segment, you can really only use a linear or time-based gradient (radial and gradients along segment lines will look the same as time based or linear gradients). 

The gradient type is set in each effect using `colorMode` (or `bgColorMode` for the background pixels), while the length of the gradient and other variables are set in each segment set. Although this helps minimize the number of variables in each effect, it does mean that if multiple effects share the same segment set, their settings will overlap. You can always create a duplicate segment set with its own settings if needed!

To re-iterate: **_While the Color Mode is set in per effect, the Color Mode's gradient settings are controlled from within the effect's Segment Set, and will be shared between all effects using the Segment Set._**

### The Segment Set Length Settings Are:

* `gradLenVal` -- The gradient length for linear gradients. Defaults to the number of LEDs in the segment set.

* `gradSegVal` -- The gradient length for radial gradients. Defaults to the number of segments in the segment set.

* `gradLineVal` -- The gradient length for linear segment lines gradients. Defaults to the length of the number of lines in the segment set (ie the length of the longest segment).

The defaults of each of these settings are set so that one whole rainbow fits across the segment set. You can reset to the default lengths at anytime by calling: `yourSegmentSet.resetGradVals();`.

Gradients can have any positive length you wish, up to 65535. For example, lets say your segment set has 50 LEDs, but you set its `gradLenVal` to 100. This means that only half the rainbow gradient would be shown. On the other hand, setting `gradLenVal` to 25 would make two rainbows. However, note that there are only a limited number of unique colors in any rainbow/gradient, increasing you gradient length past this limit will "stretch" out the gradient. See [Gradient Limits](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes#gradient-limits) below for more info.

For gradient lengths greater than the default lengths stated above, you can change the visible portion of the gradient using `gradOffset` (see [Shifting Gradients Over Time](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes#shifting-gradients-over-time) below). 

You can also change the rainbow's [HSV](https://github.com/FastLED/FastLED/wiki/FastLED-HSV-Colors) saturation and value via the `sat` and `val` in the segment set. Both are defaulted to 255, producing a fully bright rainbow. 

### For the Time Varying Gradient (4D):

* `*offsetRate` and `offsetRateOrig` (default 30ms) -- `offsetRate` is the speed, in ms, at which the time-based gradient changes color. Note that offset rate is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect), by default it is bound to `offsetRateOrig`. Note that 256 steps will be used for the rainbow/gradient. 

  > Note that the `runOffset` setting can also be used to control the speed of the transition, see [Shifting Gradients Over Time](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes#shifting-gradients-over-time).

### You Change Most Gradient Settings in the Segment Set, for Example: 
```C
yourSegmentSet.gradLineVal = 50;    //Changes the gradLenVal (the gradient length for the linear gradient) to 50
yourSegmentSet.offsetRateOrig = 60; //Changes the offsetRate for the time-based gradient to 60ms
```
For a full list of gradient settings, see the [Segment Set](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Set-Class-Notes#color-mode-settings) class wiki page.

## The Color Modes:

There are 10 different Color Modes in total (5 unique modes doubled up for both rainbow and custom gradients). Each effect can use any color mode (if supported), although, as stated above, the length of each color mode gradient is tied to the effect's segment set. 

Note that the modes come in pairs. Each pair does the same type of gradient, but the larger mode value will use the segment set's custom gradient palette for the colors (more on that [below](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes#custom-gradients)).

### Color Mode list:

* **0** (default) -- No gradient is used; the effect uses colors as normal.

* **1 or 6** -- The rainbow/gradient is spread across all _LEDs_ in the segment set. Uses the set's `gradLenVal` for length (defaults to the Segment Set's `numLeds` value).

* **2 or 7** -- The rainbow/gradient is spread across all _segments_ in the set (each segment will be a single color). Uses the set's `gradSegVal` for length (defaults to the Segment Set's `numSegs` value).

* **3 or 8** -- The rainbow/gradient is spread across all _segment lines_ in the set (each segment line will be a single color). Uses the set's `gradLineVal` for length (defaults to the Segment Set's `numLines` value).

* **4 or 9** -- A single color that cycles through the rainbow or gradient at the segment set's `offsetRate`. Note that, by default, 256 steps are used for the rainbow/gradient.

* **5 or 10** -- Same as mode 4 & 9, but the direction of the gradient is reversed.

### Setting An Effect's Color Mode:

To set the color mode for an effect, you change its `colorMode` variable:
```C
yourEffect.colorMode = 1; //Change the colorMode to 1
```
Some effects also have a `bgColorMode` setting. This is exactly the same as the `colorMode`, but is applied to the effect's background pixels. 

Each effect's wiki page will state if it supports color modes. 

## Custom Gradients:

You also have the option of using a palette to create a custom gradient. Like with the gradient lengths, the gradient palette, `gradPalette`, is part of the segment set. Similar to other effect palettes, `gradPalette` is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#2-object-pointers-within-effect-such-as-palettes-patterns-etc), by default, it is bound to the pre-built green/purple [`segDefaultPal_PS`](https://github.com/AlbertGBarber/PixelSpork/wiki/Built-in-Palettes) palette.

Gradient lengths (`gradLenVal`, `gradLineVal`, `gradSegVal`) apply just as they do for rainbow gradients, with gradient transitioning through the whole palette across the gradient length. 

Note that using custom gradients is slightly more computationally heavy than using rainbow gradients. 

## Gradient Length Limits:

In Pixel Spork and FastLED, a rainbow contains a maximum of 256 unique colors, so extending the gradient lengths past 255 will start to "stretch out" the rainbow into areas where its colors don't change. For example, setting `gradLenVal` to 510 (double 255) will stretch each rainbow color to occupy two pixels. 

Custom gradients can have more than 256 unique colors depending on how many colors their palettes have and how different the colors are. By default, custom gradients are given 256 gradient steps, just like rainbows. These are spread equally between all the colors in the palette, so each color will have a gradient of `256 / (number of colors in the palette)` steps. In my experience, 20+ gradient steps per color looks fine, so 256 should be enough for palettes with up to 13 colors (13 ~= 256/20). You can change the number of gradient steps by adjusting the segment set's `gradOffsetMax` (default 256) setting. **This only applies to custom gradients!** 

## Shifting Gradients Over Time:

Each segment set has a `gradOffset` variable (default value of 0). This sets a constant offset for rainbows and gradients by changing what gradient step each pixel is on. For rainbows there are 256 gradient steps, while the number of steps for custom gradients is set by `gradOffsetMax` (default 256) (see [Gradient Limits](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes#gradient-limits) above). For example, to shift a gradient half-way along your segment set, you would set `gradOffset` to 128 (256/2) for rainbows or `gradOffsetMax/2` for custom gradients. This changes the first pixel to have a gradient step of 128, the next pixel, 129, etc. The gradient steps cycle back to 0 once they hit the final step, which causes the gradient to wrap. 

By itself, `gradOffset` is only marginally useful. However, by varying it with time, you can create a flashy moving rainbow/gradient. Helpfully, this is already built into Pixel Spork.

Setting `runOffset` in your segment set to `true` will set your gradient to move at the segment set's `offsetRate` (see notes in [overview](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes#overview) ). By default, the gradient will move positively along your segment set, this can be changed by setting `offsetDirect = false` in the segment set (`true` is positive, `false` is negative). 

The gradients are updated whenever an effect is updated (if it's using a color mode other than 0). This is great because you get cool shifting rainbows for very little extra code, but you can only shift gradients at the same rate as your effect updates. Most of the time that's fine, but occasionally you might want to speed up your gradients using the [Segment Offset Cycler](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Offset-Cycler) utility.

**IMPORTANT**, time-based color modes: 4, 5, 9, 10 already automatically shift over time. However, they _are_ effected when `runOffset` is true as the `gradOffset` increases/decreases. Essentially this means that you can increase/decrease the speed of the modes depending on the `offsetDirect` direction, and the value of `offsetStep` (see below). This also means you can increase/decrease their speeds without just decreasing the `offsetRate` (which also requires a higher frame-rate).

Check out the gif below to see the color modes 1-4 in motion as applied to the 2D Disk segment set from the [rings segment example](https://github.com/AlbertGBarber/PixelSpork/wiki/Ring-Segments-Example). Note that the gradients in these images look _a lot_ better in real life, the simulation cannot capture their transitions smoothly.

<table align="center">
<tr>
<td align="center" colspan="4">Color Modes 1 to 4 in Motion on a <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Ring-Segments-Example#example-2-2d-disk">2D Disk</a> Segment Set</td>
</tr>
<tr>
<td align="center">Color Mode 1</td>
<td align="center">Color Mode 2</td>
<td align="center">Color Mode 3</td>
<td align="center">Color Mode 4</td>
</tr>
<tr>
<td align="center">
   <img align="center" width="70%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Color%20Modes/Color%20Mode%201%20Motion.gif" alt="Color Mode 1 Motion">
</td>
<td align="center">
   <img align="center" width="70%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Color%20Modes/Color%20Mode%202%20Motion.gif" alt="Color Mode 2 Motion">
</td>
<td align="center">
   <img align="center" width="70%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Color%20Modes/Color%20Mode%203%20Motion.gif" alt="Color Mode 3 Motion">
</td>
<td align="center">
   <img align="center" width="70%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Color%20Modes/Color%20Modes%204%20%26%205.gif" alt="Color Mode 4">
</td>
</tr>
</table>

To increase gradient speed you can:

* Change `offsetStep` (default 3, min 1, max 255) -- `offsetStep` controls how many steps `gradOffset` is increased by when it updates. Larger values make your gradient move faster. While a step value greater than 1 does make your gradient more "coarse", it _divides_ the number of steps needed to cycle through the gradient (so at 3, the number of steps is 256/3 = 85). This greatly increases how quickly a gradient cycles, which makes it easier to pair up with typical effect update rates. In practice, at low step values the extra "coarseness" isn't noticeable.

* Use the [Segment Offset Cycler](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Offset-Cycler) utility class -- A [utility class](https://github.com/AlbertGBarber/PixelSpork/wiki/Utility-Classes-Basics) whose sole purpose is to update the `gradOffset` of either a single or group of segment sets at a set rate. This is more heavy-handed than just changing the `offsetStep`, but gives you finer control, and allows you to control multiple segment sets together. 

For a full list of gradient settings, see the [Segment Set Class](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Set-Class-Notes#color-mode-settings) wiki page.