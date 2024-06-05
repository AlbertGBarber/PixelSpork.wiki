## Overview:

On this page I'll discuss using LED matrices with Pixel Spork and give an example of a segment set for an 8x8 matrix. Note that you should read [Segment Basics](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics) before reading this page, as I won't be going over Segment Sections, Segments, or Segment Sets in detail.

## Pixel Spork and Matrices:

Firstly, while Pixel Spork is perfectly capable of creating matrices using segment sets, they are not the focus of the library. Pixel Spork is generalized to map more varied LED shapes and arrangements, and so matrix support is more limited than with other, matrix-based libraries.
 
Specifically, this means that:

* Representing both orientations of a matrix requires two separate segment sets (see the example below). Due to the general nature of segment sets, it's not possible to easily re-orient or transpose a matrix using a single segment set. 

* There is no native support for drawing text. Text is a quite complicated to implement, and while I'd like to add it to Pixel Spork, I have no timeline/plans to do so at this time. Note that you can create and scroll your own text messages manually using [Shift Patterns](https://github.com/AlbertGBarber/PixelSpork/wiki/Shift-Patterns) and the [Pattern Shifter](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Shifter-(Seg-Line)) effect, but this is a bit tedious because you need to create all the letters by hand. 

* Like with text, there is no support for drawing 2D shapes in Pixel Spork (circles, squares, etc).

* There is no support for drawing more complex objects or animated gifs, aside from using Shift Patterns as mentioned above. I do not have plans to add this kind of feature. 

* Currently, Pixel Spork doesn't have any true "matrix" effects. Although effects can be drawn in 2D, all the current effects do this by repeating themselves along segment lines or segments. For most effects, this is fine, and is what you would expect the effect to look like in 2D, but they aren't truly using the matrix as a 2D coordinate plane. For an example of what I mean by a "matrix" effect, checkout the [WLED "Black Hole"](https://kno.wled.ge/features/effects/) effect sample (scroll down to see it). Eventually I plan to implement some of these effects, and have included some helper drawing functions [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Drawing-Functions#functions-for-gettingsetting-pixel-colors-treating-the-segment-set-as-a-matrix), which should make porting effects from elsewhere a bit easier.

Overall, while Pixel Spork's matrix support may be limited, keep in mind that the library is a companion to FastLED, and doesn't prevent you from using native FastLED code or other libraries alongside it. So you are free to use a library with better matrix support, such as [FastLED NeoMatrix](https://github.com/marcmerlin/FastLED_NeoMatrix) to fill in the gaps in Pixel Spork. (Note that I have not used/tested FastLED NeoMatrix, and linked it mainly as an example, and because it looks well featured. You may need to do your own Googling to find something that fits your specific needs). 

## 8x8 Matrix Segment Set Example:

For this example, we'll be taking a common 8x8 WS2812b matrix, as pictured to below, and re-creating it virtually in Pixel Spork. We'll assume that the board's LEDs are physically connected in a serpentine line, zigzagging down the board, as pictured. 

To create the matrix, we'll use two separate Segment Sets, one for a horizontal matrix orientation, and one for vertical. Currently, there is no way to transpose a segment set in Pixel Spork, which is why two segment sets are required. Note that, in your own code, you may only want to use one orientation, so you can skip the other segment set. Likewise, you can reverse each matrix's direction by adjusting it's segment directions (see [Segments](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics#segments) for more info).

Overall, the examples below should be easy enough to extend to any sized matrix, and will hopefully serve as a good starting point. 

### Horizontal Orientation:

In this orientation, the matrix direction follows the same direction as the continuous "rows" of LEDs. To create the matrix, we'll split each row into a segment, combining them all into a segment set. This is by far the easiest way to represent the matrix as we can use one continuous section for each segment, using the starting LED of each row and the row's length. 

In code:

```PHP
//Create a segment for each row using continuous sections.
//Note that because the LEDs connected in serpentine, the direction of every other
//segment alternates (true, false, true, etc...)
//This means that virtually, the segments are all pointing in the same direction.

const PROGMEM segmentSecCont rowSegment0_arr[] = { {0, 7} }; //Segment 0, LEDs 0 - 7
SegmentPS rowSegment0 = {rowSegment0_arr, SIZE(rowSegment0_arr), true};

const PROGMEM segmentSecCont rowSegment1_arr[] = { {8, 7} }; //Segment 1, LEDs 8 - 15
SegmentPS rowSegment1 = {rowSegment1_arr, SIZE(rowSegment1_arr), false};

const PROGMEM segmentSecCont rowSegment2_arr[] = { {16, 7} }; //Segment 2, LEDs 16 - 23
SegmentPS rowSegment2 = {rowSegment2_arr, SIZE(rowSegment2_arr), true};

const PROGMEM segmentSecCont rowSegment3_arr[] = { {24, 7} }; //Segment 3, LEDs 24 - 31
SegmentPS rowSegment3 = {rowSegment3_arr, SIZE(rowSegment3_arr), false};

const PROGMEM segmentSecCont rowSegment4_arr[] = { {32, 7} }; //Segment 4, LEDs 32 - 39
SegmentPS rowSegment4 = {rowSegment4_arr, SIZE(rowSegment4_arr), true};

const PROGMEM segmentSecCont rowSegment5_arr[] = { {40, 7} }; //Segment 5, LEDs 40 - 47
SegmentPS rowSegment5 = {rowSegment5_arr, SIZE(rowSegment5_arr), false};

const PROGMEM segmentSecCont rowSegment6_arr[] = { {48, 7} }; //Segment 6, LEDs 48 - 55
SegmentPS rowSegment6= {rowSegment6_arr, SIZE(rowSegment6_arr), true};

const PROGMEM segmentSecCont rowSegment7_arr[] = { {56, 7} }; //Segment 5, LEDs 56 - 63
SegmentPS rowSegment7 = {rowSegment7_arr, SIZE(rowSegment7_arr), false};

//The "rows" are grouped together into a segment set to form the matrix
SegmentPS *rows_arr[] = { &rowSegment0, &rowSegment1, &rowSegment2, &rowSegment3, &rowSegment4, &rowSegment5, &rowSegment6, &rowSegment7 };
SegmentSetPS horzMatrix( leds, SIZE(leds), rows_arr, SIZE(rows_arr) );
```

The code above creates the horizontal representation of the matrix, sorting is as the `horzMatrix` segment set. Note that because the LEDs connected in serpentine, the direction of every other segment needs to alternate (true, false, true, etc...), so that virtually, the segments are all pointing in the same direction, left to right. If your matrix doesn't zigzag, simply change any "false" directions to true. Remember that you can also change the directions of the segments during runtime using the [Segment Set Direction Functions](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Set-Class-Notes#segment-direction-setting-and-getting-functions).

Finally, note that, as shown in the image below, in this orientation the segment lines will point vertically down the matrix. For most effects, this means they will be drawn moving from left to right. 

## Vertical Orientation:

