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

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/ColorWipeSeg.gif" alt="Color Wipe Seg">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Wipe-(Seg)">Color Wipe (Seg)</a></h4></td>
<td>Color wipes segments pixel by pixel. Many options for looping in different ways. <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Samples#color-wipe-seg-1">Loop Settings.</a></td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/ColorWipeSLSeg.gif" alt="Color Wipe Seg Line or Seg">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Wipe-(Seg-Line-or-Seg)">Color Wipe (Seg Line or Seg)</a></h4></td>
<td>Color wipes whole segment lines or segments. Many options for looping in different ways. <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Samples#color-wipe-seg-line-or-seg-1">Loop Settings.</a></td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/CrossFadeCycle.gif" alt="Cross-fade Cycle">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Cross-Fade-Cycle">Cross-fade Cycle</a></h4></td>
<td>Fades whole segment set through colors. Looks much better IRL. Options for choosing colors at random.</td>
<td>No</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/DissolveSL.gif" alt="Dissolve (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Dissolve-(Seg-Line)">Dissolve (Seg Line)</a></h4></td>
<td>Lots of options for how the next colors are chosen.</td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/Draw%20PatternSLSeg.PNG" alt="Draw Pattern (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Draw-Pattern-(Seg-Line-or-Seg)">Draw Pattern (Seg Line)</a></h4></td>
<td>Draws a static pattern. Can be drawn across whole segments, segment lines, or individual pixels. Color length and spacing are customizable. May work well with a blending palette.</td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/EdgeBurstSL.gif" alt="Edge Burst (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Edge-Burst-(Seg-Line)">Edge Burst (Seg Line)</a></h4></td>
<td>Based on the <a href="https://electromage.com/patterns">Pixel Blaze</a> pattern of the same name. Shown in rainbow mode, but supports palettes as well. Options for setting or randomizing the wave start point.</td>
<td>No</td>
</tr>

<tr align="center">
<td>
<div>Twinkle Mode 0</div>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/FairyLightsSLSeg_0.gif" alt="Fairy Lights (Seg Line or Seg) Mode 0">
<div>Twinkle Mode 1</div>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/FairyLightsSLSeg_1.gif" alt="Fairy Lights (Seg Line or Seg) Mode 1">
<div>Twinkle Mode 2</div>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/FairyLightsSLSeg_2.gif" alt="Fairy Lights (Seg Line or Seg) Mode 2">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Fairy-Lights-(Seg-Line-or-Seg)">Fairy Lights (Seg Line or Seg)</a></h4></td>
<td>Shown in 1D, but supports 2D along whole segments or segment lines. Multiple twinkling modes (all displayed).</td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/Fire2012Seg.gif" alt="Fire (Seg)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Fire2012-(Seg)">Fire2012 (Seg)</a> and <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Fire2012-(Seg-Line)">Fire2012 (Seg Line)</a></h4></td>
<td>Segment version show, line version draws fires along each segment line. Supports custom palettes, shown using the firePal_PS built-in palette.</td>
<td>No</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/FirefliesSL.gif" alt="Fireflies (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Fireflies-(Seg-Line)">Fireflies (Seg Line)</a></h4></td>
<td>Randomly moving particles that fade in and out. Shown in 1D, but supports 2D. Supports palettes, but shown using a single color, CRGB(222, 144, 9).</td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/Fireworks.gif" alt="Fireworks (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Fireworks">Fireworks (Seg Line)</a></h4></td>
<td>1D only. Lots of options for controlling size, speed, etc of the "fireworks".</td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/GlimmerSL.gif" alt="Glimmer (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Glimmer-(Seg-Line)">Glimmer (Seg Line)</a></h4></td>
<td>Random groups of pixels that fade in and out. Looks better IRL.</td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/GradientCycleSL.gif" alt="Gradient Cycle (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Gradient-Cycle-(Seg-Line)">Gradient Cycle (Seg Line)</a> and <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Gradient-Cycle-Fast-(Seg-Line)">Fast version</a></h4></td>
<td>Cycles gradients across the segment set. Looks MUCH better IRL. Fast version is less CPU intensive, but has restrictions.</td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
<div>Scan Mode 0</div>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/LarsonScannerSL.gif" alt="Larson Scanner Mode 0">
<div>Scan Mode 2</div>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/LarsonScannerSL_2.gif" alt="Larson Scanner Mode 2">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Larson-Scanner-(Seg-Line)">Larson Scanner (Seg Line)</a></h4></td>
<td>Replicates various classic "scanners", like Cylon, Kitt, etc. Modes 0 and 1 shown in CRGB::Red. Supports only a single color. Fading trails are MUCH nicer IRL.</td>
<td>Yes<a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Samples#larson-scanner-color-mode-support">*</a></td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/Lava.gif" alt="Lava">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Lava">Lava</a></h4></td>
<td>1D only (but still looks 2D). Looks great IRL! Shown using default lava palette, but supports general palettes and has a rainbow mode. Quite customizable.</td>
<td>No</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/Noise16.gif" alt="Noise16">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Noise16">Noise16</a></h4></td>
<td>General noise playground based on the noise effects by <a href="https://github.com/atuline/FastLED-Demos/blob/master/noise16_3/noise16_3.ino">Andrew Tuline.</a> 1D only. Very customizable, but can be tricky to get a specific look.</td>
<td>No</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/NoiseGradSL.gif" alt="Noise Gradient (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Noise-Gradient-(Seg-Line)">Noise Gradient (Seg Line)</a></h4></td>
<td>Draws palette color gradients using noise. Lots of options.</td>
<td>For BG</td>
</tr>

</table>

## Effect Sample Notes:

### Color Wipe (Seg):

`colorWipeSeg.setUpLoop(true, false, true, false, false, false, false);` was used to create the loop.

### Color Wipe (Seg Line or Seg):

`colorWipeSL.setUpLoop(true, 2, false, 1, true, false, false, false, false);` was used to create the loop.

### Larson Scanner Color Mode Support:

The Larson Scanner effect uses an instance of the [Particles](https://github.com/AlbertGBarber/PixelSpork/wiki/Particles-(Seg-Line)) effect. Particles supports color modes, but they are not set directly in the Larson Scanner effect. 

