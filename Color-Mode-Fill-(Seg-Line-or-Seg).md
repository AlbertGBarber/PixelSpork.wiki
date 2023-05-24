See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.
### Description:

Not a full effect, but could be used as one. Fills in the Segment Set using the specified `colorMode` (see [colorModes ](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes)) at the specified rate. Useful for drawing simple rainbow shifting effects on a segment set using color modes or filling in a background before drawing an effect.

### Example Calls: 
``` C
    ColorModeFillPS colorModeFill(mainSegments, 7, 70);
    //Will fill the segment using color mode 7 every 70ms
```

### Constructor Definitions:
``` C
    ColorModeFillPS(SegmentSet &SegSet, uint8_t ColorMode, uint16_t Rate);  
```
### Constructor Inputs:
* `colorMode` -- The colorMode that will be used.
* `rate` -- Update rate (ms). See [Common Vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) for more.

### Class Functions:

* `update()` -- updates the effect 

### Other Settings:

* `color` (default to 0) -- If you want just a static color, you could use this along with `colorMode = 0`, but effects should already give you this option by themselves.