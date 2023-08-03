## Multiple Effects at the Same Time:

All effects have a `showNow` variable. If false, then the effect will be updated as normal, but it will skip displaying the physical pixels (the color data is still written to FastLED's led color buffer array, but it does not call FastLED `show()`). Writing out pixel data takes time, particularly when you have a large number of pixels. If you are only running one effect at a time, then `showNow` isn't useful, but if you are using multiple simultaneous effects, disabling `showNow` on all but one of them can minimize how often you write out pixel data. Note that this assumes your effects are running on different segment sets, if you want multiple effects on the same segment set, see [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage#multiple-effects-on-one-segment-set).

You do need to be careful disabling `showNow` with multiple simultaneous effects that have different update rates. It is not as simple as just setting the fastest effect to show only, because this can lead to your slower effects actually updating too slowly. Consider two effects with update rates of 60 and 80ms. If you set only the 60ms effect to show, the 80ms effect will actually wait 120ms before the first frame is filled in! 

To fix this, you need to set an update rate that hits both effects' update times. Unfortunately, the only way I can see to do this is by setting the effects' rates to be multiples of each other, ie set the fast effect to 40ms, or the slow to 120ms. The alternative is you just have to accept a lower overall frame rate as each effect updates independently. 

## Manipulating Array Lengths:

## Managing Memory Fragmentation:


## Temporary Effects:

Warning! This is an advanced technique that can cause crashes if you are not careful!


In the previous example, we created all of the effects at the same time, with each effect continuing to exist even when we weren't actively using it. While 



Pointers are used when creating effects for use with an [EffectSet](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Set)

An `EffectSet` contains an array of pointers to effects. When the set is updated, the update() functions of all of the effects in the array are called, making it easy to update groups of effects at once. 

To create the array of pointers, we start by declaring the array:

```C
EffectBasePS *effArray[2] = {nullptr, nullptr}; //an effect array of length 2, space for 2 effects
```

Note that the array has the type `EffectBasePS`, this the base object that all effects inherit from. Also note that we initialize both the array's pointers to `nullptr`. Even though we will fill them in, it's good practice to initialize them to null to prevent bugs. 

Next we declare a two effects. This can be done in a couple of ways: 

#### A. Declare the effect before the Arduino Setup() function. 

This pre-allocates the memory for the effect during compile, and is best used for utility effects, such as palette blending, update rate controls, etc, because you may want to keep them active for multiple effects.

For example, declaring a palette blender: 

```C
PaletteBlenderPS paletteBlender(palette1, palette2, true, 30, 100);
```
To add it to the `effArray`, we need to add it by address as part of the Arduino Setup() function:

```
effArray[0] = &paletteBlender;
```

#### B. Declare the effect during runtime using `new`.

This creates the effect dynamically by allocating memory for the effect during runtime. Once an effect is finished, you can free it (using functions from the EffectSet), freeing the memory, giving you more room for more effects. 

For example, to declare a RainbowCyclePS we create a pointer for it before the Arduino Setup() function: 

```
RainbowCyclePS *rainbowCycle;
```

Then in the Arduino loop(), we create a `rainbowCycle` using `new`, bind the pointer to it, and add it to the `effArray`: 

```C
rainbowCycle = new RainbowCyclePS(mainSegments, 30, true, 80); 
effArray[1] = rainbowCycle;
```
Note that using this alone will just keep creating RainbowCycles until the Arduino runs out of memory. For a full setup guide, see [Advanced Effect Control](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Effect-Control).