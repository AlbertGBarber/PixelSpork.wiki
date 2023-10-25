### Description:
A classic effect. 

Moves repeating rainbows of a set length along a SegmentSet shifts the rainbows in along the SegmentSet in the passed in direction at the passed in rate suggested min length is 5 (ie red, yellow, green, blue, indigo/violet)

This is the 1D version of the effect. See [Rainbow Cycle (Seg Line or Seg)](https://github.com/AlbertGBarber/PixelSpork/wiki/Rainbow-Cycle-(Seg-Line-or-Seg)) for a segment line 2D version.

Comparing the two may help you learn how drawing on segment lines works.

### Example Calls: 
```PHP
RainbowCyclePS rainbowCycle(mainSegments, 30, true, 80); 
//Will draw rainbows of length 30, moving towards the end of the SegmentSet, at 80ms

RainbowCyclePS rainbowCycle(mainSegments, true, 80); 
//Will draw rainbows of length 255 (the length is set to 255 by default b/c it is omitted from the constructor),
//moving towards the end of the SegmentSet, at 80ms
```

### Constructor Definitions:
```C++
//Using a default rainbow length of 255:
RainbowCyclePS(SegmentSet &SegSet, bool Direct, uint16_t Rate);
        
//Adding length as an input:
RainbowCyclePS(SegmentSet &SegSet, uint16_t Length, bool Direct, uint16_t Rate);  
```
### Constructor Inputs:

* uint16_t **[length]()** (optional) -- The length of each rainbow, if omitted, the rainbow will be set to the default of 255. Any value above 255 will "stretch" the rainbow b/c it only has 255 unique colors. 

* bool **[direct]()** -- The direction the rainbows will move in (true is forward).

* uint16_t **[rate]()** -- Update rate (ms). See [Common Vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) for more. 

### Class Functions:

* Sets a new rainbow length.
  ```C++
  setLength(uint16_t newLength);
  ```

* Updates the effect .
  ```C++
  update();
  ```

### Other Settings:

* uint8_t **[sat]()** (default 255) -- Rainbow saturation value.

* uint8_t **[val]()** (default 255) -- Rainbow "value" value.

### Reference Vars:

* uint16_t **[length]()** -- The length of the rainbow. Set using setLength().