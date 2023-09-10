## Overview: 

In this example we'll go over how to create 2D Segment Sets and how they work with effects. Note that this example builds on the previous examples in the "Starter Guide" at the top of the right-hand wiki sidebar, so I won't be going over anything that's already been covered in a previous example. 

In the example, we'll create two different 2D Segment Sets by virtually splitting the strip into multiple sections. We'll use the 2D version of the "Rainbow Cycle" effect from the previous "Basic Setup" example, but we'll swap between the two segment sets periodically. This will change how the effect is drawn on the strip.

## What are 2D Segment Sets?

Simply put, any Segment Set with more that one Segment will be treated as sudo 2D matrix, with the Segments acting as the matrix rows. For instance, in this example, we will split your LED strip in half, creating a Segment for each half. When we form the two Segments into a Segment Set, we are actually forming matrix with dimensions "2 x (NUM_LEDs/2)" (rows x columns, NUM_LEDs is your strip length). However, unlike a strict matrix, Segment Sets don't need to have equal length Segments. In other words, we could create a Segment Set where we have one Segment that is 1/2 the strip length, and two Segments that are 1/4 the strip length. The code automatically maps from the longer Segments into the shorter ones so that effects line up. Overall, this allows you to easily create virtual 2D shapes by simply organizing sets of LEDs as you see them IRL, without having to squeeze them into a perfectly even matrix.

Most effects are automatically setup to handle 2D Segment Sets, and will be 2D if given a 2D Segment Set. You can quickly check how an effect handles 2D by looking at its tags in the "Effect List" in right-hand wiki sidebar. You can read the specifics [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Basics#effect-naming-conventions), but basically any effect with a **Seg Line** or **Seg** tag will be 2D. Most effects draw using "Seg Lines", which means the effect draws along the Segment Set's matrix "columns" (lines), usually using a single color per column. 

You can read more about 2D Segment Sets [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics#how-are-segment-sets-2d).

## The Segment Sets in this Example:

In this example we'll be creating two 2D Segment Sets: one where we split your strip into two equal halves, and a second where we split the strip into one half Segment and two quarter Segments. Note that, to get the most from this example, (if possible) you should fold your strip in half, so that it makes a "2 x (NUM_LEDs/2)" matrix. I know that won't be possible with every strip of LEDs, so I'll try to describe the outputs as best I can so that you can contextualize what you're seeing. If your strip is already in a 2D shape, such as a disc, square, etc, I encourage you to try to form it into a 2D Segment Set and test it in this example. 

> Note that if your strip has an odd number of LEDs, the Segment Sets below will omit the final LED, leaving it blank. 

### Segment Set One: Two halves:

The code below defines our first Segment Set, which splits the strip into two equal halves. When we run our RainbowCycle effect on this Set, it will be mirrored on the halves. If you have your strip arranged like a matrix, the effect will shift a rainbow across the matrix. 

```C
//The first half of the strip, setup using a continuous section that starts at 0, and is NUM_LEDS/2 long
const PROGMEM segmentSecCont halfSec0[] = { {0, NUM_LEDS / 2} };
SegmentPS halfSeg0 = { halfSec0, SIZE(halfSec0), true };

//The second half of the strip, setup using a continuous section that starts at NUM_LEDS/2 and is NUM_LEDS/2 long
const PROGMEM segmentSecCont halfSec1[] = { {NUM_LEDS / 2, NUM_LEDS / 2} };
//Note that we specify the direction of the segment to be false, this mirrors the segment from halfSeg0 above
SegmentPS halfSeg1 = { halfSec1, SIZE(halfSec1), false };

//Create the segment set using both segments (named halfSegSet)
SegmentPS *halfSegs_arr[] = { &halfSeg0, &halfSeg1 };
SegmentSetPS halfSegsSet(leds, NUM_LEDS, halfSegs_arr, SIZE(halfSegs_arr));
```

Hopefully the code above is easy enough to follow, but in words: the Segment Set, named "halfSegsSet", is formed from two Segments, each having one Section that is half the strip. The first Segment starts at 0, and runs `NUM_LEDs/2`, where `NUM_LEDs` is your strip's length. The second Segment starts at `NUM_LEDs/2` and runs `NUM_LEDs/2`, to the end of the strip. Note that the second Segment is opposite in direction (set by the `false` flag in the Segment definition) from the first Segment. This will reverse the direction of the rainbow effect on the second Segment, so that it ends in the center of the strip, "mirroring" the effect.

### Segment Set Two: A half and two quarters: