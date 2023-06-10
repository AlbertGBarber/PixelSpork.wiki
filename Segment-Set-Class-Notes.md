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

* ledArrSize -- The length of the `Leds` array. Usually NUM_LEDS if you're copying an example.

* segArr -- Pointer to the array of segments pointers that make up the segment set. 

* numSegs -- How many segments are in the segment set (should be the length of the segArr).

### Class Functions:

#### Segment Direction Setting and Getting Functions:

* `getSegDirection(uint16_t segNum)` -- returns a bool direction of the specified segment

* `setSegDirection(uint16_t segNum, bool direct)` -- sets the direction of the specified segment to the specified direction 

* `flipSegDirects()` -- Flips the direction of all the segments in the segment set, ie all segments with direct = true become false, and visa versa

* `setAllSegDirection(bool direct)` -- sets all the segments in the SegmentSet to the specified direction

* `setSegDirectionEvery(uint8_t freq, bool direction, bool startAtFirst)` -- sets the direction of every freq segment, starting with the first segment according to startAtFirst

* `flipSegDirectionEvery(uint8_t freq, bool startAtFirst)` -- flips the direction of every freq segment, starting with the first segment according to startAtFirst

#### Functions for Getting and Setting Segment Vars

* `setBrightness(uint8_t newBrightness)` -- 

* `getTotalSegLength(uint16_t segNum)` -- returns the totalLength of the segment specified by the array index (segNum is the section's position in the segment array)

* `getTotalNumSec(uint16_t segNum)` -- returns the total number of sections in the segment specified by the array index.

* `getSectionPtr(uint16_t segNum)` -- returns the pointer to the segment's sections array specified by the array index.

* `setNumLines(void)` -- 
			
* `setNumLeds(void)` -- 

#### Functions for Getting Pixel Locations: 

* `getSecStartPixel(uint16_t segNum, uint8_t secNum)` -- returns the start pixel of the specified section in the specified segment. (ie 
getSecStartPixel(0, 0) would return the start pixel of the first section in the first segment in the segments array)

* `getSecLength(uint16_t segNum, uint8_t secNum)` -- returns the length of the specified section in the specified segment. Will return 1 if the segment is "single"

* `getSecMixPixel(uint16_t segNum, uint8_t secNum, uint16_t pixelNum)` -- returns the specified pixel in a mixed section.


#### Functions for dealing with "single" Segments: (See [advanced segment usage](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage))

* `getSegHasSingle(uint16_t segNum)` -- Returns true if the segment has any "single" sections
						
* `getSecIsSingle(uint16_t segNum, uint8_t secNum)` -- Returns true if the passed in section is "single"

* `getSecTrueLength(uint16_t segNum, uint8_t secNum)` -- returns the real length of the section, ignoring if the segment is "single"

								

* `resetGradVals(void)` --


## Other Settings:

* `colorMode` (default 0) -- The [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) use for the effect.
* `bgColorMode` (default 0) -- The [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) used for the background pixels.
* `bgColorOrig` -- The default target of the effect's `bgColor` pointer variable. Will be set to the passed in `bgColor` from the constructor. See [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect) and [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) for more details.
* `var` (default 255) -- desc

## Reference Vars:

* `var` -- desc

## Flags:

* `var` -- desc