## Overview:

A particle is a struct that represents a single moving pixel. A particle has a direction, speed, and can leave a trail that blend cleanly into the background color over the trail length (like waving a flame around, or a comet trail). Particles can be grouped together into a "particle set", which has its own properties. Keep in mind that each particle within a set has its own settings, so you can have sets of particles with varying trails, speeds, colors, etc. 

Particles are used in a number of effects. While the effects usually create a set of particles for you, they often give you the option of supplying your own set, which is handy if you're going for a certain look. 

This page details both particles and particle sets, listing their settings while also providing working examples. To help manage particles, I have also written a set of helper functions. These can be found on the [Particle Utils](https://github.com/AlbertGBarber/PixelSpork/wiki/Particle-Utils) page. 

### Particle Trail Options:
Particles can have a number of different trails. The type of trail is set by the particle's `trailType`. Unless otherwise noted, any effects that use particles should have the trail options below.

`trailType` (uint8_t):
* 0 -- no trails.
* 1 -- One trail facing away from the direction of motion (like a comet).
* 2 -- two trails, coming from both sides of the particle.
* 3 -- One trail facing towards the direction of motion.
* 4 -- Infinite trails that persist after the particle, and are not faded. 

For example, with a trail length of 4, and a body size of 1, the modes will produce:
(The trail head is *, - are the trail, particle is moving to the right ->)
* 0: `     *`
* 1: `----*`
* 2: `----*----`
* 3: `    *----`
* 4: `*****`

## Particle Colors:
Particles get their colors from a palette. The particle's color is set by `colorIndex`, which is an index value of the palette (ie colorIndex 1 would be the color in the 1 index of the palette). In general, particles use the effect's palette for their colors. 

## The Particle Struct Properties (`particlePS`):
Struct properties you must set (in order):

* uint16_t **[startPosition]()** -- Initial position of the particle on reset. Positions are generally local to the segment set, ie the a `startPosition` of 5 will be the fifth pixel in the segment set.

* bool **[direction]()** -- The direction of motion. "true" moves the particle positively along the segment set.

* uint16_t **[speed]()** -- The update rate of the particle (in ms). (Lower is faster)

* uint16_t **[size]()** -- The length of the main body of the particle (min 1).

* uint8_t **[trailType]()** -- The type of trail for the particle (see trail options above).

* uint16_t **[trailSize]()** -- The length of the trail(s) of the particle (min 1) (will be ignored if the pixel has no a trail).

* bool **[bounce]()** -- Sets if the particle wraps to the beginning of the Segment Set once it reaches the end, or if it reverses direction (it bounces). Not used in all effects. 

* uint8_t **[colorIndex]()** -- All particles use a palette for color, this is the index of the color in the palette

Struct properties set automatically (not inputs):

* uint16_t **[position]()** (set to `startPosition` on creation) -- The current position of the particle in the segment set (local to the segment set!)
    
* unsigned long **[lastUpdateTime]()** (set to 0 on creation) -- The last time the particle was moved (ms).

Struct properties for decaying particles (not inputs), only used for certain effects:

* uint16_t **[life]()** (set to `3000` on creation) -- Usually the current life remaining for a particle in ms.

* uint16_t **[maxLife]()** (set to `life` on creation) -- Usually the starting life for a particle in ms.

## Particle Creation Example:
To create a particle you must provide a value for all of the inputs listed above:

```C++
particlePS myParticle( 0, true, 50, 1, 2, 4, true, 0 );
/*  Creates a particle ,"myParticle" that starts a 0, 
    moving forward (direction is true) at a speed of 50ms.
    It has a body size of 1 and 2 trails of length 4
    It bounces at each end of the segment set, 
    and uses color 0 from whatever palette it's paired with. */  
```

## Particle Sets: 

