See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

(see [colorModes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes))

## Description:

This page contains the raw technical specs for segment sets for reference. 

For a full description and tutorial of segment sets, see [segment basics](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics) and [advanced segment usage](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage).

## Constructor Definition:
``` C
    SegmentSet(CRGB *Leds, uint16_t LedArrSize, Segment **SegArr, uint16_t NumSegs);
```
## Constructor Inputs:

* leds -- The CRGB for storing color data for each LED. This is a [FastLED](https://github.com/FastLED/FastLED/wiki/Basic-usage) thing. Should be the same array as used in `FastLED.addLeds<Pixel Type, Data Pin>(leds, num of leds)` in your code.

* `ledArrSize` -- The length of the `Leds` array. Usually NUM_LEDS if you're copying an example.

* `segArr` -- Pointer to the array of segments pointers that make up the segment set. 

* `numSegs` -- How many segments are in the segment set (should be the length of the segArr).

### Class Functions: 

> Note, these functions deal with the nitty-gritty of managing segments. With the exception of the direction getting/setting functions, and maybe `setbrightness()`, using these functions should be uncommon. Instead you should try to use the segment drawing functions [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Drawing-Functions) if possible.

_`segNum` is a segment's position in the segment set array, while `secNum` is a section's position in a segment's array_

#### Segment Direction Setting and Getting Functions:

* `getSegDirection(uint16_t segNum)` -- Returns the direction of the specified segment (bool).

* `setSegDirection(uint16_t segNum, bool direct)` -- Sets the direction of the specified segment.

* `flipSegDirects(void)` -- Flips the direction of all the segments in the segment set, ie all segments with direct = true become false, and visa versa.

* `setAllSegDirection(bool direct)` -- Sets all the segments in the segment set to the specified direction.

* `setSegDirectionEvery(uint8_t freq, bool direction, bool startAtFirst)` -- Sets the direction of every `freq` segment, starting with the first segment `startAtFirst` is true, skipping it if not.

* `flipSegDirectionEvery(uint8_t freq, bool startAtFirst)` -- Flips the direction of every `freq` segment, starting with the first segment `startAtFirst` is true, skipping it if not.

#### Functions for Getting and Setting Segment Vars:

* `setBrightness(uint8_t newBrightness)` -- Changes the segment set brightness (see `brightness` in reference vars below).

* `resetGradVals(void)` -- Resets the [color mode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes#the-segment-set-length-settings-are) gradient length variables to their defaults.

* `getTotalSegLength(uint16_t segNum)` -- Returns the `totalLength` of the specified segment.

* `getTotalNumSec(uint16_t segNum)` -- Returns the total number of sections in the specified segment.

* `setNumLines(void)` -- Re-calculates the number of lines in the segment set. You only need to call this if you change what segments or segment sections are in the segment set.
			
* `setNumLeds(void)` -- Re-calculates the number of leds in the segment set (taking account of any "single" sections). You only need to call this if you change what segments or segment sections are in the segment set.

#### Functions for Getting Pixel Locations: 

* `getSecLength(uint16_t segNum, uint8_t secNum)` -- Returns the length of the specified section in the specified segment. Will return 1 if the segment is "single". Works for both continuous and mixed sections.

* `getSecStartPixel(uint16_t segNum, uint8_t secNum)` -- Returns the start pixel of the specified section in the specified segment. (ie 
`getSecStartPixel(0, 0)` would return the start pixel of the first section in the first segment in the segment set). **(ONLY works for segments with continuous type sections!).**

* `getSecMixPixel(uint16_t segNum, uint8_t secNum, uint16_t pixelNum)` -- Returns the physical address of the specified pixel in a mixed section **(ONLY works for segments with mixed type sections!).**

* `getSecArrPtr(uint16_t segNum)` -- Returns a pointer to the segment's `segmentSecCont` section, returns null if there isn't one. Return type is `segmentSecCont`.

* `getSecMixArrPtr(uint16_t segNum)` -- Returns a pointer to the segment's `segmentSecMix` section, returns null if there isn't one. Return type is `segmentSecMix`.

#### Functions for dealing with "single" Segments: (See [advanced segment usage](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage))

* `getSegHasSingle(uint16_t segNum)` -- Returns true if the segment has any "single" sections.
						
* `getSecIsSingle(uint16_t segNum, uint8_t secNum)` -- Returns true if the specified section is "single".

* `getSecTrueLength(uint16_t segNum, uint8_t secNum)` -- Returns the real length of the section, ignoring if the segment is "single".
							
## Other Settings:

* `colorMode` (default 0) -- The [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) use for the effect.
* `bgColorMode` (default 0) -- The [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) used for the background pixels.
* `bgColorOrig` -- The default target of the effect's `bgColor` pointer variable. Will be set to the passed in `bgColor` from the constructor. See [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect) and [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) for more details.
* `var` (default 255) -- desc

## Reference Vars:

* `var` -- desc

## Flags:

* `var` -- desc