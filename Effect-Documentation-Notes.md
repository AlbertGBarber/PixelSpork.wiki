This is a guide to understanding the documentation for effects (see the Effect List in the wiki right-sidebar)

Below, I'll go over each of the effect documentation sections, and their purpose.

### Effect Description:
This is a general description of the effect, and will usually include any additional notes or gotchas you may need to be aware of. 

### Example Calls:

This section will list a declaration(s) of the effect class in real, usable code. The intent is that you can copy-and-paste this code to test the effect without having to read/understand all the inputs. I usually include an example for each unique constructor, as well as a brief description of the args, and how they will influence the final effect. 

For example, with [Rainbow Cycle](https://github.com/AlbertGBarber/PixelSpork/wiki/Rainbow-Cycle/), an example call is: 

``` C
RainbowCyclePS rainbowCycle(mainSegments, 30, true, 80); 
//Will draw rainbows of length 30, moving towards the end of the SegmentSet, at 80ms
```
Pace this code before the Arduino `setup()` function. This creates an instance of `RainbowCyclePS` called `rainbowCycle`.
You can then update the effect by calling `rainbowCycle.update();` in the Arduino loop().

Note that I always use `mainSegments` as the segment set for the example calls. In my code, and the library Arduino examples, `mainSegments` is always declared as a segment set holding all the LEDs in one segment. 
ie:
``` C
//NUM_LEDs is the total number of LEDs in your strip
const PROGMEM segmentSecCont mainSec[] = {{0, NUM_LEDs}}; //Create a single segment section containing all the LEDs in the strip in order
Segment mainSegment = { mainSec, SIZE(mainSec), true }; //Create a segment for the single section
Segment *main_arr[] = { &mainSegment }; //Create the segment array for the single segment
SegmentSet mainSegments(leds, NUM_LEDs, main_arr, SIZE(main_arr) ); //Final segment set definition, leds is your FastLED led array.
```

### Constructor Definitions: 

This section lists all the possible class constructors for the effect. 

Effects can have a lot of variables that influence how the effect looks, but sometimes you just want to fire something up quickly, without going though all the inputs, or not all the inputs are required for a certain effect mode. So I try to provide a few constructors with a range of complexities. Each constructor will have a note describing it. 

Using [Rainbow Cycle](https://github.com/AlbertGBarber/PixelSpork/wiki/Rainbow-Cycle/) as an example again, I include two constructors, one omitting the length argument (defaulting it to 255):

``` C
//Using a default rainbow length of 255:
RainbowCyclePS(SegmentSet &SegSet, bool Direction, uint16_t Rate);
        
//Adding length as an input:
RainbowCyclePS(SegmentSet &SegSet, uint16_t Length, bool Direction, uint16_t Rate);  
```


### Constructor Inputs:

### Class Functions:

### Other Settings:

### Flags

### Reference Vars: