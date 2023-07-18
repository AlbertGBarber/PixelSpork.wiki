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
    switch ( effectNum ) {
        case 0: { //effect 0, myStreamer
              //If we are just starting the effect, we need to do some setup, otherwise we update the effect
              if( !effectSetup ) { 
                  effectRunTime = 10000; //Set the effect to run for 10 sec
                  effectSetup = true;
              } else {
                myStreamer.update();
              }
          }
          break;
        case 1: { //effect 1, mylava
              //If we are just starting the effect, we need to do some setup, otherwise we update the effect
              if( !effectSetup ) {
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
     if( currentTime - effectStartTime > effectRunTime ){
        effectSetup = false; //flag the effect to run its setup if() in the next case iteration
        effectNum = (effectNum + 1) % 2; //cycle to the next effect, using mod (%) to wrap back to 0 
        effectStartTime = currentTime; //Record the start time of the next effect
     }
}
```
Assume that all the variables have been created elsewhere in the code. 

The code above cycles between the two effects, while also updating the `myPaletteBlender` utility. To cycle the effects, we use a switch statement (basically a more fomal if(), else() chain) tied to `effectNum`. `effectNum` tracks what effect we're on. Each switch statement has a internal `if( effectSetup ){}` statement, that is used to swap between setting up the effect, and updating it. As part of this setup, we set the run time for the effect, `effectRunTime`. 

Once we've run over the switch statement, either setting up or updating an effect, we check the elapsed time since the effect started. If we're past the `effectRunTime`, we need to swap to the next effect. To do this, we increment the `effectNum`, using mod to wrap back to 0 once we've done each effect.
We record the start time of the next effect (technically we should do this in each effect's setup if() block, but there shouldn't be much time difference from looping back round, and this saves us repeating the code a bunch), and also set the `effectSetup` flag `false`, so we go to the new effect's setup if() block in the next loop.

Overall, the cycle looks like:

Start a loop cycle --> update() myPaletteBlend --> use the switch to go to the current effect --> if we haven't setup the effect, do so by setting a run time (and anything else we might want to change about the effect), if we have setup the effect, update it --> get out of the switch and check elapsed time --> if `effectRunTime` time has passed, swap to the next effect by incrementing the `effectNum` counter, and flag the next effect to be setup --> loop back to the start.

The above code can be adapted in every-which way; add more effects by adding more switch cases, make changes to each effect, its segment set or whatever in each effect's setup if() statement, change the next effect trigger to be a button instead of being time-based, etc. 

I have also written the [effect set](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Set) utility class to help manage multiple effects. It is mainly focused on handling temporary effects, as I'll discuss below, but I works fine with normal effects as well!

## Temporary Effects and Using Effect Sets:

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