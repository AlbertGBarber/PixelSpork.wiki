## Multiple Effects at the Same Time:

All effects have a `showNow` variable. If false, then the effect will be updated as normal, but it will skip displaying the physical pixels (the color data is still written to FastLED's led color buffer array, but it does not call FastLED `show()`). Writing out pixel data takes time, particularly when you have a large number of pixels. If you are only running one effect at a time, then `showNow` isn't useful, but if you are using multiple simultaneous effects, disabling `showNow` on all but one of them can minimize how often you write out pixel data. Note that this assumes your effects are running on different segment sets, if you want multiple effects on the same segment set, see [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage#multiple-effects-on-one-segment-set).

You do need to be careful disabling `showNow` with multiple simultaneous effects that have different update rates. It is not as simple as just setting the fastest effect to show only, because this can lead to your slower effects actually updating too slowly. Consider two effects with update rates of 60 and 80ms. If you set only the 60ms effect to show, the 80ms effect will actually wait 120ms before the first frame is filled in! 

To fix this, you need to set an update rate that hits both effects' update times. Unfortunately, the only way I can see to do this is by setting the effects' rates to be multiples of each other, ie set the fast effect to 40ms, or the slow to 120ms. The alternative is you just have to accept a lower overall frame rate as each effect updates independently. 

## Managing Dynamic Memory and Fragmentation:

### Dynamic Memory:

Whenever you create a new variable, effect, palette, etc, some of your micro-controller's memory needs to be allocated to store it. For most things, the memory is allocated at compile time. The Arduino IDE will tell you how much programming (Flash) and dynamic memory (SRAM) you're using after compilation. However, sometimes you don't know the size of a variable at compile time, or you need to be able to change its size during runtime. Consider an effect where we turn a set of LEDs on and off one at a time (see the [Fairy Lights](https://github.com/AlbertGBarber/PixelSpork/wiki/Fairy-Lights-(Seg-Line-or-Seg)) effect). To track the LED locations, we us an array. When we create the effect, we tell it how many LEDs we want to light up, so the compiler knows how large the location array will be and how much memory to reserve for it. But what if we want to change the number of twinkling LEDs? 

To have a variable number of twinkling LEDs, we also need a variable length location array. This means that we have to be able to re-size the array on the fly, and, consequently, change how much dynamic memory it's taking up. Your micro-controller only has a limited amount of dynamic memory, and there are no safeguards about running out of it. If we ask for too many LEDs, our program may just crash, or it may over-write existing memory leading to unexpected behavior. The compiler will not warn us about this -- it only checks the memory usage at compile time, it does not try to predict how much memory we might need in total. **If your code seems to be randomly crashing, or doing weird stuff, a memory issue is usually the culprit, be it related to space, fragmentation, or miss-handling of [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers).**

You can read more about micro-controller memory [here](https://cdn-learn.adafruit.com/downloads/pdf/memories-of-an-arduino.pdf).

### How do I Know if a Variable is Dynamically Sized (or Controls Something that is)?

If an effect uses a dynamically sized array or object, it should be noted on the effect's wiki page, usually after the effect's description (See [Fairy Lights](https://github.com/AlbertGBarber/PixelSpork/wiki/Fairy-Lights-(Seg-Line-or-Seg)) for an example of this). Also, any patterns created by the effect (usually using a [setPaletteAsPattern()](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions#common-functions) function) will by dynamic. In general, if an effect requires you to use a function to change a setting, that setting probably relates to something that's dynamically created. If you're ever in doubt, you can always search the effect's code for `malloc`, which is used to dynamically allocate memory.

### How Can We Manage Dynamic Memory?

1. **Don't change any dynamically sized effect/utility variables.** This basically side steps the issue by keeping everything static, so the memory usage reported by the compiler should be close to the runtime usage.

2. **Compile with dynamically sized variables set to their maximum.** Effects should always create their dynamic objects when they're initialized, with the objects memory being reported by the compiler, so by starting an effect's dynamic objects at their maximum size, you can confirm that you have enough space for them. For example, if I know that I won't have more than 20 twinkling LEDs, I can initialize my twinkle effect with the number of twinkles set to 20. This will reserve the memory for the 20 twinkles at compile time. I can later lower the number of twinkles without worrying about memory usage. This also has the added benefit of reducing memory fragmentation (see below). Note that **you should always cap any dynamic size related variables to a maximum value**. 

3. If you try (2.) above, but the compiler reports you don't have enough space (or you are close to the max) you'll need to get creative by:

   * **Upgrading to a micro-controller with more SRAM.** Sometimes the most boring answer is the easiest. I highly recommend swapping to a 32bit micro-controller over a typical 8bit Arduino. At the time of writing (2023), the [Wemos D1 Mini](https://www.wemos.cc/en/latest/d1/d1_mini.html) remains my pick for most projects, being small, very cheap, but with loads of memory (4MB SRAM vs 8KB for an Arduino Nano). Its pins are even 5V tolerant (for inputs, except A0), so moving from a 5V Arduino is relativity painless (if you need the more analog pins, you'll need a IO multiplexer). You could also consider an ESP32 or Teensy board, just be sure that it's [compatible](https://github.com/FastLED/FastLED/wiki/Overview#platforms) with FastLED.

   * **Limiting memory usage by only using what you need when you need it.** This only applies if you have multiple effects. If you only have a single effect, you're stuck with the options above. In most of my projects, I have a number of effects that I'm cycling through. I may not have enough memory to compile all my effects at their maximum size at the same time, but since I'm not using all the effects at once, I can reuse the same pieces of memory for each effect one at a time. The easiest way to do this is by using [temporary effects](https://github.com/AlbertGBarber/PixelSpork/wiki/Effects-Advanced#temporary-effects), which I explain below.

   * **Directly managing effects' memory.** If you can't or don't want to use a temporary effect, you can directly manage the dynamic portion of an effect by releasing it when you don't need it. **THIS IS A DANGEROUS TECHNIQUE THAT REQUIRES LOOKING AT THE EFFECT'S CODE.** You should only do this if you fully understand the effect and know exactly what you are doing! To release the dynamic memory, you must free() effect's dynamic memory pointers. You can easily find what you need to free() by checking the effect's destructor (~) in the effect's code. WARNING, before freeing palette and pattern pointers, double check that the effect has a function to re-create them. Most effects create dynamic palettes in their constructors, so you shouldn't free them (they should be small anyway). DO NOT try updating the effect after freeing the objects, this will almost certainly cause a crash.
    
        When you want to use the effect again, you'll need to re-create the dynamic memory objects. Each effect should have a function that will build the objects, usually something like `setNum<X>()` where <x> is the number of twinkles, a length, etc. Before you call the function be sure to set `alwaysResizeObjPS` to true to force the object to be created (see Fragmentation below for more info). Set it back to false once you're done. 

### Fragmentation:

Most micro-controllers' memory behaves like a big array. When an effect creates an object dynamically it asks the micro-controller to reserve a section of the memory array for the object. The micro-controller then searches for a section of the array that is large enough, and reports the start of the section to the effect. As time goes on, more of the memory array will be filled in, with new objects being slotted into whatever space is available. This is fine until we start de-allocating memory, which frees blocks of the memory array. If a new object is allocated to a freed section, it may not fill the section completely, leaving a gap or hole. The gap may be too small to practically fit anything, and over time, as we allocate and free more objects, the memory can become full of these holes. _It becomes fragmented._ Suddenly, the micro-controller is asked to create a new object (possibly an object it had been able to create during a previous loop() cycle) but now, because of the holes, there isn't a large enough section of free space. At this point the program crashes. 

You can read more about memory fragmentation [here](https://cpp4arduino.com/2018/11/06/what-is-heap-fragmentation.html).

Unfortunately, a lot of effects require some amount of dynamic allocation. To help avoid fragmentation, by default in Pixel Spork, **an effect's objects are only re-allocated if they need more memory**; they are never de-allocated (unless you're using temporary effects, see below). For example, lets say I start an effect with 20 twinkles (the effect creates an array to track their locations). I later increase the number of twinkles to 30, this will cause the array to be re-sized and re-allocated up to 30. Later still, I decrease the twinkles to 10. Internally, the effect tracks the decrease in twinkles, but because the twinkle array is already large enough **it is not re-sized**. **It is not shrunk to 10 -- it remains at size 30.** This helps avoid memory fragmentation by re-allocating memory only when absolutely necessary. All effects setup their dynamic objects when they are created, so **you should always try to initialize your effects with any dynamic variables at their maximum** (as determined by you, not their numerical limit!). 

The limited re-sizing is controlled by `alwaysResizeObjPS`, a global Pixel Spork variable. It is default to `false`, but when set `true`, any dynamically created objects will always be re-sized and re-allocated. **Note that this applies to _any and all_ dynamic objects across the whole library.** You can change `alwaysResizeObjPS` on the fly, so you can toggle it, setup an object, and then toggle it back. 

Note that overall, you to use more memory than your program actually needs at any given time. I chose this way because catching memory fragmentation is extremely tedious, causing random crashes, possibly hours after the program started. At least with memory, the compiler reports the initial memory usage, so you can get a feel for how much space your using. 

If you are having memory space issues, see point 3. of the dynamic memory section [above](https://github.com/AlbertGBarber/PixelSpork/wiki/Effects-Advanced#how-can-we-manage-dynamic-memory).

## Temporary Effects:

In most of my programs I have a set of effects that I cycle through, only using one or two effects at a time. However, in the library's examples, I always create all my effects at the start of the program. Since I don't need all of the effects at all times, creating them all at once is a waste of memory. Instead, I can create effects on the fly, use them, and then de-allocate them as temporary effects.

If this method saves memory, why don't I always do it? 

Because:

* **Temporary effects are far more likely to cause bugs**, especially if you don't know what you're doing. While a temporary effect is de-allocated, trying to update or change it in any way will crash your program, so you need to be careful to only adjust an effect when it is running (this can be trickier than it sounds).

* **You have to track your memory usage more closely.** The compiler will not report any RAM used by temporary effects. So your program may compile just fine, but then find it doesn't have enough memory to create one of your temporary effects. To be more sure that you have enough memory, you should compile you code with each temporary effect replaced with a pre-allocated version, doing this for one effect at a time and noting the memory usage. Even if you do this, you still may run into problems because some other piece of code may use dynamic memory that you were not aware of.

* **They can create memory leaks.** In C/C++, once memory is allocated, it is never de-allocated unless asked. So if you create a temporary effect, but forget to de-allocate it, the memory becomes locked. If you repeat this, eventually the micro-controller will run out of memory. This can be quite easy to do, because usually you access a temporary effect by tying a [pointer](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers) to it. If you change the pointer's address before de-allocating the effect, then the effect becomes "lost", and you cannot de-allocate it. 

* **They can cause memory fragmentation.** When you create temporary effect, you allocate memory for its variables. When you remove the effect, you de-allocate the memory. This can leave holes in your memory (see the fragmentation section above). There's no real way around this other than to program carefully. **Temporary effects should only exist for as long as they need to. If you have multiple effects at once, they should be allocated and the de-allocated at the same time. MAKE SURE that nothing is being dynamically allocated while your effect(s) is active. ** This is not such a worry if you are using Pixel Spork as your only library as long as you follow the fragmentation guidelines above, but I cannot speak for other libraries (although most shouldn't randomly re-allocate memory).

* **It only saves you RAM.** Using temporary effects only saves you the memory allocated for an effect's static and dynamic variables (stored in RAM), it will not save you any programming memory because the compiler still has to store the instructions for the effect even when it's not active. If you are running out of programming space, temporary effects will not help you. 

* **Creating and de-allocating effects takes time.** The micro-controller has to do work to create and de-allocate an effect. If you need to rapidly swap between effects, temporary effects may slow your program down. 

**Overall, you should avoid using temporary effects unless you absolutely need them.**

### Creating Temporary Effects:

I'll demonstrate temporary effects using an example below. In the example, I'll use an [Effect set](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Set) (see [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Cycling-Using-EffectSets) for an effect set example), which is a utility class that helps manage groups of effects and/or other utilities. The class also includes some features that make it easier to work with temporary effects.

In the example, I'll create a static [palette blender](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Blender) utility and a temporary [streamer (SL)](https://github.com/AlbertGBarber/PixelSpork/wiki/Streamer-(Seg-Line)) effect that we will re-create with each loop cycle. To keep the example focused, I'll omit most of the common setup code that defines our segment set, assigns the LEDs to a pin, etc.

The palette blender will be created like normal before the Arduino setup() function:
```C
//<Before Arduino setup()>
//Create two random palettes for the palette blender
CRGB palette1_arr[] = { colorUtilsPS::randColor(), colorUtilsPS::randColor() };
palettePS palette1 = {palette1_arr, SIZE(palette1_arr)};

CRGB palette2_arr[] = { colorUtilsPS::randColor(), colorUtilsPS::randColor() };
palettePS palette2 = {palette2_arr, SIZE(palette2_arr)};

//Create a palette blender utility, named "PB"
//Note that this is not a temporary effect/utility
PaletteBlenderPS PB(palette1, palette2, true, 30, 100);
```

We'll then create the effect set to store our palette blender and streamer:
```C
//<Before Arduino setup()>
//Create an effect array for the effect set, it is length 2 to store our palette blender and streamer effect
//Since we already have out palette blender, we can add it to the array.
//However, our streamer doesn't exist yet, so we'll set its array entry as nullptr
EffectBasePS *effArray[2] = {&PB, nullptr};

//Create an effect set, named "effectSet" using the effect array, with a destruct limit of 1, and a default runtime of 10000
EffectSetPS effectSet(effectArr, SIZE(effectArr), 1, 10000);

```
In the code above, we first create a two entry effect array (one entry for the palette blender and streamer). Note that, since we already have out palette blender, we can add it to the effect array (via its address) as `&PB`. We'll leave the second array index as `nullptr`, since we'll be using it for our streamer effect. 

We then use the array to create our effect set, named "effectSet". The effect set's constructor is slightly different from those in other examples, because we include an extra "destructLimit" value, 1. This helps us de-allocate our streamer effect. The effect set utility includes a function, `destructEffsAftLim()`, which calls the destructor of all effects/utilities in the set's effect array **at and after** the `destructLimit`, de-allocating them all at once. This is incredibly helpful for handling multiple temporary effects, because you can easily de-allocated them without having to manage them individually. 

However, typically, you'll have a set of utilities and/or effects, defined statically, as we've done with the palette blender, that you never want to de-allocate. By placing those utilities at the beginning of the effect set array, you can use the `destructLimit` to prevent them from being destructed. In our example, the palette blender is placed in the 0th index of our effect array, while the temporary streamer effect is placed in the 1 index. So, we set the `destructLimit` to 1 so that we only ever de-allocate the temporary effect. 

**Note that you must manage the destruct limit manually**. Tying to de-allocate a static effect/utility will cause a crash. 

With the effect set created, we need to create a pointer for our streamer effect. This will be explained later:
```C
//<Before Arduino setup()>
//Create a pointer for our future streamer effect
StreamerSL *strem;

//Some extra variables we'll need
bool effectSetup = false;
uint8_t effectNu = 0;
```

Finally, we get to our main loop() function:
(Note that I've added a switch statement, which isn't needed with one effect, but will help if you wanted to cycle through multiple effects)
```C
void loop(){
   
   //This switch statement isn't needed for our single streamer effect,
   //but typically you'd need one to cycle through multiple effects. 
   switch (effectNum) {
      case 0: default: {
          //If we are just starting the effect, we need to create it, add it to the effect set, and set a run time
          if ( !effectSetup ) {
            strem = new StreamerSL(mainSegments, PB.blendPalette, 4, 4, 0, 10, 50);
            effectSet.runTime = 10000;
            effectSet.setEffect(strem, 1);
          } else {
            //do stuff while the effect is active
          }
       }
       break;
   }
   
   //In the switch statement above, we always setup an effect if needed (see the "default" case is shared with case 0).
   //So we can move the effectSetup flag handling code out of each switch case statement.
   //The code below is run once an effect is setup, so that we flag it not to setup again.
   //This is very important when using temporary effects, because creating a new effect before de-allocating the old will create a memory leak
   if (!effectSetup) {
      def = true;
   }
   
   //update all the effects and utilities in the effect set
   effectSet.update();
   
   //The effect set will set its "done" flag to true once the "runtTime" has passed, ie the effect has run for its set runtime
   //At this point we want to de-allocate the temporary effect, and swap to the next one
   //set the effectSetup flag, so we know to setup the next effect in the switch statement above,
   //call destructEffsAftLim() to de-allocate any temporary effects,
   //and reset the effect set, which tells the set to start tracking the time for the next effect,
   if (effectSet.done) {
      //since we only have one effect, the effectNum will stay 0
      effectNum = 0;  //(effectNum + 1) % numEffects; use this for multiple effects
      effectSetup = false;
      effectSet.destructEffsAftLim();
      effectSet.reset();
   }

}
```

Overall, the code is almost identical to the [effect set cycling example](https://github.com/AlbertGBarber/PixelSpork/wiki/Cycling-Using-EffectSets). Each loop we create an effect if we need to, update the effects/utilities in the effect set, then check if we need de-allocate our temporary effect and start a new one. 

**There are two notable sections:**

1. Creating the temporary effect:
  ```C
  if ( !effectSetup ) {
     strem = new StreamerSL(mainSegments, PB.blendPalette, 4, 4, 0, 10, 50);
     effectSet.runTime = 10000;
     effectSet.setEffect(strem, 1);
  } ... etc
  ```
    Here we are creating the temporary streamer effect using `new`. **Remember that this allocates the effect using dynamic memory, which must be de-allocated once the effect is done, or you'll produce a memory leak.** Note that anything created with in the switch statement's `if()` is local to the statement. This means that any variables we create inside the `if()` only exist in the `if()`, including our streamer effect. To find the streamer from the rest of the code, we tie it to the `strem` pointer. **The pointer is our only access point to the temporary effect; it must not be re-assigned before the effect is de-allocated.** 

    After creating the effect, we add it to the effect array at index 1. (The palette blender is at index 0).

2. De-allocating the temporary effect:
  ```C
  if (effectSet.done) {
      //since we only have one effect, the effectNum will stay 0
      effectNum = 0;  //(effectNum + 1) % numEffects; use this for multiple effects
      effectSetup = false;
      effectSet.destructEffsAftLim();
      effectSet.reset();
   }
  ```
    In the code above, we are cycling to the next effect once the current effect has reached its runtime (`effectSet.done` is true). This is the same as in the effect cycling example linked above, but we include the line `effectSet.destructEffsAftLim();`. This line is critical, in that it de-allocates all the sets temporary effects past the `destructLimit` (as discussed above). If we don't call `destructEffsAftLim()` then the memory for the previous effects will never be de-allocated, creating a memory leak. 


