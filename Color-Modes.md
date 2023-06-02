## Overview:

Color modes are a special setting included in many effects. They replace the effect's colors with either a rainbow or custom gradient. See the video below for an example of an effect using a color mode. 


Before continuing, you should be familiar with [Segment Sets](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics).

The rainbow/custom gradient can be set to extend across the effect's segment set in four directions:

* Linearly across all the LEDs in the segment set, so that the rainbow starts at the first LED and ends at the last.
* Radially, so that each whole segment is a single color. For the rings shown in the video above, each ring would be a separate color from the rainbow.
* Linearly, but using segment lines, so that each line is a single color, this is used in the video above. 
* With time (4D?), so that the whole segment set is a single color, but that color cycles through the rainbow over time.

Color modes work best for segment sets with multiple segments because you have more options for 2D gradients. For segment sets with a single segment, you can really only use linear or time-based gradients (radial and gradients along segment lines will look the same as time based or linear gradients). 

The gradient direction is set in each effect, while the length of the gradient is set in each segment set. This was done to minimze the number of variables in each effect. The segment set length settings are:



## The Color Modes:

## Custom Gradients: