## Overview
This page shows an example of each effect in action and some quick reference info for each. 

All the effects will be run on the same 2D segment set, consisting of 60 LEDs split into two equal rows, formed into a serpentine matrix:

<table align="center">
<tr>
<td align="center">Segment Set Layout (LEDs are in white)</td>
<td align="center">Segment Set Layout with Numbers</td>
</tr>
<tr>
<td align="center">
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Images/Effect%20Samples%20Layout.png" alt="Segment Set Layout">
</td>
<td align="center">
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Images/Effect%20Samples%20Layout%20nums.png" alt="Segment Set Layout with Numbers">
</td>
</tr>
</table>

In Code:

```PHP
//The first half of the strip, setup using a continuous section that starts at 0, and is NUM_LEDS/2 long
const PROGMEM segmentSecCont halfSec0[] = { {0, NUM_LEDS / 2} };
SegmentPS halfSeg0 = { halfSec0, SIZE(halfSec0), true };

//The second half of the strip, setup using a continuous section that starts at NUM_LEDS/2 and is NUM_LEDS/2 long
const PROGMEM segmentSecCont halfSec1[] = { {NUM_LEDS / 2, NUM_LEDS / 2} };
//Note that we specify the direction of the segment to be false, this mirrors the segment from halfSeg0 above
SegmentPS halfSeg1 = { halfSec1, SIZE(halfSec1), false };

//Create the segment set using both segments (named halfSegSet)
SegmentPS *halfSegs_arr[] = { &halfSeg0, &halfSec1};
SegmentSetPS halfSegsSet( leds, NUM_LEDS, halfSegs_arr, SIZE(halfSegs_arr) );

```

Unless otherwise noted, the effects will use the segment set above as is, drawing in 2D if able. Some effects come in pairs, with one version configured to draw along segment lines and one on whole segments, such as [Fire2012 (Seg)](https://github.com/AlbertGBarber/PixelSpork/wiki/Fire2012-(Seg)) and [Fire2012 (Seg Line)](https://github.com/AlbertGBarber/PixelSpork/wiki/Fire2012-(Seg-Line)). For such effects, I'll show the segment line version only. 

## Effect Samples: