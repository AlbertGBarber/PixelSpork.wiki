> Jump to the [Effect Sample Gifs](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Samples#effect-samples).

## Overview
This page shows an example of each effect in action and some quick reference info for each. 

All the effects will be run on the same 2D segment set, consisting of 60 LEDs split into two equal segments (rows), formed into a 2x30 matrix. While the LEDs are physically connected in serpentine order, matching the images below, the segments will be oriented in the same direction, so that they mirror one another. 

<table align="center">
<tr>
<td align="center"><h3>Segment Set Layout (LEDs are in white)</h3></td>
<td align="center"><h3>Segment Set Layout with Numbers</h3></td>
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

### Notes:

* The effect samples were captured using live pixel data with the aid of [Screen To Gif](https://www.screentogif.com/) and my fork of [NeoPill](https://github.com/AlbertGBarber/NeoPill_Expanded) (originally by [Randy Elwin](https://github.com/relwin)). While the software does a good job of representing the effects, it cannot replicate the "glow" of the pixels and looses a lot of color depth, so _**effects will look substantially better in real life**_, particularly those that have fading or transitioning colors.

* Unless otherwise noted, any 2D capable effects will use the segment set above as is. Any 1D effects, or samples treating the segment set as 1D will be called out. 

* Unless otherwise noted, if possible, effects will use the built-in [cybPnkPal_PS](https://github.com/AlbertGBarber/PixelSpork/wiki/Built-in-Palettes#palette-list) palette (magenta-yellow-teal).

* Some effects come in pairs, with one version configured to draw along segment lines and one on whole segments, such as [Fire2012 (Seg)](https://github.com/AlbertGBarber/PixelSpork/wiki/Fire2012-(Seg)) and [Fire2012 (Seg Line)](https://github.com/AlbertGBarber/PixelSpork/wiki/Fire2012-(Seg-Line)). For such effects, I'll show the segment line version only. 

* Some effects have "fast" and "non-fast" versions. As their outputs are equivalent, I'll only show the non-fast variant.

* Many effects are highly customizable. In some cases I may include multiple samples of an effect to help better demonstrate its capabilities. 

## Effect Samples:

<table align="center">
<tr align="center">
<td><b><u>Effect Sample</u></b></td>
<td><b><u>Effect Name</u></b></td>
<td><b><u>Notes</u></b></td>
<td><b><u>Supports </u><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes)">Color Modes</a>?</b></td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/Breath.gif" alt="Breath">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Breath">Breath</a></h4></td>
<td>Multiple modes for cycling colors, including a rainbow mode.</td>
<td>No</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/BreathEyeSL.gif" alt="Breath Eye">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Breath-Eye-(Seg-Line)">Breath Eye (Seg Line)</a></h4></td>
<td>Options for setting or randomizing the "eye" location, size, etc. Multiple modes for cycling colors, including a rainbow mode.</td>
<td>No</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/ColorMeltSL.gif" alt="Color Melt">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Melt-(Seg-Line)">Color Melt (Seg Line)</a></h4></td>
<td>Based on the <a href="https://electromage.com/patterns">Pixel Blaze</a> pattern of the same name. Shown in rainbow mode, but supports palettes as well. Looks much more fluid IRL.</td>
<td>No</td>
</tr>

<tr align="center">
<td>
<div>1</div>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/ColorModeFill_1.gif" alt="Color Mode Fill 1">
<div>2</div>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/ColorModeFill_2.gif" alt="Color Mode Fill 2">
<div>3</div>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/ColorModeFill_3.gif" alt="Color Mode Fill 3">
<div>4</div>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/ColorModeFill_4.gif" alt="Color Mode Fill 4">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Mode-Fill-(Seg-Line-or-Seg)">Color Mode Fill</a></h4></td>
<td>Shown using <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes">color modes</a> 1 to 4. Ignore the slight glitches in the gifs, all segment lines/segments transition as solid colors. For mode 2, a "gradSegVal" of 5 was used.</td>
<td>Yes</td>
</tr>

</table>