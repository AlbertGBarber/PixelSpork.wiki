## What and Why Are Segments:

Segments are basically the reason for this library's existence. Many years ago, when I first started working with addressable LEDs, I was having a great  time, but I quickly ran into some frustrating limitations. You see, while addressable LEDs are undoubtedly smart, they are also purposefully dumb -- each LED knows nothing of its location within all the LEDs. All it knows is how to light-up and receive/pass-on lighting info from its neighbor LEDs. Overall this is not a bad thing, it keeps the LEDs cheap and fast, while making it easy to connect and write to them. However, you are limited to using the LEDs as a single line in whatever orientation you wired them in. 

Before writing this library, I looked into ways of virtually organizing my LEDs. The most obvious solution was to use an array or 2D matrix to arrange the LEDs. This is fine, but defining the array is tedious because you have to list all the LEDs, and it takes up quite a bit of memory, with the problem only getting worse the more LEDs you have. Likewise, for 2D effects, I found matrices unintuitive. Sure, they work great if your LEDs are already arranged in an 8x8 or 16x16 matrix, but what if they're setup in rings, or as part of a complex shape like a [dodecahedron](https://www.instructables.com/Desktop-Sized-Infinity-Dodecahedron/). In these cases you have to "squeeze" the shape into a square matrix, usually by defining a bunch of virtual "dummy" LEDs to fill in gaps. For me, this wasn't a very satisfying solution. 

Segments are my solution to virtually arrange LEDs. Instead of trying to "squeeze" your shape into a matrix, you define your shape by grouping sets of LEDs together, translating it directly from the physical to the virtual. For example, lets say you have a set of nested led rings, which you want to organize into a 2D disc, as shown below:

<p align="center">
   <img align="center" width="20%" src = "https://github.com/AlbertGBarber/PixelSpork/assets/12955564/e4b9d22e-aa48-4bee-a279-d807a8953f59" alt="Set of Neopixel Rings">
</p>

To create the disc shape, you would define a segment for each ring, and include all the ring's LEDs in that segment. You would then group the segments together using a Segment Set (more on that later), creating the disc. To me, this is intuitive because you are describing the shape as you see it. Hopefully it makes sense to you as well! For more help, I have a full example for the disc (with code) [here](https://github.com/AlbertGBarber/PixelSpork/wiki/Ring-Segments-Example). 

When the disc is used in effects, its 2D aspects are worked out on the fly -- the code determines how the rings "squeeze" into a 2D matrix. Not only does this mean that you don't have to do any of the squeezing, but you can also manipulate segments at run time -- swap them around, change their directions, brightness and more. Using segments also makes it easier to define more complex shapes, such as splitting the disc into two halves, each being their own segment.

All of this does come at a cost however, while segments should take up less memory than a traditional matrix (except for small number of LEDs), they require more CPU performance because more work is being done at run time. In practice, this maybe limits you to around 1000 LEDs (when using a 32bit MC) before you start to see slow-downs. I believe this is acceptable, especially because micro-controllers are getting faster every year. 

Finally, while segments are mainly aimed at describing 2D shapes, but they work perfectly fine for simple lines as well.

In the next sections, I'll describe each component of segment sets. 