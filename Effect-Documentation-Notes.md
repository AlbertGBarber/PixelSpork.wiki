This is a guide to understanding the documentation for effects (see the Effect List in the wiki right-sidebar)

Below, I'll go over each of the effect documentation sections, and their purpose.

## Effect Description:
This is a general description of the effect, and will usually include any additional notes or gotchas you should be aware of. 

Note that effects will be labeled with either **Seg Line**, **Seg**, or nothing at all in the wiki right-sidebar. These let you know at a glance how if the effect is "2D" and how it will be drawn:

* **No label** means the effect is 1D only, operating on each pixel individually. In code, these effects will have a "PS" at the end of their name, Ie `[FireworksPS](https://github.com/AlbertGBarber/PixelSpork/wiki/Fireworks)`.

* **Seg Line** means that the effect is "2D" and will be drawn on whole segment lines, treating each line as an individual pixel. In code, effects using seg lines will have "SL" at the end of their name, ie `[TwinkleSL](https://github.com/AlbertGBarber/PixelSpork/wiki/Twinkle-(Seg-Line))`.

* **Seg** means that the effect uses each whole segment individually, either treating each segment as a single pixel, or treating each segment as an independent line (for effects like [Rain (Seg)](https://github.com/AlbertGBarber/PixelSpork/wiki/Rain-(Seg)) or [Fire2012 (Seg)](https://github.com/AlbertGBarber/PixelSpork/wiki/Fire2012-(Seg))). Sort of "2D". In code, effects using segments will have "Seg" at the end, ie `RainSeg`.

See [Segment Sets](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics) of info on segment lines, etc.

## Inputs Guide:
This section is used in more complex effects to explain how a set of effect variables influences how the effect looks. I generally include this section if I feel that understanding the variables is critical to adjusting how the effect looks.

## Example Calls:

This section will list a declaration(s) of the effect class in real, usable code. The intent is that you can copy-and-paste this code to test the effect without having to read/understand all the inputs. I usually include an example for each unique constructor, as well as a brief description of the args, and how they will influence the final effect. 

Note that if the effect requires a palette, you may need to create one yourself, or use a [built-in](https://github.com/AlbertGBarber/PixelSpork/wiki/Built-in-Palettes) one. (see [palettes](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Basics) and [patterns](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Basics) for more)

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

## Constructor Definitions: 

This section lists all the possible class constructors for the effect. 

Effects can have a lot of variables that influence how the effect looks, but sometimes you just want to fire something up quickly, without going though all the inputs, or not all the inputs are required for a certain effect mode. So I try to provide a few constructors with a range of complexities. Each constructor will have a note describing it. 

Using [Rainbow Cycle](https://github.com/AlbertGBarber/PixelSpork/wiki/Rainbow-Cycle/) as an example again, I include two constructors, one omitting the length argument (defaulting it to 255):

``` C
//Using a default rainbow length of 255:
RainbowCyclePS(SegmentSet &SegSet, bool Direct, uint16_t Rate);
        
//Adding length as an input:
RainbowCyclePS(SegmentSet &SegSet, uint16_t Length, bool Direct, uint16_t Rate);  
```
Usually any omitted variables will have some default value, or be set automatically in some other way, which will be indicated in the following sections.

## Constructor Inputs:
This section lists all the possible constructor arguments along with a description of what the argument does. An argument tagged with (optional) means that it isn't needed in at least one constructor. 

Most constructor args are also variables within the effect, which you are usually free to adjust after the effect is created.

For example, using the `rainbowCycle` instance from the **Example Calls** above, you could add `rainbowCycle.direct = false;` to your Arduino setup() or loop() to reverse the rainbow's movement direction.

## Class Functions:
This section lists the functions you can call after the effect has been created, along with a short description of what the function does. Usually they change a single or set of effect variables to change the effect. 

For example, the [Rainbow Cycle](https://github.com/AlbertGBarber/PixelSpork/wiki/Rainbow-Cycle/) has a function: `setLength(uint16_t newLength)`, which changes the rainbow's length.

Using the `rainbowCycle` instance from the **Example Calls** above, you could add `rainbowCycle.setLength(30);` to your Arduino setup() or loop() to reverse the rainbow's length to 30 from 255.

## Other Settings:
This section lists any other effect variables that are not included in the constructors. They will have a default value listed, along with a short description of what their purpose. Usually these are lower priority variables, that you may only need to change in specific circumstances. 

## Flags (read-only):
This section lists public variables that are set by the effect after certain actions have been done. These are more common for Effect Utils. For example, an `EffectFaderPS` will set its `done` to true once it has finished a fade.

These **should not** be set manually unless you know what you're doing. 

## Reference Vars (read-only):
This section lists public **read-only** variables that may be useful for monitoring the effect.

**<u>DO NOT</u> change these variables directly.** 

If a variable is adjustable, it will have an accompanying function to change it. 

## Final Note:

While I always try to fully explain an effect, some effects can be very complicated. If you are finding an effect hard to understand, I encourage you to look at the effect's code in the library files. The code should be fully commented, and may help you understand how the effect works. Each effect is stored in its own labeled folder within the "Effects" folder of the library files.