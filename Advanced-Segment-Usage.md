This page covers aspects of segment sets that are not essential for understanding or using segment sets, but may be useful when tackling certain LED configurations. 

## Dummy LEDs:

> Note that Pixel Spork uses an internal D_LED constant. **THIS IS FOR INTERNAL USE ONLY AND IS NOT RELATED TO DUMMY LEDS!**

Sometimes you may have a segment set with segments of multiple lengths, but you'd like them to behave as if they were all the same length. For example, consider the LED shutter shades pictured below. Assume that I've created a segment set that groups the LED rows together as individual segments. The top two rows and the bottom three rows have two different lengths. 

<p align="center">
   <img align="center" width="45%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Images/Pixel%20Shades.jpg" alt="Set of Neopixel Shades">
   <img align="center" width="45%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Images/Pixel%20Shades%20W%20Segments.jpg" alt="Shades W segments labeled">
</p>

If I wanted to scroll a pattern horizontally across the shades using the segment set lines, it would be distorted because of the different row lengths. To fix this, I need to make the rows all the same length. One method would be to omit the center LEDs from the top two row segments, but then the scroll pattern would jump across the eye bridge. Instead, I can add "dummy" LEDs to the bottom three rows. "Dummy" LEDs are LEDs that the code thinks exist, but don't actually exist in real life. To used dummy LEDs, we need to add them to the FastLED "leds" array, and then add them to our segments.

Looking at the shades, the top two rows are 17 LEDs long while the bottom 3 are only 14 LEDs, so the bottom rows will need 3 dummy LEDs. For this example, I'll share the dummy LEDs between the bottom rows. The shades have 76 LEDs in total, but I'll increase this to 79 for the extra dummy LEDs. Since the shades are wired in rows, I'll use continuous sections for each row. The bottom three rows will have 3 sections -- one section for each eye, and a center section for the dummy LEDs. The resulting code looks like:

