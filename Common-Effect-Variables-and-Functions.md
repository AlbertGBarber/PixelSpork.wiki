## Common Variables and Functions:

While each effect and utility is different, there are some frequently repeated settings and functions, which I will group together here (rather than repeating them on every wiki page). Repeating common variable names should also help you understand effects more easily. 

### Common Variables:

* bool **[showNow]()** (default true) -- All effects have this setting. If false, then the effect will be updated as normal, but it will skip displaying the physical pixels (the color data is still written to FastLED's led color buffer array, but it does not call FastLED `show()`). Writing out pixel data takes time, particularly when you have a large number of pixels. If you are only running one effect at a time, then `showNow` isn't useful, but if you are using multiple simultaneous effects, disabling `showNow` on all but one of them can minimize how often you write out pixel data. Note that this assumes your effects are running on different segment sets, if you want multiple effects on the same segment set, see [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage#multiple-effects-on-one-segment-set).

You do need to be careful disabling `showNow` with multiple simultaneous effects that have different update rates. It is not as simple as just setting the fastest effect to show only, because this can lead to your slower effects actually updating too slowly. Consider two effects with update rates of 60 and 80ms. If you set only the 60ms effect to show, the 80ms effect will actually wait 120ms before the first frame is filled in! 

To fix this, you need to set an update rate that hits both effects' update times. Unfortunately, the only way I can see to do this is by setting the effects' rates to be multiples of each other, ie set the fast effect to 40ms, or the slow to 120ms. The alternative is you just have to accept a lower overall frame rate as each effect updates independently. 

**Finally, no matter how you configure you effects, make sure your "showing" effect is the last to be updated! ** Otherwise it will display before the other effects have been updated.

* uint16_t **[rate]()** -- This sets the effect's update interval in ms. Every effect has a rate. Note that the rate is a pointer, so that you can tie it to an external variable. This is explained in more detail in [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect).

* palettePS **[palette]()** -- This is the set of colors that an effect will use when drawing. See [palettes](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Basics) for more info. Note that the `palette` effect variable is almost always a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#2-object-pointers-within-effect-such-as-palettes-patterns-etc).

* patternPS **[pattern]()** -- Is a pattern used for drawing the palette colors. See [patterns](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Basics) for more info. Note that the `pattern` effect variable is almost always a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#2-object-pointers-within-effect-such-as-palettes-patterns-etc).

* CRGB **[bgColor]()** and **[bgColorOrig]()** -- The background color for an effect. Note that the `bgColor` is usually a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#1-for-pointing-an-effect-variable-such-as-a-background-color-the-update-rate-etc-to-a-variable-outside-the-effect). By default it's pointed to `bgColorOrig` during construction:
> ```
>  bgColorOrig = BgColor; //BgColor is provided as a constructor argument        
>  bgColor = &bgColorOrig; //Bind the bgColor pointer to bgColorOrig
> ```
> To change the bgColor, you can either change the bgColorOrig: 
> ```
>  yourEffect.bgColorOrig = newColor;
> ```
> Or change where it points to:
> ```
>  yourEffect.bgColor = &newColor;
> ```
> See [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers) for more details.

* uint8_t **[colorMode]()** and **[bgColorMode]()** (default 0) -- Sets the [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) that will be used with either the drawn or background pixels. The distinction between drawn and background pixels is generally that drawn pixels have been modified by the effect, while background pixels have not. This probably more easily understood by viewing an effect rather than in words. _A lot_ of effects have these settings. The default of 0 means the effects will just use colors as they normally would (from a palette, chosen at random, etc). 

* bool **[fillBg]()** (usually default false) -- Some effects only modify a small number of pixels at a time. This is helpful for keeping the program fast, but in some cases, particularly when using an animated background via a [colorMode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes), you want to re-draw all the pixels. Setting this true will fill in all the pixels every update cycle (usually with a background color and background color mode). Note that for large amounts of pixels, this may decrease performance.

* uint8_t **[randMode]()** (or similar, default 0) -- Sometimes an effect will have multiple ways for choosing colors, which will usually be selected by a mode value. The effect wiki page will have a list of the modes, but usually 0 will draw the effect as normal, 1 will use completely random colors, and 2/3 will pick colors from the palette at random (if there is one), one mode allowing the same color to be chosen repeatedly, with the other keeping colors unique. 

* uint16_t **[pauseTime]()** and bool **[paused]()** (default 0 and false) -- Mostly used in [Utility Classes](https://github.com/AlbertGBarber/PixelSpork/wiki/Utility-Classes-Basics). Will pause the effect for the `pauseTime` in ms after the effect has finished some action, at which point the `paused` flag will be set true. For example, the [PaletteBlender](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Blender) utility has an optional `hangTime` that starts once it has finished blending from one palette to the next, once the pause time is over, the blender will start blending to the next palette. 

* uint16_t or uint8_t **[numCycles]()** (or similar) -- This is usually a reference variable that tracks how many update cycles an effect has completed. 

### Common Functions:

* void **[setPaletteAsPattern()]()** -- Only featured in effects that use patterns. Sets the effect [pattern](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Basics) to match the current effect [palette](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Basics). For example, for a palette length 5, the pattern would be {0, 1, 2, 3, 4}, which is each color in the palette in order. 

* void **[reset()]()** -- Usually calling this function restarts the effect from the beginning.

## A Common Struct:

Unlike in many newer programming languages, arrays in C simply consist of the array itself, rather than storing extra information, such as the array's length. This makes passing the arrays to functions and classes somewhat annoying because you need to pass the array and its length as separate arguments.  

In PixelSpork, rather than using arrays directly, I typically use a struct consisting of a pointer to the array, and the array's length. 

A generic setup is shown below:

```C
struct myStruct {
  uint8_t *structArr; //pointer to an array of uint8_t's 
  uint8_t myArrayLength; //The array's length
} ;
```

The struct can be passed to functions and classes, giving them access to the array and its length in one package. Note that I use a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers) to target the array, which keeps memory low by keeping the struct small (only storing the array's address) and ensures that there's only one copy of the array for the whole program, rather than a new copy for each struct. 

You'll see this kind of structure repeated numerous times for [palettes](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Basics), [patterns](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Basics), etc.

To create an instance of the struct you would:

    uint8_t myArray[] = { 1, 2, 3 }; //Create an array of uint8_t's
    myStruct newStruct = { myArray, SIZE(myArray) } //Create the struct using the array and its length

Where the first line creates an array of uint8_t's, and the second creates the struct, `newStruct`, by tying the struct's `structArr` to `myArray`'s address and setting the `length` equal to the array's length.

> Note that we use the built-in macro, `SIZE()`, to determine the array's length. This makes our code easier to adjust in the future. For example, if we were using "3", for the pattern length input, we would have to change it if we ever added or removed colors from our pattern. To make things worse, this would not be caught by the compiler, so if you forgot to change it, you could easily try to read off the end of the pattern.

**Warning: if you need to create a struct before you've created the array, use `nullptr` for the array's address and 0 for its length, ie `{ nullptr, 0 }`. This will help prevent and catch bugs.**

Usually access to the struct's members will be provided by helper functions, but you can access them directly like:

```C
  myStruct.structArr[0] = 5; //set the value of the 0th array member to 0
  uint8_t len = myStruct.length; //Store the struct's length in len
```