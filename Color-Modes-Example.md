## Intro:

In this example we'll go over Color Modes, a special setting in many effects that allows you to substitute a rainbow or custom gradient in place of the effect's normal colors. Note that this example builds on the previous examples in the "Starter Guide" at the top of the right-hand wiki sidebar, so I won't be going over anything that's already been covered in a previous example.

In the example, we'll cycle through the rainbow Color Modes (1-4), using a [Color Mode Fill](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Mode-Fill-(Seg-Line-or-Seg)) effect to draw the Color Mode on the whole strip. Once we've cycled through each Color Mode, we'll switch to a [Theater Chase](https://github.com/AlbertGBarber/PixelSpork/wiki/Theater-Chase-(Seg-Line)) effect to show how Color Modes interact with effects. To properly show all the Color Modes, we need a 2D Segment Set. To many sure the example works with any strip, we'll create a Segment Set with 4 "rows" by splitting the strip into 4 equal Segments. Note that if you already have a 2D layout and Segment Set for your LEDs, I encourage you to use it in place of the 4 row Set because it will probably look better. 

Note that to understand each Color Mode, you'll want to have a good understanding of [Segment Sets](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics), specifically the difference between Segments and Segment Lines.

## Color Modes:

Color modes are a special setting included in many effects. They replace the effect's colors with either a rainbow or custom gradient. Allowing you to create rainbow effects without any extra work.

To set an effect's Color Mode you would:
```C
<yourEffectName>.colorMode = <a Color mode number>;
```
Color modes are designed to interact directly with 2D Segment Sets, with each mode spreading the rainbow across the Segment Set in a different orientation. So how a rainbow looks, will depend on the effect's Segment Set layout and settings. You can also configure the rainbow/gradient to shift over time, adding an extra bit of spice to your effects (more on that later). All of the math for drawing the rainbow/gradient is done automatically whenever the effect draws, so you simply have to set a Color Mode and the library code takes care of the rest. 

There are 4 main ways a Color Mode gradient can be displayed:
* Linearly across all the LEDs in the segment set, so that the rainbow gradient starts at the first LED and ends at the last. 

* Radially, so that each whole segment is a single color from the rainbow gradient.

* Linearly, but using segment lines, so that each line is a single color. This is used in the video above. 

* With time (4D?), so that the whole segment set is a single color, but that color cycles through the rainbow over time.

To read about all the details of Color Modes, including a list of the mode numbers, see [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes).

## The Example's Segment Set:

To view most of the Color Modes, we need a 2D Segment Set, ideally with more than 2 Segments. For this example, we'll create a generic Segment Set with 4 "rows" by splitting the strip into 4 equal Segments. If possible, you should arrange your strip into 4 rows to match the Segment Set. Alternatively, if you already have a 2D layout and Segment Set for your LEDs, I encourage you to use over the generic setup. Not only will the Color Modes look better, but you'll probably get a better understanding of what each Color Mode is doing. 

