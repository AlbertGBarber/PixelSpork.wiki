This page lists a number of example segment sets for a commonly available set of Ws2812b rings (pictured below). Each example will include a diagram of the segment set layout, the code for the set, and an example of the [streamer](https://github.com/AlbertGBarber/PixelSpork/wiki/Streamer-(Seg-Line)) effect running on the segment set. The streamer effect will be the same for each segment set (unless otherwise noted):

```C
StreamerSL streamer( <<A segment set>>, cybPnkPal, 4, 4, 0, 10, 50);
```
So, the streamer is using colors from the `cybPnkPal` palette, with a streamer length of 4 and a spacing of 4. The background is blank. Colors use 10 steps to transition, with 50ms between each step.

This page is intended to supplement the [segment basics](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics) guide by providing multiple examples of entire segment sets.

## The LED Rings:

<p align="center">
   <img align="center" width="35%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Images/neopixel-ring-01-800x800.jpg" alt="Set of Neopixel Rings">
</p>

Assume that the rings are wired together from the outer ring to the inner most ring, going clockwise around each ring. In other words, the strip starts at the top pixel of the outer ring, and moves clockwise around each ring, spiraling inward until it gets to the final center pixel. There are 61 LEDs in total. The number of LEDs in each ring are 24, 16, 12, 8, and 1.

Also assume that somewhere else in the code we have defined the FastLED LED color storage array named `leds`.

```C
CRGB leds[61];
```
The segment example code only includes the code needed to setup each segment set. For a running setup, see the [basic setup](https://github.com/AlbertGBarber/PixelSpork/wiki/Basic-Setup) guide.

## Example 1: The Rings as a single segment. 

In this example we will represent the rings as they are wired in one long segment. 

## Example 2: 2D Disk:

In this example, we form the rings into a 2D disk by 

## Example 3: Each Ring as a "Single" Section: (1 streamer length, 2 spacing)

## Example 4: Rings Split Into Halves, Each Half is One Segment

## Example 5: Rings Split Into Halves, Each Half is One Segment in a Single Connected Line.



