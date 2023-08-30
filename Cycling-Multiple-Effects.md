## Multiple Effects and Utilities:

> Note that this does not cover running multiple effects on the same segment set, see [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage#multiple-effects-on-one-segment-set).

The intended use of Pixel Spork is to create a number of effects and utilities, and then cycle through them as you please. In practice, that looks something like:

```C
//Create two effects and a utility: myStreamer (a StreamerSL), myTwinkle (a TwinkleSL), and myPB (a PaletteBlenderPS).
PaletteBlenderPS myPB(palette0, palette1, true, 30, 100);

TwinkleSL myTwinkle(mainSegments, myPB.blendPalette, 0, 1, 6, 6, 70);

StreamerSL myStreamer(mainSegments, myPB.blendPalette, 4, 3, 0, 8, 60);
````

The above code creates two effects and one effect utility. For this example, the actual details of the effects don't matter. 

We want to run each of the effects after each other, with the utility always being updated. To do this, we could write some code like:

```C
void loop(){ //The Arduino loop function
    
    //Since we want the palette blender utility to always be running, we update it with every loop cycle
    myPB.update(); 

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
        case 1: { //effect 1, myTwinkle
              //If we are just starting the effect, we need to do some setup, otherwise we update the effect
              if( !effectSetup ) {
                  effectRunTime = 10000; //Set the effect to run for 10 sec
                  effectSetup = true; 
              } else {
                myTwinkle.update();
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
        segDrawUtils::turnSegSetOff(mainSegments); //Clear the segment set to create a blank state for the next effect
     }
}
```
Assume that all the variables have been created elsewhere in the code. 

The code above cycles between the two effects, while also updating the `myPaletteBlender` utility. To cycle the effects, we use a switch statement (basically a more formal if(), else() chain) tied to `effectNum`. `effectNum` tracks what effect we're on. Each switch statement has a internal `if( effectSetup ){}` statement, that is used to swap between setting up the effect, and updating it. As part of this setup, we set the run time for the effect, `effectRunTime`. 

Once we've run over the switch statement, either setting up or updating an effect, we check the elapsed time since the effect started. If we're past the `effectRunTime`, we need to swap to the next effect. To do this, we increment the `effectNum`, using mod to wrap back to 0 once we've done each effect.
We record the start time of the next effect (technically we should do this in each effect's setup if() block, but there shouldn't be much time difference from looping back round, and this saves us repeating the code a bunch), and also set the `effectSetup` flag `false`, so we go to the new effect's setup if() block in the next loop.

Overall, the cycle looks like:
1. Start a loop cycle
2. Update() `myPaletteBlend` to update the blend palette.
3. Use the switch() to go to the current effect.
   1. 3a. If we haven't setup the effect, do so by setting a run time (and anything else we might want to change about the effect).
   1. 3b. If we have setup the effect, update it.
4. Get out of the switch and check elapsed time.
   1. 4a. If `effectRunTime` time has passed, swap to the next effect by incrementing the `effectNum` counter, and flag the next effect to be setup.
5. Loop back to the start for the next loop() cycle.

The above code can be adapted in every-which way; add more effects by adding more switch cases, make changes to each effect, its segment set or whatever in each effect's setup if() statement, change the next effect trigger to be a button instead of being time-based, etc. 

I have also written the [effect set](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Set) utility class to help manage multiple effects. It's not complete replacement for the above code, but it does help somewhat. 