To Create the Segment Set we do:
```C
//Segment 0, starting at LED 0 with length for NUM_LEDS/4
const PROGMEM segmentSecCont sec0[] = { {0, NUM_LEDS / 4} };
SegmentPS segment0 = { sec0, SIZE(sec0), true };

//Segment 1, starting at LED (NUM_LEDS * 1/4) with length for NUM_LEDS/4
const PROGMEM segmentSecCont sec1[] = { {(NUM_LEDS * 1 / 4), NUM_LEDS / 4} };
SegmentPS segment1 = { sec1, SIZE(sec1), true };

//Segment 2, starting at LED (NUM_LEDS * 2/4) with length for NUM_LEDS/4
const PROGMEM segmentSecCont sec2[] = { {(NUM_LEDS * 2 / 4), NUM_LEDS / 4} };
SegmentPS segment2 = { sec2, SIZE(sec2), true };

//Segment 3, starting at LED (NUM_LEDS * 3/4) with length for NUM_LEDS/4
const PROGMEM segmentSecCont sec3[] = { {(NUM_LEDS * 3 / 4), NUM_LEDS / 4} };
SegmentPS segment3 = { sec3, SIZE(sec3), true };

//Create the segment set using the quarter segments above
SegmentPS *quatSegs_arr[] = { &segment0, &segment1, &segment2, &segment3 };
SegmentSetPS quarterSegs( leds, NUM_LEDS, quatSegs_arr, SIZE(quatSegs_arr) );
```
The Segment Set above is named "quarterSegs", and is made up of 4 equal length Segments with one section each. To see more on 2D Segment Sets see [here](https://github.com/AlbertGBarber/PixelSpork/wiki/2D-Segment-Sets-for-2D-Effects) or [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics).

## The Effects:

For this example, we'll create two effects; a [Color Mode Fill](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Mode-Fill-(Seg-Line-or-Seg)) and a [Theater Chase](https://github.com/AlbertGBarber/PixelSpork/wiki/Theater-Chase-(Seg-Line)). 

Color Mode Fill is a simple effect that fills in the Segment Set using a Color Mode. Without any extra adjustment, this just fills in the Set with a static rainbow, but later we'll change some settings to make the rainbows shift over time. 

To create the Color Mode Fill, we do:
```C
ColorModeFillPS colorModeFill(quarterSegs, 1, 70);
//Setup a ColorModeFillPS effect using our segment set and starting at Color Mode 1.
//(we'll cycle the color mode later)
```

Theater Chase is another simple effect that shifts bands of color across the Segment Set. 

To create the effect, we do:

```C
TheaterChaseSL theaterChase(quarterSegs, CRGB::Red, 0, 3, 2, 100);
//Setup a theaterChaseSL effect using red as the running color on a blank background
//(since we're using color modes, the red will be overridden by the color mode)
//The chase will use bands of color of length 3, with 2 spaces in between, updating at 100ms
```
The code above creates a Theater Chase effect, named `theaterChase`. The effect is configured to run on our quarterSegs Segment Set on a blank background with color bands of length 3 and 2 spaces in between. The effect updates at 100ms. Note that while we use red as the band color, since we'll be changing the effect's color mode, the band color will be replaced by a rainbow gradient. Also note that the Color Mode is not included in the effect's constructor, so we'll need to set it during runtime. It is rare for an effect to set a Color Mode in the constructor. By default any effects that use Color Modes have the mode set to 0, which draws the effects colors as normal.

## Color Mode Configuration:

So far we have talked about what Color Modes are, but not how to configure them. How a Color Mode looks depends on a group of settings in each Segment Set, which control how long the rainbow/gradient is, how many gradient steps it has, if the gradient moves over time and how fast, etc. 

### Gradient Lengths and Modes:

The length of a gradient is how many Segments, Segment Lines, or LEDs the gradient takes up before it starts repeating. In the Segment Set, the Color Modes and corresponding length settings are as follows:

#### Color Modes:

**Note that the lower of each mode pair does a rainbow gradient, while the higher does a custom gradient** (we are not covering custom gradients in this example)

* **0** (default) -- No rainbow gradient is used; the effect uses colors as normal.

* **1 or 6** -- The rainbow/gradient is spread across all _LEDs_ in the segment set. Uses the set's `gradLenVal` for length (defaults to the Segment Set's `numLeds` value).

* **2 or 7** -- The rainbow/gradient is spread across all _segments_ in the set (each segment will be a single color). Uses the set's `gradSegVal` for length (defaults to the Segment Set's `numSegs` value).

* **3 or 8** -- The rainbow/gradient is spread across all _segment lines_ in the set (each segment line will be a single color). Uses the set's `gradLineVal` for length (defaults to the Segment Set's `numLines` value).

* **4 or 9** -- A single color that cycles through the rainbow or gradient at the segment set's `offsetRate`. Note that, by default, 256 steps are used for the rainbow/gradient.

* **5 or 10** -- Same as mode 4 & 9, but the direction of the gradient is reversed.

So, for Color Mode 1, the length of the gradient is set by `gradLenVal`, for Mode 2, `gradSegVal`, etc. By default, the lengths are set so that one full gradient fits on the Segment Set for each mode. We won't change the lengths in this example, but I have left a set of commented length settings at the end of the setup() function should you want to experiment.

### Moving Gradients:

By default, all the Color Mode rainbow/gradients are static (except modes 4, 9, 5, and 10). We can set a gradient to move over time by setting `runOffset` to true and change gradient's speed using `offsetRateOrig`. We do this in the example code in the Arduino setup():

```C
quarterSegs.runOffset = true;     //tell the segment set to shift the color mode gradients over time
quarterSegs.offsetRateOrig = 60;  //Set the rate that the gradient shifts at in ms
```
Note that these settings are tied to our quarterSegs Segment Set, and so, will be shared between any effects using quarterSegs. Note that the motion is controlled internally by the library, and is updated whenever any effect draws, so your cycle speed is limited by your effect's speed. To stop the motion, we would set `runOffset` to false. 

### Gradient Steps and Speeds:

By default, Color Mode gradients have 256 color steps, one step for each color in a FastLED CRGB rainbow. The gradient moves by increasing what step each LED is on. Depending on our cycle rate, this can cause the gradient to move very slowly. Rather than forcing you to run your cycles (and effects) very fast, we can adjust how many color steps are taken each cycle using `offsetStep`. In the example code, we set it in the Arduino setup() function:

```C
quarterSegs.offsetStep = 3;
```

Changing the steps taken does make our gradient more coarse, but in practice it's not noticeable for low `offsetStep` values. 

### Our Loop() Code and Variables:
















