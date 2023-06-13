## Description:

Sections are structs that store the locations of groups of pixels. Multiple sections can be arranged to form a segment, and then multiple segments can be arranged to form a segment set. 

This page contains the raw technical specs for sections for reference.

For a full description and tutorial of sections, see [segment basics](https://github.com/AlbertGBarber/PixelSpork/wiki/Segment-Basics) and [advanced segment usage](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage).

There are two types of section: continuous (`segmentSecCont`), and mixed (`segmentSecCont`). A segment can only use one type of section. Both section types store pixel locations, but in slightly different ways, allowing you to optimize your segments for speed, memory usage, and readability. 

Note that sections are stored in program memory, and so cannot be changed once a program is running.

## Continuous Sections:

Continuous sections should be used to represent unbroken lengths of pixels. For example, if you wanted to split a LED strip into halves, you would use two continuous sections, one for each half. 

Continuous sections are a struct containing a starting pixel (uint16_t `startPixel`), a length (int6_t `length`), and a bool for "single" sections (see [advanced segment usage](https://github.com/AlbertGBarber/PixelSpork/wiki/Advanced-Segment-Usage)).

The start pixel is where the section starts, and the length is how long the section is. 

For example:
```C
   const PROGMEM segmentSecCont mySec = {0, 20};
```
Creates a continuous section named `mySec` starting at LED 0, and running for 20 LEDS, ending at LED 19. The bool for the "single" section setting optional, and will default to false if omitted.

You can access the `mySec` members like:
```C
   mySec.startPixel; //Gets the 'startPixel" value
   mySec.length; //Gets the "length" value
   mySec.single; //Gets the "single" value
```
Continuous section lengths can be negative to cover cases where a length of LEDs is physically facing the wrong way from the rest of the segment (yes, I've run into this! Check out my [infinity dodecahedron](https://github.com/AlbertGBarber/Infinity-Dodecahedron)). To create a "reversed" section, set the start pixel to the end of the section, and use a negative length value. IE a section starting at LED 19, with a length of -20 would end at LED 0. 

## Mixed Sections:


