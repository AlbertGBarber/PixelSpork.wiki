See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

## Description:

This page contains the raw technical specs for segment sets for reference. 

For a full description and tutorial of segment sets, see [segment basics](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics#segment-sets) and [advanced segment usage](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage).

## Constructor Definition:
```C++
SegmentSetPS(CRGB *Leds, uint16_t LedArrSize, SegmentPS **SegArr, uint16_t NumSegs);
```
## Constructor Inputs:

* CRGB **[leds]()** -- The CRGB for storing color data for each LED. This is a [FastLED](https://github.com/FastLED/FastLED/wiki/Basic-usage) thing. Should be the same array as used in `FastLED.addLeds<Pixel Type, Data Pin>(leds, num of leds)` in your code.

* uint16_t **[ledArrSize]()** -- The length of the `Leds` array. Usually NUM_LEDS if you're copying an example.

* Segment **[segArr]()** -- Pointer to the array of segments pointers that make up the segment set. 

* uint16_t **[numSegs]()** -- How many segments are in the segment set (should be the length of the segArr).

## Class Functions: 

> Note, these functions deal with the nitty-gritty of managing segments. With the exception of the direction getting/setting functions, and maybe `setbrightness()`, using these functions should be uncommon. Instead you should try to use the segment drawing functions [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Drawing-Functions) if possible.

You use these functions as you would any other class function, for example:

```C++
//Sets the direction of all the segments in the segment set to false
yourSegmentSet.setAllSegDirection( false );
```

#### Common Function Inputs:

* `segNum` is a segment's position in the segment set segment array. 

* `secNum` is a section's position in a segment's section array.

> Jump To Functions for:

* [Setting/Getting Segment Directions](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Set-Class-Notest#segment-direction-setting-and-getting-functions)
* [Setting/Getting Segment Vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Set-Class-Notes#functions-for-getting-and-setting-segment-vars)
* [Setting Reference Vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Set-Class-Notes#functions-for-setting-reference-vars)
* [Replacing Whole Segments](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Set-Class-Notes#functions-for-replacing-whole-segments)
* [Getting Pixel Locations](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Set-Class-Notes#functions-for-getting-pixel-locations)
* [Handling "Single" Segments](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Set-Class-Notes#functions-for-handling-single-segments-see-advanced-segment-usage)

### Segment Direction Setting and Getting Functions:

* ```C++
  bool getSegDirection( uint16_t segNum );
  ``` 
  Returns the direction of the specified segment (bool).

* ```C++
  void setSegDirection( uint16_t segNum, bool direct );
  ```
  Sets the direction of the specified segment.

* ```C++
  void flipSegDirects( void );
  ```
  Flips the direction of all the segments in the segment set, ie all segments with direct = true become false, and visa versa.

* ```C++
  void setAllSegDirection( bool direct );
  ```
  Sets all the segments in the segment set to the specified direction.

* ```C++
  void setSegDirectionEvery( uint8_t freq, bool direction, bool startAtFirst );
  ```
  Sets the direction of every `freq` segment, starting with the first segment `startAtFirst` is true, skipping it if not.
  
* ```C++
  void flipSegDirectionEvery( uint8_t freq, bool startAtFirst );
  ```
  Flips the direction of every `freq` segment, starting with the first segment `startAtFirst` is true, skipping it if not.  

### Functions for Getting and Setting Segment Vars:

* ```C++
  void setBrightness( uint8_t newBrightness );
  ```
  Changes the segment set brightness (see `brightness` in reference vars below).

* ```C++
  void resetGradVals( void );
  ```
  Resets the [color mode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes#the-segment-set-length-settings-are) gradient length variables to their defaults.

* ```C++
  uint16_t getTotalSegLength( uint16_t segNum );
  ```
  Returns the `totalLength` of the specified segment, ie the total number of LEDs in the Segment.

* ```C++
  uint16_t getTotalNumSec( uint16_t segNum );
  ```
  Returns the total number of sections in the specified segment.

* ```C++
  Segment getSegPtr( uint16_t segNum );
  ```
  Returns a pointer to the specified segment object. Return type is a Segment.

### Functions for Setting Reference Vars:
These functions set the core segment set reference values. They are called automatically when the segment set is created or when a segment is changed via `setSegment()`. If you ever change any of a segment's properties that are calculated by the functions below (mainly changing the segment's length by swapping around sections), you should call the relevant functions to re-calculate them. Also see the [Changing Segments](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage/#changing-segments) section on the "Advanced Segment Usage" page.

* ```C++
  void calcSetVars(); 
  ```
  Re-calculates all the the Segment Set's reference vars by calling the functions below ( `setNumLines()`, `setNumLeds()`, and `setProgLengthArr()` ).

* ```C++
  void setNumLines();
  ```	
  Re-calculates the number of lines in the segment set. You only need to call this if you change what segments or segment sections are in the segment set.

* ```C++
  void setNumLeds();
  ```
  Re-calculates the number of LEDs in the segment set (taking account of any "single" sections). You only need to call this if you change what segments or segment sections are in the segment set.

* ```C++
  void setProgLengthArr(); 
  ```
  Fills in the `segProgLengths` array, see Reference Vars below.

### Functions for Replacing Whole Segments:

* ```C++
  void setSegment(SegmentPS &newSegment, uint16_t segNum);
  ```	
  Sets the segment in the set at `segNum` to the passed in `newSegment`. Also re-calculates the core segment set reference vars. See [Changing Segments](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage/#changing-segments) section on the "Advanced Segment Usage" page for more.

### Functions for Getting Pixel Locations: 

* ```C++
  int16_t getSecLength( uint16_t segNum, uint8_t secNum );
  ```
  Returns the length of the specified section in the specified segment. Will return 1 if the section is "single". Works for both continuous and mixed sections. Return type is int16_t.

* ```C++
  uint16_t getSecStartPixel( uint16_t segNum, uint8_t secNum );
  ```
  Returns the physical address of the first pixel in the specified section in the specified segment. (ie `getSecStartPixel(0, 0)` would return the address of the first pixel of the first section in the first segment in the segment set). **(ONLY works for segments with continuous type sections!).**

* ```C++
  uint16_t getSecMixPixel( uint16_t segNum, uint8_t secNum, uint16_t pixelNum );
  ```
  Returns the physical address of the specified pixel in a mixed section. **(ONLY works for segments with mixed type sections!).**

* ```C++
  uint16_t getSecContArrPtr( uint16_t segNum );
  ```
  Returns a pointer to the segment's `secContPtr` section array, returns null if there isn't one. Return type is `segmentSecCont`.

* ```C++
  segmentSecMix getSecMixArrPtr( uint16_t segNum );
  ```
  Returns a pointer to the segment's `secMixPtr` section array, returns null if there isn't one. Return type is `segmentSecMix`.

### Functions for Handling "single" Segments: (See [advanced segment usage](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage))

* ```C++
  bool getSegHasSingle( uint16_t segNum );
  ```
  Returns true if the segment has any "single" sections.
  
* ```C++					
  bool getSecIsSingle( uint16_t segNum, uint8_t secNum );
  ```
  Returns true if the specified section is "single". 

* ```C++
  int16_t getSecTrueLength( uint16_t segNum, uint8_t secNum );
  ```
  Returns the real length of the section, ignoring if the segment is "single". Return type is int16_t.
							
## Other Settings:

### [Color Mode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) Settings:

* bool **[runOffset]()** (default false) -- If `true`, then the `gradOffset` will be shifted over time at the `offsetRate`.

* bool **[offsetDirect]()** (default true) -- Sets the direction of any color mode gradients. `True` means the gradient starts at the beginnign of the segment set and moves towards the end, `false` is the opposite. 

* uint8_t **[val]()** (default 255) -- HSV _value_ for any color mode rainbows.

* uint8_t **[sat]()** (default 255) -- HSV _saturation_ for any color mode rainbows.

* uint8_t **[offsetStep]()** (default 3) -- The number of steps `gradOffset` is increased by when it updates. Larger values make your gradient move faster.

* uint16_t **[offsetRateOrig]()** (default 30) -- The default target of the segment set's `offsetRate` pointer variable.
 
* uint16_t **[offsetRate]()** (default bound to `offsetRateOrig`) -- The speed in ms that gradient's move at (effects modes 4, 5, 9, 10 directly). Is a pointer. See [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect) for more details.

* uint16_t **[gradOffset]()** (default 0) -- Offsets the starting step of any color mode gradients. Will change over time if `runOffset` is true. 

* uint16_t **[gradOffsetMax]()** (default 256) -- The maximum value of `gradOffset` (+ 1), ie the number of gradient steps. **ONLY APPLIES** for custom gradients, rainbows are locked to 256 steps.

* uint16_t **[gradLenVal]()** (defaults to `numLeds`) -- The gradient length for linear color mode gradients.

* uint16_t **[gradSegVal]()** (defaults to `numSegs`) -- The gradient length for radial color mode gradients. 
	
* uint16_t **[gradLineVal]()** (defaults to `numLines`) -- The gradient length for linear segment line color mode gradients.

* palettePS **[gradPalette]()** (defaults to the pre-built purple/green `segDefaultPal_PS` palette) -- The palette used for custom color mode gradients. See [palettes](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Basics). It is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect).

### Brightness:

* uint8_t **[brightness]()** (default 255) -- Brightness of the segment set. Is set relative to the brightness the FastLED global brightness value (set by `FastLED.setBrightness()` ). At 255, the segment set's brightness is the same as the global brightness, at 127 it's half as bright, at 0, it's off. DO NOT use this in effects, it is meant as a set-up once type of control. Note that [effect faders](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Set-Fader) will change this value during fades (but should reset to the original value once finished). For more notes see [advanced segment usage](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage#brightness).

## Reference Vars:

* uint16_t **[segNumMaxNumLines]()** -- The segment array index of the longest segment in the set. (ie the 0th segment in the array).

* uint16_t **[numLines]()** -- The length of the longest segment in the set. Set using `setNumLines()` or `calcSetVars()`.

* uint16_t **[numLeds]()** -- The total number of pixels in the segment set (treating "single" sections as one pixel). Set using `setNumLeds()` or `calcSetVars()`.

* uint16_t **[segProgLengths]()** -- Any array containing the combined lengths of all previous segments up to the current segment, arranged in segment order. For example, if we have 4 segments in the set, each with length 10, then the `segProgLengths` array would be {0, 10, 20, 30}. This is useful for calculating a pixel's location is relative to the whole segment set. Note that the array is allocated dynamically, and must be re-calc'd if you change any of the segments using `setProgLengthArr()` or `calcSetVars()`. It will be re-sized if the number of segment increases.

* uint16_t **[offsetUpdateTime]()** -- The last time (in ms) the gradOffset value was automatically updated.