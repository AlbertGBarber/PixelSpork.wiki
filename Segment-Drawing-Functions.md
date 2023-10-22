## Intro:

Pixel Spork uses Segment Sets to virtually arrange LEDs, which creates a layer of abstraction between what LED you're writing to, and what the physical address of the LED actually is. For example, I may want to write to the 5th LED in a Segment Set, but due the arrangement of the Segment Set, the 5th LED is actually the 10th physical LED. To translate between the virtual Segment Set LEDs and the physical ones, I've written a suite of helper functions listed below. These functions are stored under the `segDrawUtils` namespace. 

**You can find these functions in "segDrawUtils.h".**

An example of using the namespace (to call the `turnSegSetOff()` function):

```C
segDrawUtils::turnSegSetOff( mySegmentSet );
```
The namespace includes a variety of functions including those to: find the physical address of a Segment Set LED, fill lengths of a Segment Set with color, set the color of a specific LED (taking into account a [Color Modes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes)), draw Segment Set lines, and more. 

In general, you probably won't need to use these functions unless you're writing your own effects.

**All numbers count from 0 unless otherwise noted!**

**Note that, as a naming convention, a `segPixelNum` argument refers to an LEDs _local_ position in its Segment Set, while `pixelNum` refers to the LED's _physical_ address.** For example, the 5th LED in a Segment Set `segPixelNum` is 5, but its actual address on the strip is 10, so its `pixelNum` is 10. **Note that both these variables count from 0!**

Some other common argument names:

* `&SegSet` -- The address of the Segment Set you're using. 

* `segNum` -- The number of a Segment in your Segment Set, ie the "1st" Segment. 

* `secNum` -- The number of a section in a Segment in your Segment Set.

* `lineNum` -- A line number in a Segment Set, ie the "5th" line in a set.

* `colorMode` -- The [Color Mode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes)) you're using (leave as 0 if not using a Color Mode).

* `color` -- A CRGB color.

* `locData[2]` -- An array containing { segment number, pixel number in segment (local) }. Usually passed to a function that then fills in the array.

## Functions for Filling Some or all of a Segment Set:

* Sets a Segment Set's color to black (turns off the LEDs).
  ```C++
  void turnSegSetOff( SegmentSeg &SegSet ); 
  ```

* Sets a whole Segment Set to a single color.
  ```C++
  void fillSegSetColor( SegmentSetPS &SegSet, const CRGB &color, uint8_t colorMode );
  ```

* Sets part of a Segment Set to a single color. `startSegPixel` and `endPixel` mark the _local_ starting and ending pixel numbers.  
  ```C++
  uint16_t fillSegSetLengthColor( SegmentSetPS &SegSet, uint16_t startSegPixel, uint16_t endPixel, const CRGB &color, uint8_t colorMode ); 
  ``` 

* Sets a single Segment in a Set to a single color.
  ```C++
  uint16_t fillSegColor( SegmentSetPS &SegSet, uint16_t segNum, const CRGB &color, uint8_t colorMode );
  ```

* Sets a single Section in a Segment to a single color. 
  ```C++
  uint16_t fillSegSecColor( SegmentSetPS &SegSet, uint16_t segNum, uint16_t secNum, uint16_t pixelCount, const CRGB &color, uint8_t colorMode );
  ```

* Sets part of a Segment in a Set to be a single color. `startSegPixel` and `endPixel` mark the _local_ starting and ending pixel numbers to that Segment.
  ```C++
  uint16_t fillSegLengthColor( SegmentSetPS &SegSet, uint16_t segNum, uint16_t startSegPixel, uint16_t endPixel, const CRGB &color, uint8_t colorMode );
  ```

## Functions for Drawing Segment Lines:

* Draws a single color segment line. Remember that the total number of segment lines is always equal to the length of the longest segment. Each line is the "straightest" path through all segments for a given LED number. 
  ```C++
  void drawSegLine(SegmentSetPS &SegSet, uint16_t lineNum, const CRGB &color, uint8_t colorMode);
  ```

* Draws a section of a segment line between the `startSeg` and `endSeg` segment numbers (includes the `endSeg`). 
  ```C++
  void drawSegLineSection(SegmentSetPS &SegSet, uint16_t startSeg, uint16_t endSeg, uint16_t lineNum, const CRGB &color, uint8_t colorMode);
  ```

## Functions for Finding the _Physical_ Address of an LED (differing levels of knowledge about its local location):

(more knowledge means faster execution)

* Returns the address of an LED using only its local position in the Segment Set.
  ```C++
  uint16_t getSegmentPixel( SegmentSetPS &SegSet, uint16_t segPixelNum );
  ```

* Returns the address of an LED using its local position in a Segment. 
  ```C++
  uint16_t getSegmentPixel( SegmentSetPS &SegSet, uint16_t segNum, uint16_t segPixelNum );
  ```

* Returns the address of an LED based on its line number and what segment it's in. 
  ```C++
  uint16_t getPixelNumFromLineNum( SegmentSetPS &SegSet, uint16_t numLines, uint16_t segNum, uint16_t lineNum );
  ```

## Functions for Finding What Segment or Line Number you Pixel is on:

* Finds what Segment a pixel is on and its position local to the Segment. The data is stored in a `locData` array, whose address is passed in as an argument. `segPixelNum` is the pixel's location local to the overall Segment Set. For example, I want to find what Segment the 10th pixel in my Segment Set is in. I pass in 9 (counting from 0!) as `segPixelNum` and a `uint16_t locData[2]` array. The function fills in the array; the first index is set to the pixel's Segment number (let's say 2 for example), and the second index is set to the Pixel's location within the Segment (let's say its the 5th pixel). I would get a `locData` that is `{2, 5}`. If `segPixelNum` is not in the Segment Set, the array will be set to {0, D_LED_PS}, which will prevent the pixel from being drawn, but allow the program to continue to run.
  ```C++
  void getSegLocationFromPixel(SegmentSetPS &SegSet, uint16_t segPixelNum, uint16_t *locData); //locData is length 2!!
  ```

* Returns the Segment Line number a pixel is on based only on its _local location within the overall Segment Set_. 
  ```C++
  uint16_t getLineNumFromPixelNum(SegmentSetPS &SegSet, uint16_t segPixelNum);
  ```

* Returns the Segment Line number a pixel is on based on what Segment it's in and its _position local to the Segment_. Should execute faster than the previous function.
  ```C++
  uint16_t getLineNumFromPixelNum(SegmentSetPS &SegSet, uint16_t segPixelNum, uint16_t segNum);
  ```
## Functions for Setting the Color of a Pixel (for differing levels of knowledge about its local location):

* 
  ```C++
  
  ```

## Functions for Determining the Color of Pixel Based on the Color Mode:

* 
  ```C++
  
  ```

## Functions Used When "Showing" Pixels:

* 
  ```C++
  
  ```

## Functions for Dimming the Segment Set, or Parts of it:

* 
  ```C++
  
  ```





