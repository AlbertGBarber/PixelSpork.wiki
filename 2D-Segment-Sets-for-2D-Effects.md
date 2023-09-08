## Overview: 

In this example we'll go over how to create 2D Segment Sets and how they work with effects. Note that this example builds on the previous examples in the "Starter Guide" at the top of the right-hand wiki sidebar, so it won't be going over anything that's already been covered in a previous example. 

In the example, we'll create two different 2D Segment Sets by virtually splitting the strip into multiple sections. We'll use the 2D version of the "Rainbow Cycle" effect from the previous "Basic Setup" example, but we'll swap between the two segment sets periodically. This will change how the effect is drawn on the strip.

## What are 2D Segment Sets?

Simply put, any Segment Set with more that one Segment will be treated as sudo 2D matrix where the Segments for the matrix rows. 