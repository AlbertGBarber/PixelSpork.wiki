## Overview:

Color modes are a special setting included in many effects. They replace the effect's colors with either a rainbow or custom gradient. See the video below for an example of an effect using a color mode. 


Before continuing, you should be familiar with [Segment Sets](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics).

The rainbow/custom gradient can be set to extend across the effect's segment set in four directions:

* Linearly across all the LEDs in the segment set, so that the rainbow gradient starts at the first LED and ends at the last.

* Radially, so that each whole segment is a single color. For the rings shown in the video above, each ring would be a separate color from the rainbow.

* Linearly, but using segment lines, so that each line is a single color, this is used in the video above. 

* With time (4D?), so that the whole segment set is a single color, but that color cycles through the rainbow over time.

Color modes work best for segment sets with multiple segments because you have more options for 2D gradients. For segment sets with a single segment, you can really only use a linear or time-based gradient (radial and gradients along segment lines will look the same as time based or linear gradients). 

The gradient direction/type is set in each effect, while the length of the gradient is set in each segment set. This was done to minimize the number of variables in each effect. The segment set length settings are:

* `gradLenVal` -- The gradient length for linear gradients. Defaults to the number of LEDs in the segment set.

* `gradSegVal` -- The gradient length for radial gradients. Defaults to the number of segments in the segment set.

* `gradLineVal` -- The gradient length for linear segment lines gradients. Defaults to the length of the number of lines in the segment set (ie the length of the longest segment)

The defaults of each of these settings are set so that one whole rainbow fits across the segment set. 

For the time varying gradient:

* `*offsetRate` and `offsetRateOrig` (default 30ms) -- `offsetRate` is the speed, in ms, at which the time-based gradient changes color. Note that offset rate is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect), by default it is bound to `offsetRateOrig`.

You can change these settings in the segment set, for example, 

    yourSegmentSet.gradLineVal = 50; //Changes the gradLenVal (the gradient length for the linear gradient) to 50
    yourSegmentSet.offsetRateOrig = 60; //Changes the offsetRate for the time-based gradient to 60ms

The gradients can have any positive length you wish, up to 65535. However, in PixelSpork and FastLED, a rainbow contains a maximum of 255 unique colors, so extending the gradient lengths past 255 will start to "stretch" rainbow out into areas where the color doesn't change. 

## The Color Modes:

## Custom Gradients:

## Moving Gradients: