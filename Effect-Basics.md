## Creating Effects and Running:

In PixelSpork, every effect is contained in it's own class. To create an instance of an effect, you call its constructor.

For example, to create an instance of the `RainbowCyclePS` effect you would write:

      RainbowCyclePS rainbowCycle(mainSegments, 30, true, 80); 

The first part of this statement, `RainbowCyclePS`, is the effect name, while the second, `rainbowCycle`, is the name of the instance of the effect. The instance name can be anything you like. The arguments in brackets, `(mainSegments, 30, true, 80)`, specify the options for the effect, including what `segmentSet` it will be drawn on (more on that below), how quickly the effect updates, and may others. The number and types of arguments correspond to one of the effect's constructors (effects can have multiple constructors with different sets of options for different situations).

You can have as many instances of an effect as you like (as long as you have enough memory). They would all be unique from one another, having their own settings, and being updated and drawn independently.

In the example above, we were using this constructor from `RainbowCyclePS`:

     RainbowCyclePS(SegmentSet &SegSet, uint16_t Length, bool Direct, uint16_t Rate);

You can match up the arguments with those in the example above, so our `rainbowCycle` will be drawn on `mainSegments`, the rainbows will be length 30, move in the "true" (positive) direction, with an update rate of 80ms.

Each effect has it's own dedicated wiki page, that explains in detail, what the effect does, its constructors, settings, etc. 

Note that there is an alternative way to create effects involving pointers, which is handy when managing multiple or temporary effects. This method is best explained in the [Advanced Effect Control](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Effect-Control) example.

## Updating and Drawing Effects:





Add notes about color pointers for background colors, palettes, patterns, etc

Add notes about common effect vars, rate, drawNow, fillBG, colorModes, randMode, setPaletteAsPattern(), numCycles