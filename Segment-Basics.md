> For the full, raw code specs segment sets, segments, and sections, see [Segment Set Class Notes](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Set-Class-Notes), [Segment Class Notes](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Class-Notes), and [Section Struct Notes](https://github.com/AlbertGBarber/PixelSpork/wiki/Section-Struct-Notes).

> Jump to quick notes.

## What and Why Are Segments Sets:

Segments Sets are basically the reason for this library's existence. Many years ago, when I first started working with addressable LEDs, I quickly ran into some frustrating limitations. You see, while addressable LEDs are undoubtedly smart, they are also purposefully dumb. Each LED knows nothing of its location within all the LEDs -- all it knows is how to light-up and receive/pass-on lighting info from the neighboring LEDs. Overall this is not a bad thing, it keeps the LEDs cheap and fast, while making it easy to connect and write to them. However, you are limited to using the LEDs as a single line in whatever orientation you wired them in. 

Before writing this library, I looked into ways of virtually organizing my LEDs. The most obvious solution was to use an array or 2D matrix to arrange the LEDs. This is fine, but defining the array is tedious because you have to list all the LEDs, and it takes up quite a bit of memory, with the problem only getting worse the more LEDs you have. Likewise, for 2D effects, I found matrices unintuitive. Sure, they work great if your LEDs are already arranged in an 8x8 or 16x16 matrix, but what if they're setup in rings, or as part of a complex shape like a [dodecahedron](https://www.instructables.com/Desktop-Sized-Infinity-Dodecahedron/). In these cases you have to "squeeze" the shape into a square matrix, usually by defining a bunch of virtual "dummy" LEDs to fill in gaps. For me, this wasn't a very satisfying solution. 

Segments Sets are my solution to virtually arranging LEDs. Instead of trying to "squeeze" your shape into a matrix, you define your shape by grouping sets of LEDs together, translating it directly from the physical to the virtual. For example, lets say you have a set of nested led rings, which you want to organize into a radial 2D disk, as shown below:

<p align="center">
   <img align="left" width="35%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Images/neopixel-ring-01-800x800.jpg" alt="Set of Neopixel Rings">
</p>

To create the disk shape, you would first group the LEDs by what ring they are in, separating each ring into an individual segment. You would then group the segments together using a segment set, creating the disk. To me, this is intuitive because you are describing the shape as you see it. I'll explain each of the steps to create segment sets later, but if you just want to jump into code, I have a full example for the disk (with code) [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Ring-Segments-Example). 

When the disk is used in effects, its 2D aspects are worked out on the fly -- the code determines how the rings "squeeze" into a 2D matrix. Not only does this mean that _you_ don't have to do any of the "squeezing", but you can also manipulate segments at run time -- swap them around, change their directions, [color mode](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) and more. Using Segments Sets also makes it easier to define more complex shapes, such as splitting the disk into two halves. 

While Segments Sets are aimed at describing 2D shapes, they also work perfectly well for describing 1D shapes (ie a line of pixels). With the rings above, if I wanted to chain all the rings together into one line, I'd just use a single segment containing all the LEDs. 

However, all of this does come some tradeoffs -- while, in most cases, segments should take up less memory than a traditional matrix, they require more CPU performance because more work is being done at run time to get the LED locations. In general, the more _complex_ (how many segments and sections there are, not how long or large!) your segments are, the larger the performance hit will be. In practice, when testing on an ESP8266 with a simple segment set, you can easily get above 1000 LEDs on a single pin before you start to see slow-downs (with a good chunk of the slow-down probably coming just from writing to the LEDs, but I need to do some proper testing.....). Overall, I believe this is acceptable, especially because micro-controllers are getting better every year. 

That being said, I do recommend running this library on a 32-bit or better micro-controller, such as an ESP or Teensy series MC. Your classic 8-bit Arduino can still run everything, but you'll run into performance and/or memory restrictions sooner. Unfortunately it's hard for me to give any hard caps for number of LEDs, effects, etc because everyone's requirements are unique. 

That's enough theory for now, lets move on to the segment sets themselves.

## The Building Blocks of Segment Sets:

Segment Set Structure:

A **Segment Set** is composed of a group of **Segments**, which are in turn composed of a group of **Sections**. A section is a group of LEDs.

To illustrate this visually:
```mermaid
graph TD;
    SegmentSet-->Segment1;
    SegmentSet-->Segment2;
    Segment1-->Sec1(Section 1 - 1st group of LEDs);
    Segment1-->Sec2(Section 2 - 2nd group of LEDs);
    Segment2-->Sec3(Section 3 - 3rd group of LEDs);
    Segment2-->Sec4(Section 4 - 4th group of LEDs);
```

In the diagram above, the segment set has two segments, who each have two sections. Note that this is just an example; segments sets and segments can have more that two sub-components.

Next I'll go over each level in detail. If you're feeling a little lost, that's okay, hopefully the next page sections will begin to tie everything together. 

For the full, raw code specs for each component, see [Segment Set Class Notes](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Set-Class-Notes), [Segment Class Notes](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Class-Notes), and [Section Struct Notes](https://github.com/AlbertGBarber/PixelSpork/wiki/Section-Struct-Notes).

To jump into a fully worked example setup (using the LED rings pictured above), see [Ring Segments Example]([here](https://github.com/AlbertGBarber/PixelSpork/wiki/Ring-Segments-Example)).

## Sections:

> For full technical specs see: [Section Struct Notes](https://github.com/AlbertGBarber/PixelSpork/wiki/Section-Struct-Notes).

Segment sections are the basic building blocks of segment sets. A section is a group of LEDs, with one or more sections being strung together to form a segment. 

Sections come in two flavors: continuous and mixed. Theses sections can be used interchangeably (you can represent the same group of LEDs using either section type). Each type is intended tackle a specific configuration situation:

* Continuous sections work best when you have an unbroken length of multiple LEDs.
* Mixed sections work best when you are grouping multiple LEDs together from different parts of the LED strip.

Most of the time, the type of section you want to use should be fairly obvious, and should lead to better performance and lower memory usage. 

Below I will go over each section type in more detail.

#### Continuous Sections:

Continuous sections are used to represent unbroken strings of LEDs. For example, if I wanted to store the entire LED strip, I would use a continuous section. 

Continuous sections are represented by a starting pixel, and a length. The start pixel is where the section starts, and the length is how long the section is.

For a code example, lets refer back to the LED rings image above. Lets say we wanted to make the outer (24 LED) ring into a segment. The ring's LEDs are all wired in order going from 0 to 23, so we can represent it as a single continuous section:

```C
const PROGMEM segmentSecCont ringSec0 = {0, 24}; //outer ring, 24 pixels
```
The line above creates a continuous section (`segmentSecCont`) named `ringSec0`. The section starts at the first LED in the strip, and has a length of 24 LEDs. Note that sections are stored in program memory (instead of run time memory), as indicated by the `const PROGMEM`. This saves run time memory (which is typically much smaller than programming memory), but does prevent you from modifying sections while at run time. 

For fun, let's also setup the next ring (16 LEDs) as a section. Lets also say that the 16 LED ring is connected to the outer ring, so that they form a single line of pixels. In other words, the 24th LED (counting from 0) is the first LED in the 16 pixel ring. 

```C
const PROGMEM segmentSecCont ringSec1 = {24, 16}; //inner ring 1, 16 pixels
```
Here we've created a section for the 16 LED ring, named `ringSec1`. It starts at LED 24, and has a length of 16 LEDs. Pay close attention to the starting number. At first glance you might think it will overlap with the last LED in the outer ring. However, this is not the case because we start counting LEDs from 0 instead of 1, so the first LED in the strip is LED 0. So, although the outer ring is 24 LEDs long, it actually ends at LED 23 (try counting the LEDs starting with 0, and you'll see what I mean). This "off-by-1" is a common programming gotcha that you have to keep in mind when creating sections. 

Note that continuous sections have a max length of 32,767 LEDS. You can have reverse sections by setting the length negative, which is covered in [advanced segment usage](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage).

#### Mixed Sections:

Mixed sections are used to group LEDs that are in multiple separate parts of the strip. They are represented by an array that holds the LED locations, a length that indicates the number of LEDs. 

For example, referring back to the LED rings, lets say I wanted to form a segment for the outer ring, but I wanted to skip the LEDs on the 0th, 6th, 12th, and 18th LEDs. I could use a mixed section like:

```C
const PROGMEM uint16_t ringSec0_arr = {1, 2, 3, 4, 7, 8, 9, 10, 11, 13, 14, 15, 16, 17, 19, 20, 21, 22, 23}; //The array of LED locations 
const PROGMEM segmentSecMix ringMixSec0 = { ringSec0_arr, SIZE(ringSec0_arr) }; //SIZE() gets the length of the array (19)
```

The first line creates an array of LED strip locations named `ringSec0_arr`. The array includes all the LEDs in the outer ring, except of those that we are skipping (0, 6, 12, 18). The second line creates the section, named `ringMixSec0`, taking the `ringSec0_arr` and its length as arguments. Note that we use the SIZE() macro to automatically get the length of the array (the number of LEDs in the section). This lets us add/remove LEDs later without having to update the length argument.

Like with continuous sections, mixed sections are stored in programming memory, so they cannot be modified once the program is running.  

#### Section Type Trade Offs:

You may be looking at the mixed section example and thinking "hang on, you've just listed out the whole outer ring, save for the four skipped LEDs. Wouldn't it be better to use four continuous sections like so?"

```C
//Sections for the outer ring, skipping LEDs 0, 6, 12, 18
const PROGMEM segmentSecCont ringSec1 = {1, 5};  //outer ring section 1 (LEDs 1 - 5)
const PROGMEM segmentSecCont ringSec2 = {7, 5};  //outer ring section 2 (LEDs 7 - 11)
const PROGMEM segmentSecCont ringSec3 = {13, 5}; //outer ring section 3 (LEDs 13 - 17)
const PROGMEM segmentSecCont ringSec4 = {19, 5}; //outer ring section 4 (LEDs 19 - 23)
```

This representation is equivalent to the `ringMixSec0` we created before, but is it better? Yes and no. In general, having more sections makes it harder for the code to find an LEDs location (which needs to happen whenever we want to color that LED), but continuous sections usually require less programming memory than mixed sections, since they don't need to store every single LED. 

Sometimes, the choice is obvious. Consider an 8x8 LED matrix. The LEDs are wired together into rows, so that each row is a continuous length of LEDs. IE row 1 is LEDs 0 to 7. To represent the matrix rows, we would use a series of continuous sections, with one section for each row. Using a set of mixed sections would just be a waste of memory, given we only need one continuous section for each row. Meanwhile, the matrix columns each consist of 8 single, disconnected LEDs, so it makes more sense to use mixed sections to represent them. Using continuous sections would require a single length section for each LED, which would both run slower, and take up more memory than using mixed sections (and be much more tedious to define!). 

In general, the choice is easier for larger numbers of LEDs, because the swings in memory/performance will be larger. For low numbers of LEDs, such as in the rings example, the change in memory/performance is usually negligible and so the representation is up to personal preference. You can always try both representations! I usually lean towards continuous sections because they're easier to read at a glace, and you can define them at the same time as creating a segment (as I'll show in the next section), rather than having to create a variable for each section. 

## Segments:

> For full technical specs see: [Segment Class Notes](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Class-Notes).

A segment is a group of sections that is treated as a continuous line of LEDs, going from one section to the next. A segment can either have continuous or mixed sections, not both at once. Segments have a direction (`direct`), which sets their orientation. A value of `true` means the segment is oriented starting with the first LED in the first section and running to the last LED in the last section. A value of `false` reverses the direction, so the segment starts at the last LED in the last section and runs to the first LED in the first section. You can change a segment's direction freely during run time so you can reverse the direction of effects. 

Segments are created using the `Segment` class. Segments are assembled from an array of sections (up to 255 sections), the array's length (number of sections), and a direction. For example, let's create a segment for the outer ring of the LED disk pictured above (ie ringSec0 from the sections examples):

```C
const PROGMEM segmentSecCont ringSec0_arr[] = { {0, 24} }; //The outer ring section array (one section starting at the 0th LED, with length 24)
Segment ringSeg0 = { ringSec0_arr, SIZE(ringSec0_arr), true); //The outer ring segment, containing the outer ring section array
```

The first line above creates an array of sections, `ringSec0_arr`, for our segment. Within the array, we have a single section, starting at the 0th LED, and running 24 LEDs in length (ending at LED 23). Note that unlike the previous section examples, we've not created a specific variable for the individual section ( {0, 24} ), instead it's packaged into the array. This is a shortcut that saves us having to define a variable for each section in the array: ie creating the array like: `ringSec0_arr[] = {ringSec0};`.

The second line above creates the segment, `ringSeg0`, using the section array, the length of the array (1) (automatically calculated using the `SIZE()` macro), and the direction of the segment. 

For completeness, lets create a segment with multiple sections using the example above where we created sections skipping LEDs 0, 6, 12, 18 in the outer ring. 

```C
const PROGMEM segmentSecCont ringSec0_arr[] = { {1, 5}, {7, 5}, {13, 5}, {19, 5} }; //The outer ring, split into sections, skipping LEDs 0, 6, 12, and 18
Segment ringSeg0 = { ringSec0_arr, SIZE(ringSec0_arr), true); //The outer ring segment, containing the outer ring section array
```
Like, before, the first line creates the array of continuous sections, `ringSec0_arr`, while the second line creates the actual segment, `ringSeg0`. Each section is length 5, with their starting LEDs being set to skip over 0, 6, 12, and 18. Note that I've used the section shortcut by inserted the sections directly into the array, rather creating variables for each of them. 

## Segment Sets:

> For full technical specs see: [Segment Class Notes](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Set-Class-Notes).

Segment sets are the final step in organizing LEDs; grouping multiple segments together to form a 2D shape. Each segment is a line of LEDs, so by stacking them together in a set, we form a full shape. Using the LED rings as an example again, if we set each ring to be a single segment, we can group them together to form a full, 2D disk. This disk then becomes the canvas on which our effects paint. 

To create a segment set, we need two things: an array of segments, and an array for storing the segment's LED colors (ignore this for now).

For example, to create the disk using the rings from the previous example we would:

```C
//Create an array for storing the colors of all the LEDs in the rings (61 LEDs total)
//This is also required by FastLED
CRGB leds[61];

//Create a segment for each ring using one continuous section for each
//This is just using the code you've already seen for segments and sections
const PROGMEM segmentSecCont ringSec0[] = {{0, 24}}; //outer ring 1, 24 pixels
Segment ringSegment0 = { ringSec0, SIZE(ringSec0),  true };

const PROGMEM segmentSecCont ringSec1[] = {{24, 16}}; //outer ring 2, 16 pixels
Segment ringSegment1 = { ringSec1, SIZE(ringSec1), true };

const PROGMEM segmentSecCont ringSec2[] = {{40, 12}}; //outer ring 3, 12 pixels
Segment ringSegment2 = { ringSec2, SIZE(ringSec2), true };

const PROGMEM segmentSecCont ringSec3[] = {{52, 8}}; //outer ring 4, 8 pixels
Segment ringSegment3 = { ringSec3, SIZE(ringSec3),true };

const PROGMEM segmentSecCont ringSec4[] = {{60, 1}}; //outer ring 5, 1 pixel (this is the disk's center pixel)
Segment ringSegment4 = { ringSec4, SIZE(ringSec4), true };

//With all the segments created, we can group them into a segment set to form the disk
//First we create an array with all the ring segments, ordered from greatest to fewest LEDs (note that it's an array of pointers to the segments)
Segment *rings_arr[] = { &ringSegment0 , &ringSegment1, &ringSegment2, &ringSegment3, &ringSegment4 };

//Now we create our disk segment set using an array for color storage, and the segment array from above
SegmentSet DiskSet = {leds, SIZE(leds), rings_arr, SIZE(rings_arr) };
```

That may look like a lot of code, but most of it is just setting up the segment for each ring. The code we care about is in the last two lines. In the second to last line we create an array of segments (this is actually an array of [pointers](https://github.com/AlbertGBarber/PixelSpork/wiki/Pointers) to the segments, hence the "&" but you can ignore this for now). This is just like when we created an array of sections for each segment. The final line creates the segment set, named `DiskSet`, using a `CRGB` array, `leds`, for color storage, the ring segment array, and the lengths of both arrays (caculateded automatically using `SIZE()`). 

But what is the `leds` color storage array? Because addressable LEDs are dumb, and can only receive data from the previous neighbor, and pass it on to their next, whenever we want to change the color of any LED, we need to re-write the colors of all the LEDs. For example, lets say we have 10 LEDs, and want to change the color of the 8th. We need to pass the color from the 1st, to the 2nd, etc, all the way to the 8th. This takes the same amount of time as if we were changing all 8 LED's colors, so instead of trying to write to each LED individually, it is easier to write to all the LEDs at once as a "frame". However, we need somewhere to store and assemble the frame before we write it out. FastLED uses a [CRGB](https://github.com/FastLED/FastLED/wiki/Pixel-reference) array, usually named `leds` for this storage. 

In the example code above, `CRGB leds[61]`, is the frame storage. You usually only have one of these arrays for your whole program, with it being sized to match the number of LEDs in your strip. Segment sets need access to the frame array because effects write to the frame via the segment set. 

## Using Segment Sets:

The main way you use segment set is in effects. Segment sets are the canvas on which an effect paints, so every effect requires a segment set. In other words, effects know how to paint, while segment sets tell them where to paint. You can't make a picture with just paint or a canvas; you need both. A segment set is always supplied as an argument in an effect's constructor. You can read more about this [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Basics).

Segment sets also act as an interface for their individual segments, and include functions for accessing LED locations and other variables. These functions are listed on the [segment set notes](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Set-Class-Notes#class-functions) page. Most of these functions are intended to be used by effects, so you probably won't need to touch them ever, however there are a few exceptions:

Generally, effects will draw themselves according to each segment's direction, so to reverse the direction of an effect, you need to reverse the direction of the segments. Segment sets include various direction setting functions can be used to change all the segment's directions en-mass. You can find the full list [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Set-Class-Notes#segment-direction-setting-and-getting-functions), but you'll probably use the `flipSegDirects()` most often, which simply reverses all the segments directions at once. 

Segment sets feature a diverse array of color mode settings, which focus on adding rainbows or custom gradients to your effects. This is a whole topic by itself, and is explained on the [color modes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes) page.

To access a segment set setting or function you would do (using the `DiskSet` segment set for example):

```C
DiskSet.flipSegDirects(); //Call flipSegDirect() to reverse the directions of all the segments in the DiskSet segment set
DiskSet.runOffset = true; //Set the DiskSet's color mode runOffset value to true
```

There are also various helper functions used for drawing on LEDs. To keep the code more clear, these have been partitioned off into their own namespace: `segDrawutils`. They are not part of segment set's directly, but all require a segment set to be used. You probably won't need to use these very often, as effects usually handle most of the heavy lifting. You can find the full list of these functions [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Drawing-Functions).

Finally, while you can change segment sets mid-effect by swapping in and out segments or sections, but this is not well supported by effects, and may lead to bugs. If you do this, be sure to call `setNumLines()` and `setNumLeds()` in the segment set, to re-calculate various segment variables.

## How are Segment Sets 2D?:

So, so far I've said that segment sets allow you to create 2D shapes with LEDs, but how does that work in practice? If you take a look at the list of effects in the right-hand wiki sidebar you may notice that each effect is tagged with either **Seg Line**, **Seg**, or nothing at all. These tags indicate how each effect interacts with segment sets, with first two indicating that the effect will be 2D. Effects with no tags indicate that the effect is 1D, treating the segment set as one continuous line. 

Effects tagged with **Seg** means that the effect will treat each _entire segment_ as a single pixel or independent line (depending on the effect). For example, the [Segment Waves](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Waves-(Seg)) effect draws a repeating color pattern on the segment set, with each segment being a different color. Ie, if you had a pattern of red, green, blue, one whole segment would be red, the next blue, etc. Likewise, the [Rain (Seg)](https://github.com/AlbertGBarber/PixelSpork/wiki/Rain-(Seg)) creates a set of pixelated rain drops akin to the classic Matrix movie "code" effect, where each segment is treated as an independent line with its own rain. 

Effects tagged with **Seg Line** work like those tagged with **Seg**, but the effect treats each _segment line_ as a single pixel or independent line. Most effects use this tag.

> Note that some effects have multiple tags. This means the effect can be configured to use segment lines, segments, or possibly be locked to be 1D.

> Note that if an effect has either a **Seg Line**, **Seg** it will **always** try to draw in 2D (except for a few effects with more configuration options). If you want to keep an effect 1D, you must pass in a 1D segment set, ie a set with a single segment. 

But what is a segment line?

Segment lines are lines that connect one pixel in every segment while trying to keep the line as straight as possible. They are "perpendicular" to the segment's direction. They are always determined dynamically, so if you modify the segment set, the segment lines will change too. This probably makes no sense, but looking at the picture below should help.

<p align="center">
   <img align="right" width="45%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Images/8x8%20LED%20Matrix%20W%20Seg%20Lines.jpeg" alt="8x8 LED Matrix with Segment Lines Labeled">
</p>

In the image, we have an typical 8x8 matrix of addressable LEDs. In code, the matrix will be represented by a segment set consisting of 8 segments -- one for each of the matrix's rows. The segment lines are the colored lines in the image; they are the columns of the matrix, but why? For each pixel in the first (0th) segment, the code tries to draw a _straight_ line from that pixel, through one pixel in every segment, to a pixel in the final segment. Because the 8x8 matrix is square, the segment lines are the _straight_ columns of the matrix; each pixel in each segment corresponds to exactly one line.

But what if our segment set isn't square? What if each segment is a different length? The code still tries to draw the straightest line, but some pixels will be members of multiple lines. Take a look at the gif below. It shows the LED rings, formed into a 2D disk (each ring is one segment), as discussed in previous examples. The [Segment Set Check](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Set-Check) utility is being run on the disk, which highlights the first and last segment lines in red and blue, while pulsing each other segment line in green one at a time. 

<p align="center">
   <img align="left" width="35%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/pxl-20230629-174648622_ZHZypUIF.gif" alt="LED Disk Showing Segment Lines">
</p>

As you can see, because the each ring is a different length, the segment lines overlap across multiple pixels. This is especially noticeable for the inner most "ring", which is just a single pixel. This pixel is a part of **every** segment line because it is the only pixel available in the segment (if the segment had two pixels, each would be in half the segment lines). In the gif, the pixel is always colored blue, because the final blue segment line is always drawn last, overwriting the green/red from the other lines. 

Finally, it's important to note that the number of segment lines in a segment set is **always** the same as the length of the longest segment. This is because, to be "straight", each segment line can only pass through one pixel per segment, so each pixel is included in the minimum number of segment lines possible. For the longest segment, this is one line per pixel. 

Hopefully that all makes sense, but perhaps it would be useful to see segment lines in action:

The two gifs below show the same effect running on the LED rings using two different segment sets (I've put a bit of paper over the rings to help diffuse the LEDs). The first is just a single, 1D line, so the effect is just 1D, running from the first to last pixel. The second gif shows the effect running on the disk segment set using segment lines. As if by magic, the effect is adapted to the disk shape, with the color bands shrinking proportionally to the center of the disk. I have done no extra configuration work here (although you could change the spacing, speed, etc), I simply changed what segment set the effect is running on, the code handles the rest!

<table>
<tr>
<td align="center">The effect on a 1D segment set</td>
<td align="center">The effect on the 2D disk segment set</td>
</tr>
<tr>
<td align="center">
   <img align="center" width="60%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20on%201D%20Segment.gif" alt="Effect on 1D Segment Set">
</td>
<td align="center">
   <img align="center" width="60%" src = "https://github.com/AlbertGBarber/Pixel-Spork-Wiki-Images/blob/main/Gifs/Effect%20on%20Disk%20Segments.gif" alt="Effect on Disk Segment Set">
</td>
</tr>
</table>

## Advanced Topics:

At this point you should be proficient enough to start using segment sets, but there are a few extra features or topics that are too specific or uncommon to discuss here. Instead they are discussed on the [advanced segment usage](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage) page. While this reading isn't strictly needed, it may be helpful if you have a tricky LED configuration or other issue. 

## Rules, Limits, and Other Quick Notes:

* For the full, raw code specs segment sets, segments, and sections, see [Segment Set Class Notes](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Set-Class-Notes), [Segment Class Notes](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Class-Notes), and [Section Struct Notes](https://github.com/AlbertGBarber/PixelSpork/wiki/Section-Struct-Notes).

* Segment Sets can have 256 segments.

* Segments can have 256 sections, but they must be all one type, continuous or mixed.

* Sections have a maximum length of 32,768. 

   * Mixed sections have a minimum length of 0.

   * Continuous sections have a minimum length of -32,768. (see [Advanced Segment Usage](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage))

* You can use a shorthand when creating sections: const PROGMEM segmentSecCont ringSec1[] = { {24, 16}, {40, 10} }; creates an section array with two sections, which we can plug directly into a segment. However, you cannot do the same with segments in segment sets. You must create each segment as its own variable. 

* There's no reason you can't have overlapping segments or sections, but the code doesn't expect this, so it may lead to weirdness or crashes, idk.

* Sections are stored in program memory and cannot be changed during runtime.

* Segments and Segment Sets can be changed at runtime.

  * Most Segment Set settings can be changed freely and shouldn't break most effects.

  * You shouldn't modify what sections are in a segment, but you can re-arrange them.

  * You can change what segments are in a set, but doing so may require you to reset effects.

* Segment directions determine effect directions. There are functions for changing them [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Set-Class-Notes#segment-direction-setting-and-getting-functions).

* You should use the [segDrawUtils](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Drawing-Functions) functions for drawing pixels directly.

* Each effect requires a segment set to draw on. You can change that segment set at runtime, but this may require resetting or adjusting the effect.

* Segment sets with a single segment are a "1D' line, any segment set with multiple segments is "2D". 

* The number of segment lines in a set is **always** equal to the length of the longest segment.

* Any effect tagged with **Seg Line** or **Seg** will always try to draw the effect in 2D.

* Minimizing the number of sections you have will improve performance, but may require more memory if consolidating from continuous to mixed sections.

* Segment sets have [color modes](https://github.com/AlbertGBarber/PixelSpork/wiki/Color-Modes).

* Each of these topics are covered in [Advanced Segment Usage](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage).

  * Segment sets have their own brightness, but this is not intended to be used for effects, more as a global setting. 

  * You can configure a segment to be treated as a single LED. This is covered in [Advanced Segment Usage](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage).
 
  * Multiple effects can share one segment set, but this isn't fully supported -- effects will freely overwrite each other. 

  * You can use "dummy" LEDs to "square out" a segment set so that all segments have an equal number of LEDs (and therefore segment lines).


