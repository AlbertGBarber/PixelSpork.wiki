## Overview: 

In this example we'll go over how to create 2D Segment Sets and how they work with effects. Note that this example builds on the previous examples in the "Starter Guide" at the top of the right-hand wiki sidebar, so I won't be going over anything that's already been covered in a previous example. 

In the example, we'll create two different 2D Segment Sets by virtually splitting the strip into multiple sections. We'll use the 2D version of the "Rainbow Cycle" effect from the previous "Basic Setup" example, but we'll swap between the two segment sets periodically. This will change how the effect is drawn on the strip.

## What are 2D Segment Sets?

Simply put, any Segment Set with more that one Segment will be treated as sudo 2D matrix, with the Segments acting as the matrix rows. For instance, in this example, we will split your LED strip in half, creating a Segment for each half. When we form the two Segments into a Segment Set, we are actually forming matrix with dimensions "2 x (NUM_LEDs/2)" (rows x columns, NUM_LEDs is your strip length). However, unlike a strict matrix, Segment Sets don't need to have equal length Segments. In other words, we could create a Segment Set where we have one Segment that is 1/2 the strip length, and two Segments that are 1/4 the strip length. The code automatically maps from the longer Segments into the shorter ones so that effects line up. Overall, this allows you to easily create virtual 2D shapes by simply organizing sets of LEDs as you see them IRL, without having to squeeze them into a perfectly even matrix.

Most effects are automatically setup to handle 2D Segment Sets, and will be 2D if given a 2D Segment Set. You can quickly check how an effect handles 2D by looking at its tags in the "Effect List" in right-hand wiki sidebar. You can read the specifics [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Basics#effect-naming-conventions), but basically any effect with a **Seg Line** or **Seg** tag will be 2D. Most effects draw using "Seg Lines", which means the effect draws along the Segment Set's matrix "columns" (lines), usually using a single color per column. 

You can read more about 2D Segment Sets [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics#how-are-segment-sets-2d).

## The Segment Sets in this Example:





