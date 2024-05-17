> Jump to the [Effect Sample Gifs](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Samples#effect-samples-warning-contains-flashing-lights).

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

* The effect samples were captured using live pixel data with the aid of [Screen To Gif](https://www.screentogif.com/) and my fork of [NeoPill](https://github.com/AlbertGBarber/NeoPill_Expanded) (originally by [Randy Elwin](https://github.com/relwin)). While the software does a good job of representing the effects, it cannot replicate the "glow" of the pixels, loosing a lot of color "depth", so _**effects will look substantially better in real life**_, particularly those that have fading or transitioning colors. Likewise, your own display settings also effect the samples' appreances.

* Unless otherwise noted, any 2D capable effects will use the segment set above as is. Any 1D effects, or samples treating the segment set as 1D will be called out. 

* Unless otherwise noted, if possible, effects will use the built-in [cybPnkPal_PS](https://github.com/AlbertGBarber/PixelSpork/wiki/Built-in-Palettes#palette-list) palette (magenta-yellow-teal).

* Some effects come in pairs, with one version configured to draw along segment lines and one on whole segments, such as [Fire2012 (Seg)](https://github.com/AlbertGBarber/PixelSpork/wiki/Fire2012-(Seg)) and [Fire2012 (Seg Line)](https://github.com/AlbertGBarber/PixelSpork/wiki/Fire2012-(Seg-Line)). For such effects, I'll show the segment line version only. 

* Some effects have "fast" and "non-fast" versions. As their outputs are equivalent, I'll only show the non-fast variant.

* Many effects are highly customizable. In some cases I may include multiple samples of an effect to help better demonstrate its capabilities. 

## Effect Samples: (WARNING: Contains Flashing Lights)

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
<td>Shown using <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes">color modes</a> 1 to 4. Ignore the slight glitches in the gifs, all segment lines/segments transition as solid colors. <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Samples#color-mode-fill-notes">Config notes.</a></td>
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
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/Draw%20PatternSLSeg.PNG" alt="Draw Pattern (Seg Line or Seg)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Draw-Pattern-(Seg-Line-or-Seg)">Draw Pattern (Seg Line or Seg)</a></h4></td>
<td>Draws a static pattern. Can be drawn across whole segments, segment lines, or individual pixels. 

Color length and spacing are customizable. May work well with a blending palette.</td>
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
<td>No</td>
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
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/NoiseSL.gif" alt="Noise (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Noise-(Seg-Line)">Noise (Seg Line)</a></h4></td>
<td>A 2D noise playground, producing spots of color that shift and morph across the segment set. Lots of options, including a rainbow mode. Looks MUCH better in IRL, and works well in 1D.</td>
<td>For BG</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/NoiseGradSL.gif" alt="Noise Gradient (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Noise-Gradient-(Seg-Line)">Noise Gradient (Seg Line)</a></h4></td>
<td>Draws palette color gradients using noise. Lots of options. Looks MUCH better in IRL.</td>
<td>For BG</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/NoiseWavesSL.gif" alt="Noise Waves (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Noise-Waves-(Seg-Line)">Noise Waves (Seg Line)</a></h4></td>
<td>Waves of palette colors and brightness that grow and shrink using noise. Looks MUCH better in IRL.</td>
<td>For BG</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/Pacifica.gif" alt="Pacifica">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Pacifica">Pacifica</a></h4></td>
<td>Port of FastLED's <a href="https://github.com/FastLED/FastLED/blob/master/examples/Pacifica/Pacifica.ino">Pacifica</a> effect. 1D only. Has a much nicer teal-blue mix IRL.</td>
<td>No</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/PacificaHueSL.gif" alt="Pacifica Hue (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Pacifica-Hue-(Seg-Line)">Pacifica Hue (Seg Line)</a></h4></td>
<td>2D and multi-hue version of the Pacifica effect. Shown cycling through hues, but can be locked to a specific color.</td>
<td>No</td>
</tr>

<tr align="center">
<td>
<div>Using Rear Trails</div>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/ParticlesSL.gif" alt="Particles 0">
<div>No Trails</div>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/ParticlesSL_2.gif" alt="Particles 1">
<div>Both Infinite and No Trails</div>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/ParticlesSL_3.gif" alt="Particles 2">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Particles-(Seg-Line)">Particles</a></h4></td>
<td>General particle drawing effect. Shown in 1D. Multiple trail options. Particles can be individually configured or randomized. Trail fading looks MUCH better IRL.</td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/PatternShifterSL.gif" alt="Pattern Shifter (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Shifter-(Seg-Line)">Pattern Shifter (Seg Line)</a> and <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Shifter-(Seg)">Pattern Shifter (Seg)</a></h4></td>
<td>Moves custom patterns either along segments or segment lines (segment line version shown). Patterns are 2D and fully user defined. See <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Samples#pattern-shifter-pattern">here</a> for the shift pattern used.</td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/PlasmaSL.gif" alt="Plasma (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Plasma-(Seg-Line)">Plasma (Seg Line)</a></h4></td>
<td>Blended palette color waves that shift over time. Based on the code by <a href="https://github.com/atuline/FastLED-Demos/blob/master/PlasmaSL/PlasmaSL.ino">Andrew Tuline</a></td>
<td>No</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/PoliceStrobeSL.gif" alt="Police Strobe">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Police-Strobe-(Seg-Line-or-Seg)">Police Strobe (Seg Line or Seg)</a></h4></td>
<td>A strobe to mimic police lights. Multiple strobe modes avalible. Options for using dual colors (shown) or a palette.</td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/PrideWPalSL.gif" alt="Pride With Pal (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Pride-With-Pal-(Seg-Line)">Pride With Pal (Seg Line)</a> and <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Wipe-(Seg)">Pride With Pal 2 (Seg Line)</a></h4></td>
<td>Ported versions of <a href="https://github.com/FastLED/FastLED/blob/master/examples/Pride2015/Pride2015.ino">Pride2015</a> adapted for 2D and palettes (shown in rainbow mode). 


In Pride With Pal 2 the colors move orthogonal to the original effect. This cannot be well represented on the two segment sample, but looks like <a href="https://imgur.com/pBlXfo7">this effect</a> (credit to Jason Coon for the inspiration!)</td>
<td>No</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/RainbowCycle.gif" alt="Rainbow Cycle">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Rainbow-Cycle">Rainbow Cycle</a></h4></td>
<td>A very simple, but classic effect. A good place to start. Configurable rainbow length.</td>
<td>No</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/RainbowCycleSLSeg.gif" alt="Rainbow Cycle (Seg Line or Seg)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Rainbow-Cycle-(Seg-Line-or-Seg)">Rainbow Cycle (Seg Line or Seg)</a></h4></td>
<td>2D version of the Rainbow Cycle effect. Can be configured to draw along segments or segment lines.</td>
<td>No</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/RainbowFontsSL.gif" alt="Rainbow Fonts (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Rainbow-Fonts-(Seg-Line)">Rainbow Fonts (Seg Line)</a></h4></td>
<td>Based on the <a href="https://electromage.com/patterns">Pixel Blaze</a> pattern of the same name. Rainbow waves that grow and shrink. Mostly the same as the original effect, but adapted for 2D. More smooth IRL.</td>
<td>No</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/RainSeg.gif" alt="Rain (Seg)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Rain-(Seg)">Rain (Seg)</a> and <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Rain-(Seg-Line)">Rain (Seg Line)</a></h4></td>
<td>Falling rain drops that either fall along segment lines or segments (segments version shown). Multiple trail options. Fading trails look much better IRL.</td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/RollingWavesSL.gif" alt="Rolling Waves (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Rolling-Waves-(Seg-Line)">Rolling Waves (Seg Line)</a> and <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Rolling-Waves-Fast-(Seg-Line)">Fast version</a></h4></td>
<td>Cycles waves across the strip. Leading, trailing, and double wave options. Looks MUCH better IRL, with clearer fades. Fast version is less CPU intensive, but has restrictions.</td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/ScannerSL.gif" alt="Scanner (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Scanner-(Seg-Line)">Scanner (Seg Line)</a></h4></td>
<td>Creates a set of "scanner" waves. Lots of options for trails, configuring wave start positions, color swapping, bouncing, etc.</td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/SegWaves.gif" alt="Segment Waves">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Waves-(Seg)">Segment Waves</a> and <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Waves-Fast-(Seg)">its fast version</a></h4></td>
<td>Lengths of color that smoothly move across whole segments, like <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Samples#streamer-seg-line-and-its-fast-version" >Streamer</a> but for segments.</td>
<td>Yes<a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Samples#segement-waves-color-mode-restrictions">*</a></td>
</tr>

<tr align="center">
<td>
<div>Shift Mode 0</div>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/ShiftingSeaSL_Mode0.gif" alt="Shifting Sea (Seg Line) Mode 0">
<div>Shift Mode 1</div>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/ShiftingSeaSL_Mode1.gif" alt="Shifting Sea (Seg Line) Mode 1">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Shifting-Sea-(Seg-Line)">Shifting Sea (Seg Line)</a></h4></td>
<td>Creates a sea of changing colors by blending each segment line through the palette colors. 

The lines can be given a random offset (mode 0), or a limit range (mode 1). Also has a rainbow mode.

Looks MUCH better IRL.</td>
<td>No</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/ShimmerSL.gif" alt="Shimmer (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Shimmer-(Seg-Line)">Shimmer (Seg Line)</a></h4></td>
<td>Randomly dims each pixel or segment line (configurable). Shown in CRGB::Red for clarity, but is palette compatible.</td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/SoftTwinkleSL.gif" alt="Soft Twinkle (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Soft-Twinkle-(Seg-Line)">Soft Twinkle (Seg Line)</a></h4></td>
<td>A very simple effect that mimics classic white incandescent Christmas lights that gently twinkle on/off. Color is fixed. Shown in 1D.</td>
<td>No</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/StreamerSL.gif" alt="Streamer (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Streamer-(Seg-Line)">Streamer (Seg Line)</a> and <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Streamer-Fast-(Seg-Line)">its fast version</a></td>
<td>Lengths of color that smoothly move across segment lines.</td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
<div>A Simple Strobe</div>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/StrobeSLSeg.gif" alt="Strobe (Seg Line or Seg)">
<div>More Complex</div>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/StrobeSLSeg_2.gif" alt="Strobe (Seg Line or Seg) 2">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Strobe-(Seg-Line-or-Seg)">Strobe (Seg Line or Seg)</a></h4></td>
<td>A 2D strobing effect with a lot of options, and multiple modes. See <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Samples#strobe-sample-config">here</a> for second sample config.</td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/TheaterChaseSL.gif" alt="Theater Chase (Seg Line)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Theater-Chase-(Seg-Line)">Theater Chase (Seg Line)</a></h4></td>
<td>A simpler version of <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Samples#streamer-seg-line-and-its-fast-version">Streamer</a>. Customizable color lengths and spacing, but only supports one color at a time.</td>
<td>Yes</td>
</tr>

<tr align="center">
<td>
<div>Twinkle<div>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/TwinkleSL.gif" alt="Twinkle (Seg Line)">
<div>Twinkle 2 in 2D</div>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/Twinkle2SLSeg.gif" alt="Twinkle2 (Seg Line or Seg)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Twinkle-(Seg-Line)">Twinkle (Seg Line)</a>, <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Twinkle-Fast-(Seg-Line)">its fast version</a>, 

and 

<a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Twinkle-2-(Seg-Line-or-Seg)">Twinkle 2</a>.</td>
<td>Shown in 1D. Randomly fades pixels in and out using a configurable number of steps. Twinkle 2 is a more advanced version of the effect, with more customization, and can use single pixels, segment lines, or whole segments.</td>
<td>Yes<a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Samples#twinkle-2-color-mode-restrictions">*</a></td>
</tr>

<tr align="center">
<td>
   <img align="center" width="80%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/XmasLightsSLSeg.gif" alt="Xmas Lights (Seg Line or Seg)">
</td>
<td><h4><a href="https://github.com/AlbertGBarber/PixelSpork/wiki/XmasLights-(Seg-Line-or-Seg)">Xmas Lights (Seg Line or Seg)</a></h4></td>
<td>Mimics classic colored twinkling Christmas Lights by drawing a pattern of colors and toggling random pixels on/off. Can be drawn on segment lines, whole segments, or in 1D. Configurable pattern, twinkle color, density, etc.</td>
<td>Yes</td>
</tr>

</table>

## Effect Sample Notes:

### Color Mode Fill Notes:
The segment set was configured to shift the color mode gradient using the following setup:

```C++
mainSegments.runOffset = true;
mainSegments.gradSegVal = 5;
mainSegments.offsetRateOrig = 80;
```

### Color Wipe (Seg):

`colorWipeSeg.setUpLoop(true, false, true, false, false, false, false);` was used to create the loop.

### Color Wipe (Seg Line or Seg):

`colorWipeSL.setUpLoop(true, 2, false, 1, true, false, false, false, false);` was used to create the loop.

### Larson Scanner Color Mode Support:

The Larson Scanner effect uses an instance of the [Particles](https://github.com/AlbertGBarber/PixelSpork/wiki/Particles-(Seg-Line)) effect. Particles supports color modes, but they are not set directly in the Larson Scanner effect. 

### Pattern Shifter Pattern:
The following shift pattern was used for the Pattern Shifter sample:

```C++
uint16_t wavePattern_arr[(2 + 2) * 6] = { //<--(<<how long each "row"is>>) * <<number of rows>>
    0, 2,    0, 255,
    2, 4,    1, 255,
    4, 6,    2, 255,
    6, 8,   255, 2,
    8, 10,  255, 1,
    10, 12, 255, 0,
};

shiftPatternPS wavePattern(mainSegments, mainSegments.numSegs, wavePattern_arr, SIZE(wavePattern_arr));
```

### Segement Waves Color Mode Restrictions:

The effect is only compatible with Color Modes 2, 4, 5, 7, 9, and 10. 

### Strobe Sample Config:

The following settings were applied to the strobe effect to produce the second sample:

```C++
strobe.sMode3Freq = 3;
strobe.randMode = 2;
strobe.alternate = true; 
strobe.fillBg = false;
strobe.fillBGOnPause = false; 
```

### Twinkle 2 Color Mode Restrictions:

When twinkling whole segments, the [Twinkle 2](https://github.com/AlbertGBarber/PixelSpork/wiki/Twinkle-2-(Seg-Line-or-Seg)) effect is not compatible with Color Modes 1, 6, 2, 7, 3, 8. (No restrictions if twinkling segment lines or individual pixels. 