```C
//Create the color storage array used for the LEDs, 
//note that the shades have 76 LEDs, but I've made space for 79
//The 3 extra spots are for the dummy LEDs
CRGB leds[79];

//Create segments for each row, adding 3 dummy LEDs to the last 3 rows to make them equal the first two
const PROGMEM segmentSection rowSec0[] = { {0, 17} }; //row 0, 17 pixels
Segment rowSegment0 = { SIZE(rowSec0), rowSec0, true }; 

const PROGMEM segmentSection rowSec1[] = { {17, 17} }; //row 1, 17 pixels
Segment rowSegment1 = { SIZE(rowSec1), rowSec1, false }; //facing reverse direction from top row

const PROGMEM segmentSection rowSec2[] = { {34, 7}, {76, 3}, {41, 7} }; //row 2, 17 pixels, with 3 dummy pixels in the center
Segment rowSegment2 = { SIZE(rowSec2), rowSec2, true }; 

const PROGMEM segmentSection rowSec3[] = { {48, 7}, {76, 3}, {55, 7} }; //row 3, 17 pixels, with 3 dummy pixels in the center
Segment rowSegment3 = { SIZE(rowSec3), rowSec3, false }; //facing reverse direction from top row

const PROGMEM segmentSection rowSec4[] = { {62, 7}, {76, 3}, {69, 7}}; //row 4, 17 pixels, with 3 dummy pixels in the center
Segment rowSegment4 = { SIZE(rowSec4), rowSec4, true }; 

//Create the segment set using the row segments
Segment *rows_arr[] = { &rowSegment0 , &rowSegment1, &rowSegment2, &rowSegment3, &rowSegment4 };
SegmentSet rowSegments = { SIZE(rows_arr), rows_arr };
````

In the code above, I first create the CRGB color storage array, `leds`, with space for the shade's 76 LEDs plus the 3 dummy LEDs. For dummy LEDs to work, the code has to think they really exist, so we must make space for them. Otherwise, the code will try to write/read from the LEDs and crash because there's no space for them. 

Next I create each of the shade's segment rows. Looking more closely at the row 2 segment section array: `{ {34, 7}, {76, 3}, {41, 7} }`, we see it is made up of 3 sections. The first and last sections ( {34, 7} and {41, 7} ) are the two halves of the real row, split in two add the center dummy section. The middle section ( {76, 3} ) is the dummy LEDs. This section is in the center of the segment so that it aligns with the "missing" LEDs on the shades. Note that the section starts at LED 76, which is greater than the number of LEDs on the shades (the shades have 75 LEDs counting from 0). **Dummy LEDs must always come after the all the real LEDs**. When the code writes out to the segment set, it will send out data to the dummy LEDs, but because they don't exist, the data will be discarded. 

Looking at the other row segments, we can see that the dummy LED section is repeated in segment rows 3 and 4. This will be fine in most cases, but may cause issues with some effects. Although the LEDs are virtual, the code still thinks they're real, so, it can write/read colors to them as normal. However, because the LEDs are shared between the 3 segments, whenever an effect changes their colors, it will be changing them for all the segments. Obviously, because the LEDs don't physically exist, sharing them doesn't matter for drawing, but some effects (usually those with "fast" in their names) need to read colors from LEDs, so sharing them may cause the effects to malfunction. The easiest solution is to use unique dummy LEDs for each segment. This would require using 9 dummy LEDs (3 LEDs for each segment), which takes up more memory, but is almost certainly worth it, given the small number of LEDs on the shades. I leave this correction up to the reader. 

Hopefully that example made sense, it basically covers all you need to know about dummy LEDs.

## Buffer LED:

Occasionally, particularly when working with 3.3V micro-controllers, it is useful to have a "buffer" LED at the start of your strip to help stabilize you data signals. This LED is not included in effects, and is only meant for passing data. In general you should probably use a proper shift-register or use the [diode drop](https://hackaday.com/2017/01/20/cheating-at-5v-ws2812-control-to-use-a-3-3v-data-line/) trick, but it's easy to add a "buffer" LED using segments. Simply start all your segments at LED 1, and then write 0 color to the buffer LED sometime during you setup. Since the LED is not in any segments, it won't ever be lit.

## Brightness

Each segment set has a brightness setting, `brightness`, which controls the set's brightness _relative_ to the FastLED global brightness (set using `FastLED.setBrightness()` ). Both FastLED's brightness and a segment set's brightness have a range of 0 to 255, with 255 being maximum brightness. Because the segment brightness is relative, if you set a set's brightness to 127, it will be half as bright as the overall strip. In other words, if your FastLED brightness is set to 80, and you set your set's brightness to 127, the resulting brightness for the set will be 40 -- half as bright as the overall strip. 

You can set a segment's brightness directly as `yourSegmentSet.brightness = x;`.

Brightness is intended to be used as more of a global adjustment setting, rather than an animation effect. Note that the [effect set fader](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Set-Fader) utility _does_ manipulate a segment set's brightness. It is used to fade effects in/out as you change effects (like how a song fades out at the end). It should reset a segment set back to its original brightness when the fade is finished. 

You must be somewhat careful when working with brightness if you are running multiple effects on one segment set or if you are running effects on multiple sets at the same time. Changing the brightness works by scaling the segment set's LED colors whenever the segment set is displayed (fastLED.show() is called). By default, effects call `show()` when the update, so if you have multiple effects on the same segment set the LEDs will be dimmed `multiple` times. However you can block an effect from calling `show()` by setting its `drawNow` variable to false. See [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) for more about `drawNow`. You should only have one effect per segment set with `drawNow` set true (usually this will be the fastest effect).

Likewise, a segment sets LEDs will _not_ be dimmed if none of its effects call `show()`. So if you have multiple segment sets with effects running on each at the same time, make sure one (and only one) effect in each segment set has `drawNow` set to true, so that the brightness for each segment set is updated only once per effect update. 

If you absolutely cannot get the brightness to work correctly, or run into other issues, you can manage it all manually. You can dim all a segment set's LEDs to the set's brightness by calling `segDrawUtils::handleBri( yourSegmentSet )`. Likewise, you can prevent all effects from displaying by setting all their `drawNow`'s to false (they will still update just fine). Then, whenever you want to draw, you would call `handleBri()` for each of your segment sets, and then call `FastLED.show()` to draw all the LEDs. In code, this would look like:

```C
//
// <<update all your effects>> (making sure that each effect has drawNow = false)
//

//I want to draw now!
//First I dim all the segment sets ONCE
segDrawUtils::handleBri( yourSegmentSet1 );
segDrawUtils::handleBri( yourSegmentSet2 );
segDrawUtils::handleBri( yourSegmentSet3 );

//Now I call show() to draw all the LEDs ONCE
FastLED.show();
```

 