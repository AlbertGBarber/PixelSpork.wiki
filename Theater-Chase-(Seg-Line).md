See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

<table align="center">
<tr>
<td align="center">Effect Sample (see <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Samples#overview">here</a> for sample info)</td>
</tr>
<tr>
<td align="center">
   <img align="center" width="50%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/TheaterChaseSL.gif" alt="Effect Sample Gif">
</td>
</tr>
</table>

## Description:
A classic theater chase effect; one color running on top of another with spaces in between. You can customize the spacing between and the size of the running colors. For example, lets say you have red spots of length 2, running on a blue background, with 3 spaces in between each red spot.
The result would be ( r, r, b, b, b, r, r, etc) were r = red, b = blue.

Note: the minimum value for both the color spot size and spacing is 1.

The effect is adapted to work on segment lines for 2D use. Each segment line will be a single color.

Supports [color modes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) for both the main and background colors.

For more advanced versions of this effect, see [Streamer (Seg Line)](https://github.com/AlbertGBarber/PixelSpork/wiki/Streamer-(Seg-Line)) and [Segment Waves (Seg)](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Waves-(Seg)).

## Example Calls: 
```PHP
TheaterChaseSL theaterChase(mainSegments, CRGB::Red, CRGB::Green, 1, 2, 100);
/*  Red spots of length 1, running on a green background, 
    with 2 spaces in between each spot, 
    updating at 100ms */
```

## Constructor Definitions:
```C++
TheaterChaseSL(SegmentSetPS &SegSet, CRGB Color, CRGB BgColor, uint16_t LitLength, uint16_t Spacing, uint16_t Rate);
```
## Constructor Inputs:

* SegmentSetPS* **[segSet]()** -- The Segment Set the effect will draw on. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `segSet` entry for more details.

* CRGB* **[color]()** -- The color of the running spots. Note that like the `bgColor`, it is a pointer, allowing you to bind it externally. By default it's bound to the effect's local, `colorOrig` color. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `bgColor` entry for more details.

* CRGB* **[bgColor]()** -- The color used for background pixels. Is a pointer, allowing you to bind it to an external color. By default it's bound the effect's local, `bgColorOrig` color. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `bgColor` entry for more details.

* uint16_t **[litLength]()** (min 1) -- The size of the color spots. 

* uint16_t **[spacing]()** (min 1) -- The size of the spacing between spots. 

* uint16_t* **[rate]()** -- Update rate (ms). Is a pointer, allowing you to bind it to an external variable. By default it's bound the effect's local variable, `rateOrig`. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `rate` entry for more. 

## Other Settings:

* uint8_t **[colorMode]()** (default 0) -- The [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) use for the effect, also see [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `colorMode` entry for more details.

* uint8_t **[bgColorMode]()** (default 0) -- The [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) used for the background pixels, also see [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `colorMode` entry for more details.

* bool **[showNow]()** (default true) -- Controls if the effect "draws" during each update cycle by calling `FastLED.show()`. Common to all effects. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `showNow` entry for more details.

## Class Functions:

* ```C++
  void update();
  ```
  Updates the effect. 

## Reference Vars:

* uint16_t **[cycleNum]()** -- Tracks the number of update cycles, resets every `(spacing + litLength)` cycles.
