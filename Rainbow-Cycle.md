### Description:
A classic effect. 

Moves repeating rainbows of a set length along a SegmentSet shifts the rainbows in along the SegmentSet in the passed in direction at the passed in rate suggested min length is 5 (ie red, yellow, green, blue, indigo/violet)

This is the 1D version of the effect. See [Rainbow Cycle (Seg Line or Seg)](https://github.com/AlbertGBarber/PixelSpork/wiki/Rainbow-Cycle-(Seg-Line-or-Seg)) for a segment line 2D version.

Comparing the two may help you learn how drawing on segment lines works.

### Example Calls: 
    RainbowCyclePS(mainSegments, 30, true, 80); 
    //Will draw rainbows of length 30, moving towards the end of the SegmentSet, at 80ms

    RainbowCyclePS(mainSegments, true, 80); 
    //Will draw rainbows of length 255 (the length is set to 255 by default b/c it is omitted from the constructor),
    //moving towards the end of the SegmentSet, at 80ms

### Constructor Definitions:
     //Using a default rainbow length of 255:
     RainbowCyclePS(SegmentSet &SegSet, bool Direction, uint16_t Rate);
        
     //Adding length as an input:
     RainbowCyclePS(SegmentSet &SegSet, uint16_t Length, bool Direction, uint16_t Rate);  
 
### Constructor Inputs:
| Input | Description |
| --- | --- |
| length (optional) | The length of each rainbow, if omitted, the rainbow will be set to the default of 255 |
| direction | The direction the rainbows will move in (true is forward) |
| rate | Update rate (ms) |

### Functions:
| Function Name | Description |
| --- | --- |
| setLength(uint16_t newLength) | Sets a new rainbow length |

### Other Settings:
| Var Name | Description |
| --- | --- |
| satur (default 255) | Rainbow saturation value |
| value (default 255) | Rainbow value value |

### Reference Vars:
| Var Name | Description |
| --- | --- |
| length | The length of the rainbow. Set using setLength(). |