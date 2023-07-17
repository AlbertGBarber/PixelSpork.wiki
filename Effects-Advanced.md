## Multiple Effects and Utilities:

> Note that this does not cover running multiple effects on the same segment set, see [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage#multiple-effects-on-one-segment-set).

The intended use of Pixel Spork is to create a number of effects and utilities, and then cycle through them as you please. In practice, that looks something like:

```C
//Create two effects, myStreamer, myLava, and myPaletteBlend
StreamerSL myStreamer(mySegmentSet, myPalette, 3, 3, 0, 10, 40);
LavaPS myLava(mainSegments, 20, 60, 30);
PaletteBlenderPS myPaletteBlend(myPalette, myPalettepalette2, true, 30, 100);

````

The above code creates two effects and one effect utility. For this example, the actual details of the effects don't matter. 

We want to run each of the effects after each other, with the utility always being updated. To do this, we could write some code like:

```C
void loop(){ //The Arduino loop function
    
    //Since we want the palette blender utility to always be running, we update it with every loop cycle
    myPaletteBlend.update(); 

    //Use a switch statement to switch between what effect is being run
    switch (effectNum) {
        case 0: { //effect 0, myStreamer
              //If we are just starting the effect, we need to do some setup, otherwise we update the effect
              if(!effectSetup) { 
                  effectRunTime = 10000; //Set the effect to run for 10 sec
                  effectSetup = true;
              } else {
                myStreamer.update();
              }
          }
          break;
        case 1: { //effect 1, mylava
              //If we are just starting the effect, we need to do some setup, otherwise we update the effect
              if(!effectSetup) {
                  effectRunTime = 10000; //Set the effect to run for 10 sec
                  effectSetup = true; 
              } else {
                myLava.update();
              }
          }
          break;
     }
     
     currentTime = millis();

     //Check if we need to move to the next effect based on the elapsed time and the effect's run time
     if( currentTime - effectStartTime > effectRunTime){
        effectSetup = false; //flag the effect to run its setup if() in the next case iteration
        effectNum = (effectNum + 1) % 2; //cycle to the next effect, using mod (%) to wrap back to 0 
        effectStartTime = currentTime; //Record the start time of the next effect
     }
}
```



## Temporary Effects:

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