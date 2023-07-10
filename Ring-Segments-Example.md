This page lists a number of example segment sets for a commonly available set of Ws2812b rings (pictured below). Each example will include a diagram of the segment set layout, the code for the set, and an example of the [streamer](https://github.com/AlbertGBarber/PixelSpork/wiki/Streamer-(Seg-Line)) effect running on the segment set (it may take a while for the gifs to load). The streamer effect will be the same for each segment set (unless otherwise noted):

```C
StreamerSL streamer( <<A segment set>>, cybPnkPal, 4, 4, 0, 10, 50);
```
So, the streamer is using colors from the `cybPnkPal` palette, with a streamer length of 4 and a spacing of 4. The background is blank. Colors use 10 steps to transition, with 50ms between each step.

When watching the gifs, I recommend following a color wave as it moves though the segment set.

This page is intended to supplement the [segment basics](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics) guide by providing multiple examples of entire segment sets.

## The LED Rings:

<p align="center">
   <img align="center" width="55.4%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Images/neopixel-ring.jpg" alt="Set of Neopixel Rings With Numbered LEDs">
   <img align="center" width=30%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Images/neopixel-ring-01-800x800.jpg" alt="Set of Neopixel Rings">
</p>

Assume that the rings are wired together from the outer ring to the inner most ring, going clockwise around each ring. In other words, the strip starts at the top pixel of the outer ring, and moves clockwise around each ring, spiraling inward until it gets to the final center pixel. There are 61 LEDs in total. The number of LEDs in each ring are 24, 16, 12, 8, and 1.

Also assume that somewhere else in the code we have defined the FastLED LED color storage array named `leds`.

```C
CRGB leds[61];
```
The segment example code only includes the code needed to setup each segment set. For a running setup, see the [basic setup](https://github.com/AlbertGBarber/PixelSpork/wiki/Basic-Setup) guide.

## Example 1: The Rings as a Single Segment. 

In this example we will represent the rings as one long segment, in the order they are wired in. This creates a 1D line. 

<p align="center">
   <img align="center" width="70%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Images/Rings%20as%20Single%20Segment.png" alt="Rings connected as one segment">
</p>

#### The code:

```C
//A section array with a single section, with all the LEDs in order from 0 to 60.
const PROGMEM segmentSecCont mainSec[] = { {0, 61} }; 

//Create 1 segment for the lone section
Segment mainSegment = { mainSec, SIZE(mainSec), true }; 

//Create the segment set from the lone segment
Segment *main_arr[] = { &mainSegment };
SegmentSet mainSegments(leds, NUM_LEDs, main_arr, SIZE(main_arr) );
```

The code above groups the rings into one segment containing a single continuous section with all the LEDs in order. The resulting segment set is just a 1D line and is equivalent to the strip itself. 

This is probably the only segment set setup that is almost identical across multiple shapes and LED configurations, with the only difference being the number of LEDs.  

#### The Streamer Effect Running on the Segment Set:

<p align="center">
   <img align="center" width="40%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20on%201D%20Segment.gif" alt="Streamer Effect on 1D segment">
</p>

## Example 2: 2D Disk:

In this example, we form the rings into a 2D disk by organizing each ring into a separate segment.

<p align="center">
   <img align="center" width="70%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Images/Rings%20as%202D%20Disk.jpg" alt="Rings as a 2D disk">
</p>



<p align="center">
   <img align="center" width="40%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20on%20Disk%20Segments.gif" alt="Streamer effect on 2D disk">
</p>

## Example 3: Each Ring as a "Single" Section: (1 streamer length, 2 spacing)

<p align="center">
   <img align="center" width="70%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Images/Rings%20Segments%20as%20Single%20LEDs.jpg" alt="Rings as a set of 'single' sections">
</p>

<p align="center">
   <img align="center" width="40%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Streamer%20on%20'single'%20ring%20sections.gif" alt="Streamer effect on a set of 'single' sections">
</p>

## Example 4: Rings Split Into Halves, Each Half is One Segment:

<p align="center">
   <img align="center" width="70%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Images/Ring%20Halves.png" alt="Rings split into halves">
</p>

<p align="center">
   <img align="center" width="40%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Streamer%20on%20Half%20Rings.gif" alt="Streamer effect on half rings">
</p>

## Example 5: Rings Split Into Halves, Each Half is One Segment in a Single Connected Line:

<p align="center">
   <img align="center" width="70%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Images/Ring%20Centered%20Halves.png" alt="Rings split into halves, each half is a single connected line">
</p>

<p align="center">
   <img align="center" width="40%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Streamer%20on%20Half%20Centered%20Rings.gif" alt="Streamer effect on rings split into halves, each half is a single connected line">
</p>



