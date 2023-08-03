## Using Effect Sets:

[Effect sets](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Set) are a utility class made to help control and cycle effects. They allow you to update all your effects and utilities together, while automatically tracking the time elapsed. Lets re-do the previous example using an effect set.

Before we create our effects and utilities, we need to create the effect set:

```C
//Effect sets use an array of effect pointers to control effects
//The length of the array should be the maximum number of effects and utilities you plan to have running at the same time
//In our case, that is 2 -- we have two effects and one utility, we plan on running the utility constantly, but only one effect at a time
//Note that we set all the pointers in the array to nullptr, which helps prevent crashes
EffectBasePS *effArray[2] = {nullptr, nullptr}; 

//Create the effect set using the effect array above, its length (2), and a run time (10000 ms)
EffectSetPS effectSet(effArray, SIZE(effArray), 10000);
````
The code above creates our Effect Set, named `effectSet`. To create the set, we first make an array of effect [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers). If you don't fully know what a pointer is, that's okay! For now, just think of the array as a list of effects. The length of the array is the maximum number of effects and utilities we plan to have running at the same time. In this case, that length is 2 -- we have two effects and one utility, we plan on running the utility constantly, but only one effect at a time. 

> Note that when we create the array, we set all of its members to `nullptr`. **You should always do this**. Effect Set is programmed to skip over any null effect pointers, but if you leave the array blank, the set will think there's an effect there and try to update it, crashing your program!

With the array created, we can create the Effect Set. It takes the array, its length, and an effect run time, in our case 10000ms. 

> Note that we use the SIZE() macro to automatically get the array's length. This makes our code easier to adjust in the future. For example, if we were using "2", for the array length argument, we would have to change it if we ever changed the effect array. To make things worse, this would not be caught by the compiler, so if you forgot to change it, you could easily try to read off the end of the array.

With the effect set created, we can create our effects like in the previous example:

```C
//Create two effects and a utility, myStreamer, myLava, and myPaletteBlend
StreamerSL myStreamer(mySegmentSet, myPalette, 3, 3, 0, 10, 40);
LavaPS myLava(mainSegments, 20, 60, 30);
PaletteBlenderPS myPaletteBlend(myPalette, myPalettepalette2, true, 30, 100);
````

Whenever we update the effect set, it will automatically update all the effects in the set. We want to cycle between the Lava and Streamer effects, so we'll need to swap them in and out of the effect set during runtime, but we always want to be updating the PaletteBlender utility, so we can add that to the effect set now (in the Arduino Setup() function):

```C
effectSet.setEffect(&myPaletteBlend, 0);
```

To add `myPaletteBlend` to the Effect Set, we use the `setEffect` function, which takes a pointer to an effect (hence the "&"), and where in the effect array the new effect should go. In this case, we place `myPaletteBlend` in the first index (0) of our effect array. 

Now let's move on to the main Arduino `loop()`, it looks somewhat similar to the loop from the original example:

```C
void loop(){ //The Arduino loop function

    //Use a switch statement to switch between what effect is being run
    switch ( effectNum ) {
        case 0: default: { //effect 0, myStreamer
              //If we are just starting the effect, we need to add it to the effect set, and set a run time
              if( !effectSetup ) { 
                  effectSet.setEffect(&myStreamer, 1); //add the effect to the effect set
                  effectSet.runTime = 10000; //set the effect to run for 10 sec
              } else {
                  //We could add more code here that would run while the streamer is running
              }
          }
          break;
        case 1: { //effect 1, myLava
              //If we are just starting the effect, we need to add it to the effect set, and set a run time
              if( !effectSetup ) {
                  effectSet.setEffect(&myLava, 1); //add the effect to the effect set
                  effectSet.runTime = 10000; //set the effect to run for 10 sec
              } else {
                  //We could add more code here that would run while the lava is running
              }
          }
          break;
     }
     
     //In the switch statement above, we always setup an effect if needed (see the "default" case is shared with case 0).
     //So we can move the effectSetup flag handling code out of each switch case statement.
     //The code below is run once an effect is setup, so that we flag it not to setup again.
     if( !effectSetup ){
         effectSetup = true;
     }
     
     //update all the effects and utilities in the effect set
     effectSet.update();
     
     //The effect set will set its "done" flag to true once the "runtTime" has passed, ie the effect has run for its set runtime
     //At this point we want to switch to the next effect, so we increment the effectNum (wrapping back to 0 if needed),
     //set the effectSetup flag, so we know to setup the next effect in the switch statement above,
     //and reset the effect set, which tells the set to start tracking the time for the next effect. 
     if ( effectSet.done ) {
        effectNum = (effectNum + 1) % 2;
        effectSetup = false;
        effectSet.reset();
        segDrawUtils::turnSegSetOff(mainSegments); //Clear the segment set to create a blank state for the next effect
    }
}
```

The overall code structure is the same as the first example; each loop cycle we either setup or update our utility and effect, swapping to the next effect after a set time. However, Instead of updating and timing the effects ourselves, we use the effect set. Lets go over the changes line by line:

First, in the switch case, we have:

```C
if( !effectSetup ) { 
   effectSet.setEffect(&myStreamer, 1); //add the effect to the effect set
   effectSet.runTime = 10000; //set the effect to run for 10 sec
} else {
   //We could add more code here that would run while the streamer is running
}
```
The first part of the `if()` adds the streamer/lava effect to the effect set using the `setEffect()`. Note that the effect is added to the "1" index of the effect array. If we added it to the 0th index, we would be overwriting the `paletteBlender` that is already there. we also set the run time (10 sec) for the effect using `effectSet.runTime`. Technically we don't need to do this, because the runTime was already set to 10 sec when the effect set was created, but setting it when we setup an effect keeps things clear and makes it easier to adjust later. 

The if's `else{}` clause allows you to do things while the effect is running. You could change the streamer's palette, speed, etc, or something outside the effect, like the segment set's direction. Note, that the `else{}` isn't needed in the example, but I left it there for educational purposes. 

Next, with the effect set up, we can start updating it. To do this we call `effectSet.update()` every loop cycle, updates all the effects and utilities in the set's effect array. We don't need to update each effect manually, the set does it all for us. The set will also skip over any empty array entries, as long as they are set to `nullptr`.

Finally, we need to handle cycling to the next effect:

```C
if ( effectSet.done ) {
     effectNum = (effectNum + 1) % 2;
     effectSetup = false;
     effectSet.reset();
     segDrawUtils::turnSegSetOff(mainSegments); //Clear the segment set to create a blank state for the next effect
}
```

Effect Sets monitor the time elapsed since they were last reset. If the time reaches the set `runTime`, then the effect set is finished, and its `done` flag is set to true. This tells us that it's time to cycle to the next effect. The cycling code is similar to the first example, where we increment the `effectNum` to the next effect, and set the `effectSetup` to set up the next effect. We also `reset()`, which tells it a new set of effects are starting. 

That's all for this example. You can read the full specs of Effect Sets [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Set), including info on how to set them to run indefinitely.

Effect Sets may seem like they don't do enough to be worth using, but this is by design. There are soo many different ways you can setup groups of effects or segment sets, and ways you may want to trigger changing effects, that trying to build that into one utility would be too complex. Likewise, when you are managing more complex setups, such as having a lot of utilities, having an effect that lasts across multiple cycles, or using multiple segment sets and effects, having a way to group and mass update effects is really handy. 

