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

Color modes are designed to interact directly with 2D Segment Sets, with each mode spreading the rainbow across the Segment Set in a different orientation. So how a rainbow looks, will depend on the effect's Segment Set layout and settings. You can also configure the rainbow/gradient to shift over time, adding an extra bit of spice to your effects. All of the math for drawing the rainbow/gradient is done automatically whenever the effect draws, so you simply have to set a Color Mode and the library code takes care of the rest. 

There are 4 main ways a Color Mode gradient can be displayed:
* Linearly across all the LEDs in the segment set, so that the rainbow gradient starts at the first LED and ends at the last. 

* Radially, so that each whole segment is a single color from the rainbow gradient.

* Linearly, but using segment lines, so that each line is a single color. This is used in the video above. 

* With time (4D?), so that the whole segment set is a single color, but that color cycles through the rainbow over time.

To read about all the details of Color Modes see [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes).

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






