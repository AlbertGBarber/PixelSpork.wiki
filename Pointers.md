## Intro:

Pointers are certainly one of the more intimidating aspects of C/C++, especially for newer programmers. In this library, I try to shield you from having to work with pointers directly as much as possible, but there are occasions where they are needed, so I am providing this guide to some of their more common uses.

## Pointer Basics:

You can skip this section if you are already familiar with pointers ([skip](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers#common-pointer-usage-in-this-library)).

When you upload a program to a micro-controller, you are storing the program in it's memory. This includes all the program's variables, and any that may be created as the program runs. These variables all have an address that tells the program where the variable is physically stored in memory. So when the program asks for the value of a variable, it's actually asking to read the value of memory at the address of the variable. For most variables, the address is the variable's name. 

For example, think of a house as a program/micro-controller (for this example it's easier to think of them as one and the same). Inside the house are various items, like furniture, books, etc. These are our variables. I might ask you to tell me the color of the couch in the living room on the ground floor. The couch's color is value, while its physical location is its memory address. 

Pointers are variables that store the memory address of another variable. In the previous example a pointer would be a note telling you the location of the couch. To use the pointer, I'd ask you to tell me the color of the couch listed on the note. 

Pointers also allow you to change the variable they're pointing at. I could ask you change the color of the couch (if you can!), or move it around, for example.

Pointers are declared via two methods: using the Address-of Operator (&) or the Dereference operator (*). 

### A pointer using the Address-of Operator (&) will have the value of the address itself.

For Example:

        foo = &bar; 

Will set the value of `foo` to the address of `bar`. Using the house example, it's like copying the couch note. 

### A pointer using the De-reference operator (*) stores the value at the address.

For Example:

        foo = *bar;

Will set `foo` equal to the value pointed to by `bar`. Using the house example, it's like copying the color of the couch.

### Combining these allows you to store variables remotely using pointers:

For Example:

       myVar = 10; //Create a variable of value 10
       *ptr = &myVar; //Create a pointer, pointing to myVar

If we output `*ptr` we get 10, but critically, because `ptr` is tied to the address of `myVar`, if `myVar` is changed, the value of *ptr also changes.
Returning to the house example, if the couch color is changed, and I ask you to use the note, then you'll report the changed couch color. 

Not only that, but you can use the pointer to change the value of myVar:

      *ptr = 20;

Will change the value of `myVar` to 20. This is because we're changing the value at the pointer's address, which is shared with `myVar`. In the house example, I can ask you to change the color of the couch on the note (assuming you can do that!), and the color will be changed for everyone.

### This is even more useful in the case of arrays and other objects:

For example, say we have an array:

      myArray[3] = {1, 2, 3};

If we want to pass this array to function like `myFunt(myArray)`, we'd need to copy the whole array object into the function as a new variable. Not only is this slow, and a waste of memory to store the copy, but it also prevents you from changing the original array, because your copy is local to the function. 

Instead, if we create a pointer to the array, and pass it to the function:

      *ptr = myArray; //Note that we don't use &myArray here, this is a specific interaction in C for arrays.
      myFunct(ptr); 

We can access and change the array from the function. In Arduino, this would look like:

To read a value:

      myVar = ptr[0]; 

Where [0] indicates the value of the array at the 0th index.

To write a value:

      ptr[0] = 5; 

Would set the 0th array index to 5.

### For pointers to objects other than arrays, you use (->) to access the object members.

For example, say we have a pointer to a SegmentSet:

      *ptr = &mySegmentSet;

We'd access the segmentSet's variables via (->):
     
       ptr->numSegs; //numSegs is a variable in the mySegmentSet object

### Pointers are always typed to match what they're pointing at. This tells the program how to read what's at the pointer's address. 

For example:

       int *ptr;

Declares a pointer to an int, while:

       SegmentSet *segSetPtr;

Declares a pointer to a `segmentSet`.

Returning to the house and note example again, I would tell you that the note was for a couch, not for some other piece of furniture. So, when you went to the location on the note, you'd know to look for a couch.

In most cases, if a pointer is declared incorrectly, the Arduino compiler will let you know, usually by telling you the types don't match.

## Common Bugs:

By design, pointers don't have a lot of safeguards. This allows you to create some truly mysterious bugs. 

The most common bug is creating a pointer without an address (ie `int *ptr;`). The address will default to whatever random value is in memory at the time, causing the pointer to point to a random bit of memory. Reading the pointer is still fairly harmless, you just get random junk back, but trying to change what's at the pointer's address is a mess. Maybe you get lucky, and you write to an empty bit of memory, or maybe you write over any existing variable, and possibly breaking anywhere from everything to nothing at all. 

Due to the randomness, a program may appear to work fine, even for a long time, but then mysteriously crashes, or, even worse, everything does continue to work, but a rogue pointer mysteriously changes a variable, causing unexpected behavior (and often tricking you into trying to de-bug a section of perfectly functioning code, while the actual bug is  elsewhere with the pointer). 

The simple way to avoid these types of bugs is to **always set a pointer's address when creating it. If there is nothing for it to point to, set it to  `nullptr` (NULL)**. Having a null pointer may still cause your program to crash, but it will be predictable, and at the exact point where you try to use the pointer. Likewise, make sure whatever your pointer points to has a value, pointing a pointer to an unassigned variables (ie `int a`, where the value of `a` is not set), otherwise you'll just be reading back junk.

There are a number of other common bugs, but you're less likely to encounter them when using this library. You can read more about them [here](https://www.acodersjourney.com/top-20-c-pointer-mistakes/).

## Common Pointer Usage in This Library:

There are four common ways you may encounter or use pointers in this library:

### 1. For pointing an effect variable, such as a background color, the update rate, etc to a variable outside the effect. 

Because pointers allow you to tie one variable to another, it is useful for some effect variables to be pointers. The exact pointers will vary from effect to effect, but they should be recorded in the effects' documentation. There is a common setup to these pointers that I'll go over below:

Using the effect update rate as an example:

The update rate (*rate) for every effect is a pointer. By default it's bound to `rateOrig`, which equals the rate provided in the constructor.
In code form:

        rateOrig = Rate; //Rate is provided as a constructor argument        
        rate = &rateOrig; //Bind the effect's rate pointer to rateOrig

So, to change the rate, you can change `rateOrig`, or you can tie the rate pointer to an external variable.
For Example:
        
        //Changing the rate directly by setting the rateOrig var
        yourEffect.rateOrig = 80;
        
        //Binding the rate pointer to newRate, an external var
        uint16_t newRate = 80;
        yourEffect.rate = &newRate; 

Note that, if once the rate is bound to `newRate`, any changes to `newRate` will also change the effect's rate. This is great for easily controlling the rates of multiple effects, without having to update each rate individually. Further note, that because `rate` no longer points to `rateOrig`, changing `rateOrig` will not effect the update rate. 

Other effect pointers usually follow a similar setup, such as the background color (`bgColor`), which is a pointer, and by default bound to `bgColorOrig`. Any of these kind of single variable pointers should be called out as part of the effect documentation.

### 2. Object pointers within effect, such as palettes, patterns, etc.

The easiest way to pass objects to effects is via a pointer. The effect will have a corresponding pointer variable to store the address.
For example, one of the constructors for the `LavaPS` effect takes a palette address as an argument:

        LavaPS(SegmentSet &SegSet, palettePS &Palette, uint16_t BlendSteps, uint16_t BlendScale, uint16_t Rate);
        //                                  ^------The palette address argument  

(Any arguments using an & or * will be passed via address/pointer)

Meanwhile, the effect has a palette pointer variable, which is then bound to the passed in palette:

        PalettePS *palette; //The effect's palette pointer is declared in the class definition
        palette = &Palette; //During construction, the palette pointer is bound to the passed in palette address

Usually these pointers are public, so you can change the effect's palette by binding it to a new palette.
For example:

        yourLavaEffect.palette = &cybPnkPal; 

Will change your lava effect palette to point to the cybPnkPal, which will then be used for the effect's colors. As with other pointers, if you change the colors in the cybPnkPal, these will also be reflected in the effect. 

You can also change an effect's palette using any [palette function](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Functions). For example, to shuffle the lava effect's palette you would:

        paletteUtilsPS::shuffle(*yourLavaEffect.palette); //shuffle(&palette), where *yourLavaEffect.palette is the address of the lava effect's palette

A similar case will be true for most objects passed via pointer (ie using a & or *). For instance a pattern will be tied to a pattern pointer, and could be modified using [pattern functions](https://github.com/AlbertGBarber/PixelSpork/wiki/Pattern-Functions).

### 3. Pointers are used when creating more complex objects, such as [SegmentsSet](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics), [paletteSets](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Basics), [particleSets](https://github.com/AlbertGBarber/PixelSpork/wiki/Particle-Struct-Info), etc.

In some cases, we need to store an array of objects, like an array of `Segments`. The easiest way to do this is with an array of pointers. Each pointer in the array points to an object. 

These complex arrays will all usually be declared in a similar way. Using a `paletteSet` as an example:
```C
    //(assuming you've already declared palettes 1 and 2, etc)
    palettePS *paletteArr[] = { &palette1, &palette2 }; //The array of pointers to palettes
    paletteSetPS paletteSet = {paletteArr, SIZE(paletteArr)}; //The paletteSet struct
```
The first line creates the array of pointers, filling it with addresses of palettes 1 and 2. The second line creates the `paletteSet` struct, which contains a pointer to the `paletteArr` and the length of the array. 

With these more complex objects, I always provide a sample declaration as part of the object's documentation (the above palette example is take from the [palette](https://github.com/AlbertGBarber/PixelSpork/wiki/Palette-Basics) docs), so hopefully you'll be able to get it working even if you don't 100% understand how it works. Note that you should usually create these objects at a global scope (before the Arduino Setup() function), to ensure that all effects have access to them. 

### 4. Pointers are used when creating effects for use with an [EffectSet](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Set)

An `EffectSet` contains an array of pointers to effects. When the set is updated, the update() functions of all of the effects in the array are called, making it easy to update groups of effects at once. 

To create the array of pointers, we start by declaring the array:

      EffectBasePS *effArray[2] = {nullptr, nullptr}; //an effect array of length 2, space for 2 effects

Note that the array has the type `EffectBasePS`, this the base object that all effects inherit from. Also note that we initialize both the array's pointers to `nullptr`. Even though we will fill them in, it's good practice to initialize them to null to prevent bugs. 

Next we declare a two effects. This can be done in a couple of ways: 

#### A. Declare the effect before the Arduino Setup() function. 

This pre-allocates the memory for the effect during compile, and is best used for utility effects, such as palette blending, update rate controls, etc, because you may want to keep them active for multiple effects.

For example, declaring a palette blender: 

      PaletteBlenderPS paletteBlender(palette1, palette2, true, 30, 100);

To add it to the `effArray`, we need to add it by address as part of the Arduino Setup() function:
    
      effArray[0] = &paletteBlender;

#### B. Declare the effect during runtime using `new`.

This creates the effect dynamically by allocating memory for the effect during runtime. Once an effect is finished, you can free it (using functions from the EffectSet), freeing the memory, giving you more room for more effects. 

For example, to declare a RainbowCyclePS we create a pointer for it before the Arduino Setup() function: 

      RainbowCyclePS *rainbowCycle;

Then in the Arduino loop(), we create a `rainbowCycle` using `new`, bind the pointer to it, and add it to the `effArray`: 
      
      rainbowCycle = new RainbowCyclePS(mainSegments, 30, true, 80); 
      effArray[1] = rainbowCycle;

Note that using this alone will just keep creating RainbowCycles until the Arduino runs out of memory. For a full setup guide, see [Advanced Effect Control](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Effect-Control).











