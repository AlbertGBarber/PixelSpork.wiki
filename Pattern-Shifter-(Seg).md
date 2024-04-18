See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section. 

You must understand [shift patterns](https://github.com/AlbertGBarber/PixelSpork/wiki/Shift-Patterns) to use this effect! This effect is really only useful for segment set with multiple segments (2D).

## Description:
An effect used to move [shift patterns](https://github.com/AlbertGBarber/PixelSpork/wiki/Shift-Patterns) along _segments_. Shift patterns are manually created, and are used to draw more complex patterns like arrows, text?, flags, etc. Also see [Pattern Shifter (Seg Line)](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Shifter-%28Seg-Line%29/) for an alternate, orthogonal, version of this effect. 

This effect moves a shift pattern from one _segment_ to another, wrapping at the segment set end. Ie if you had a pattern where a single segment was lit up, it would be shifted from one segment to the next as the effect runs. (This doesn't change the pattern, all the movement is local to the effect). You can set the direction of the motion (first to last segment) or visa versa. For this effect, patterns can have more segments than the segment set (ie the shift pattern rows can be longer than `numSegs`). The pattern will cycle across the segments as the effect runs. However, because the pattern is not shifted across segment lines, the pattern cannot be longer than `numLines`, anything extra won't be drawn.

For example, if I have an 4x4 matrix, arranged into 4 segment rows, and use the following pattern:

```C
uint16_t basicPattern_arr[(6 + 2) * 3] = { <--(<<how long each "row"is>>) * <<number of rows>>
    0, 2,    0, 255, 0, 255, 0, 0
    2, 5,   255, 0, 255, 0,  0, 0
    5, 6,    0,  0,  0,  0,  0, 0 // <-- This row WON'T be drawn b/c we only have 4 segment lines, 
//                                       but it wants to be drawn on the 5th line.
//                          [-^^-]   <-- These columns will be drawn despite our 
//                                       matrix only having 4 segments because the effect 
//                                       shifts the pattern across segments.                                    
};
```
The line number of the final row is line 5, but our segment set only has 4 lines (4 matrix columns). The extra 5th line will never be draw because the effect doesn't shift the pattern across segment lines. However, note that the pattern in each row (excluding the first 2 line markers) is length 6, with an alternating pattern. Although this is longer than our 4 matrix segments, the full row will be drawn eventually because the effect shifts the pattern across segments. So the final two columns will be cycled on/off as the pattern moves. 

Patterns will be colored using the effect's palette. The background color will be draw on any pattern indexes with the value 255.

**Warning**, while you can change the color values of a pattern during runtime, you should avoid changing the row/column dimensions. You can change the pattern using the `setShiftPattern()` function.

Supports [Color Modes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) for both the main and background colors.

### Repeating Patterns:
The shift pattern can be set to repeat, segment lines, segments, or both, which will draw the pattern as many times as possible along the segment set, so that the pattern seamlessly loops.

EX: for a segment set with 10 lines and 8 segments:
* If you repeat along segment lines, a pattern that is 5 lines (number of "rows") long will be draw twice (10/5) (offset so the patterns don't overlap).
 
* If you repeat along segments, a pattern that draws on 2 segments (number of pattern "columns") will be drawn four times (8/2).

You can change the repeating using the `setRepeat( bool newRepeatSeg, bool newRepeatLine )` function.

Note that when repeating across segment lines, the pattern must fill evenly into the lines, otherwise part of the final repeat will be partially cut-off. For example, if we have a segment set with 10 lines, but our pattern is 3 lines long, the pattern will be repeated 4 times (10 / 3, rounding up), so that the entire segment set is filled. However, the total number of lines taken up by our repeated pattern is 12 (3 * 4), so the last 2 lines of the final repeat will be cut-off (12 -10). For the pattern to fit evenly, it would have to be either 2 or 5 lines long. This is not a problem when repeating across segments, because the pattern is shifted across them, so any cut-off parts will be cycled on/off.

### The Effect's `segSet` pointer:
Note that the effect has a `segSet` pointer like other effects, but the effect doesn't take a segment set as an input. Instead it gets its `segSet` from the shift pattern (see [shift patterns](https://github.com/AlbertGBarber/PixelSpork/wiki/Shift-Patterns) for more detail). In other words, the effect's `segSet` pointer is bound to the shift pattern's `segSet` pointer. (Usually a shift pattern is intended to work with a specific segment set, so it made sense to include the segment set in the pattern itself). This info is only relevant if you plan on changing the segment set. If you do so, you should change the shift pattern's `segSet` rather than the effect's.

## Example Calls: 
```PHP
/*  Note that I cannot provide a universal shift pattern for all segment sets.
    See the Shift Pattern wiki page for how to create one.

    Instead, I will provide a super basic pattern for a segment set with a single segment (one strip).
    The pattern has two dots which will blink on and off (they are cycling on and off the segment).
    This isn't a great display of the effect, since it really doesn't work with just a single segment. */

uint16_t patternSegs = mainSegments.numSegs;

uint16_t basicPattern_arr[(2 + 2) * 2] = { <--(<<how long each "row"is>>) * <<number of rows>>
    0, 1,   0, 255,  //segment line 0, dot 1, then space
    1, 2,   255, 0, //segment line 1, space, then dot 2
};
shiftPatternPS basicPattern(mainSegments, patternSegs, basicPattern_arr, SIZE(basicPattern_arr));

PatternShifterSeg patternShifterSeg(basicPattern, cybPnkPal_PS, 0, false, false, true, 100);
/*  Will shift the "basicPattern" across its segment set using colors from the cybPnkPal_PS palette
    The background is blank
    The pattern is not repeated across segment lines or segments (try turning segment lines repeats on)
    The segment shift direction is true (from first to last segment)
    The effect updates at 100ms */
```

## Constructor Definitions:
```C++
PatternShifterSeg(shiftPatternPS &ShiftPattern, palettePS &Palette, CRGB BgColor, bool RepeatLine, //
                  bool RepeatSeg, bool Direct, uint16_t Rate);
```
## Constructor Inputs:

* shiftPatternPS* **[shiftPattern]()** -- The input [shift pattern](https://github.com/AlbertGBarber/PixelSpork/wiki/Shift-Patterns). You can change the shift pattern later using `setShiftPattern()`.

* palettePS* **[palette]()** (optional, see constructors) -- The set of colors the effect will use. See [palettes](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Basics). It is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect). See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `palette` entry for more details.

* CRGB* **[bgColor]()** -- The color used for background pixels. Is a pointer, allowing you to bind it to an external color. By default it's bound the effect's local, `bgColorOrig` color. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `bgColor` entry for more details.

* bool **[repeatLine]()** -- Sets if the pattern "rows" are to be repeated along the segment lines.

* bool **[repeatSeg]()** -- Sets if pattern columns (excluding the first 2 line markers) are to be repeated along the segments.

* bool **[direct]()** -- Sets the direction the pattern moves along the segments, true is from the first to last segment.

* uint16_t* **[rate]()** -- Update rate (ms). Is a pointer, allowing you to bind it to an external variable. By default it's bound the effect's local variable, `rateOrig`. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `rate` entry for more. 

## Other Settings:

* uint8_t **[colorMode]()** (default 0) -- The [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) use for the effect, also see [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `colorMode` entry for more details.

* uint8_t **[bgColorMode]()** (default 0) -- The [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) used for the background pixels, also see [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `colorMode` entry for more details.

* bool **[showNow]()** (default true) -- Controls if the effect "draws" during each update cycle by calling `FastLED.show()`. Common to all effects. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `showNow` entry for more details.

## Class Functions:

* ```C++
  void setShiftPattern( shiftPatternPS *newShiftPattern ); 
  ```
  Sets the effect's shift pattern.

* ```C++
  void setRepeat( bool newRepeatSeg, bool newRepeatLine ); 
  ```
  Sets if the shift pattern will be repeated along the segment set lines or/and segments.
    
* ```C++
  void reset();
  ```
  Restarts the effect from its initial state.

* ```C++
  void update();
  ```
  Updates the effect. 

## Reference Vars:

* uint16_t **[cycleNum]()** -- How many times the pattern has be shifted, resets every time the pattern has been cycled across the whole segment set.

* bool **[repeatLine]()** -- (see constructor inputs above), set using `setRepeat()`.

* bool **[repeatSeg]()** -- (see constructor inputs above), set using `setRepeat()`.

* shiftPatternPS* **[shiftPattern]()** (sorta) -- While you can change the values of a pattern, you should avoid changing the row/column dimensions. Use `setShiftPattern()` to change to a new pattern.

