See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

<table align="center">
<tr>
<td align="center">Effect Sample (see <a href="https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Samples#overview">here</a> for sample info)</td>
</tr>
<tr>
<td align="center">
   <img align="center" width="50%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20Samples/RainbowFontsSL.gif" alt="Effect Sample Gif">
</td>
</tr>
</table>

## Description:

An effect based on the "RainbowFonts" pattern in [PixelBlaze](https://electromage.com/patterns). Features rainbow waves that grow and shrink. 
The effect is largely the same as the original, but I've added the ability to change the frequency of the waves.

The effect is adapted to work on segment lines for 2D use. Each line will be a single color.

## Example Calls: 
```PHP
RainbowFontsSL rainbowFonts(mainSegments, 8, 80);
//Will do the effect with a wave frequency of 8
//The effect updates at 80ms
```

## Constructor Definitions:
```C++
RainbowFontsSL( SegmentSetPS &SegSet, uint8_t WaveFreq, uint16_t Rate );
```
## Constructor Inputs:

* SegmentSetPS* **[segSet]()** -- The Segment Set the effect will draw on. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `segSet` entry for more details.

* uint8_t **[waveFreq]()** (min value 1) -- How fast the waves happen/move, recommend value of 5 - 30. Higher -> faster.

* uint16_t* **[rate]()** -- Update rate (ms). Is a pointer, allowing you to bind it to an external variable. By default it's bound the effect's local variable, `rateOrig`. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `rate` entry for more. 

## Other Settings:

* uint8_t **[sat]()** and **[val]()** (both default 255) -- HSV saturation and "value" values for the rainbow. See [Common Vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) "sat and hue" entry for more.

* bool **[showNow]()** (default true) -- Controls if the effect "draws" during each update cycle by calling `FastLED.show()`. Common to all effects. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `showNow` entry for more details.

## Class Functions:

* ```C++
  void update();
  ```
  Updates the effect. 
