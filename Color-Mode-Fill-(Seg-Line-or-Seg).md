See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.
### Description:

Not a full effect, but could be used as one. Fills in the Segment Set using the specified `colorMode` (see [colorModes ](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes)) at the specified rate. Useful for drawing simple rainbow shifting effects on a segment set using color modes or filling in a background before drawing an effect.

### Example Calls: 
```PHP
ColorModeFillPS colorModeFill(mainSegments, 7, 70);
//Will fill the segment using color mode 7 every 70ms
```

### Constructor Definitions:
```C++
ColorModeFillPS(SegmentSetPS &SegSet, uint8_t ColorMode, uint16_t Rate);  
```

### Constructor Inputs:
* uint8_t **[colorMode]()** -- The [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) use for the effect.

* uint16_t **[rate]()** -- Update rate (ms). See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) for more. It is a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect).

### Class Functions:
* Updates the effect.
  ```C++
  void **[update();
  ```
### Other Settings:

* CRGB **[color]()** (default to 0) -- If you want just a static color, you could use this along with `colorMode = 0`, but effects should already give you this option by themselves.