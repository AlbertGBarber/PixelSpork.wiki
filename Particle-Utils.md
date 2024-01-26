Particle Utils are a set of helper functions for working with [particles and particle sets](https://github.com/AlbertGBarber/PixelSpork/wiki/Particle-Struct-Info). They are contained under the namespace, "particleUtilsPS".

The helper functions are intended to simplify creating sets of particles and adjusting them. It also includes various functions for randomizing aspects of a set.

To call a particle util function you would do:
```C
particleUtilsPS::setParticleSetSpeed( yourParticleSet, 0, 50, 0 ):
//Sets the speed first (0th) particle in your particle set to 50
//(with a randomness range of 0, more on that later)
```

## The Functions:

Note that the mostly functions use the particle settings as inputs. So that an input, `speed`, corresponds to the particle setting, `speed`. See the [particles](https://github.com/AlbertGBarber/PixelSpork/wiki/Particle-Struct-Info) page for all particle settings.

### Functions for Creating Particle Sets:

* ```C++
  particleSetPS buildParticleSet( uint16_t numParticles, uint16_t maxPosition, uint8_t direction, uint16_t baseSpeed, //
                                  uint16_t speedRange, uint16_t size, uint16_t sizeRange, uint8_t trailType, uint8_t trailSize, //
                                  uint8_t trailRange, uint8_t bounce, uint8_t colorIndex, bool randColor ); //
  ```
  Fills in a given particle set with particles using the passed in options, while randomizing their settings. 
  
  Example usage:
  ```C++
  particleSetPS mySet = particleSetPS::buildParticleSet( ...settings here...);
  ```

  Function inputs:

  * uint16_t **[numParticles]()** -- How many particles the set will have.

  * uint8_t **[direction]()** -- The particle's direction of motion. Passing "2" will choose a random direction for each particle.

  * uint16_t **[maxPosition]()** -- The maximum position of a particle, local to the segment set. The particle's positions will be chosen randomly up to `maxPosition`.

  * uint16_t **[baseSpeed]()** -- The speed of the particles.

  * uint16_t **[speedRange]()** -- A random factor added to each particle's base speed, ie `speed = baseSpeed + random(speedRange)`. 

  * uint16_t **[size]()** -- The size of the particles.

  * uint16_t **[sizeRange]()** -- A random factor added to each particle's base size, ie `size = size + random(sizeRange)`. 

  * uint8_t **[trailType]()** -- The trail type for the particles, a value > 4 (the highest trail type) the trails will be chosen randomly from the first three trail types (0, 1, 2). (see setTrailRand() for configuring a custom set or random trails).

  * uint8_t **[trailSize]()** -- The length of the particle trails.

  * uint8_t **[trailRange]()** -- A random factor added to each particle's trail size, ie `trailSize = trailSize + random(trailSize)`. 
  
  * uint8_t **[bounce]()** -- The "bounce" setting for the particles. Passing "2" will choose a random "bounce" for each particle.

  * uint8_t **[colorIndex]()** -- The color index for the particles (from your palette).

  * uint8_t **[randColor]()** -- If true, each particle will be set to a index, randomized up to the `colorIndex` setting value. In other words, if yuo want to randomize the particle colors, pass your palette's length as the `colorIndex`.

  Finally, note that the particles are created using dynamic memory. Once you have finished with the particles, you must call freeParticleSet() to release their memory. See [Memory Management](https://github.com/AlbertGBarber/PixelSpork/wiki/Effects-Advanced#managing-dynamic-memory-and-fragmentation) for more details. 

### Functions for Randomizing Particle Sets and Particles:

* ```C++
  void randomizeParticleSet(particleSetPS &particleSet, uint16_t maxPosition, uint8_t direction, uint16_t baseSpeed, //
                            uint16_t speedRange, uint16_t size, uint16_t sizeRange, uint8_t trailType, uint8_t trailSize, //
                            uint8_t trailRange, uint8_t bounce, uint8_t colorIndex, bool randColor); //
  ```
  Randomizes the particles in a particle set according to the passed in settings. The settings are the same as for `buildParticleSet()` above, so I won't relist them here.

* ```C++
  void randomizeParticle(particleSetPS &particleSet, uint16_t partNum, uint16_t maxPosition, uint8_t direction, uint16_t baseSpeed, //
                         uint16_t speedRange, uint16_t size, uint16_t sizeRange, uint8_t trailType, uint8_t trailSize, //
                         uint8_t trailRange, uint8_t bounce, uint8_t colorIndex, bool randColor); //
  ```
  Randomizes _a particle_ in a particle set according to the passed in settings. The settings are the same as for `buildParticleSet()` above, so I won't relist them here. `partNum` is the particle's index in the particle set. 

### Functions for Changing Particle Settings in Sets:

* ```C++
  void setParticleSetProp( particleSetPS &particleSet, uint8_t propNum, uint16_t opt1, uint16_t opt2, uint16_t opt3 );
  ```
  A shorthand way of changing a setting for all the particles in a set, by calling one of the functions below.

  `propNum` specifies the setting changed being changed:
   * 0 -- The start positions of the particle (randomizes them).
   * 1 -- The directions of the particles.
   * 2 -- The speeds of the particles.
   * 3 -- The size of the particles.
   * 4 -- The trail types of the particles.
   * 5 -- The particle's trail lengths.
   * 6 -- The bounce property of the particles.
   * 7 -- The palette color index of the particles (pass the palette length as `opt2` to choose randomly from the palette).

   The inputs `opt1`, `opt2`, and `otp3` are used as the inputs for the `setParticleSet()` type functions in the same order as they appear in those functions. So check those functions for exact explanations of their inputs. Set any unused opt's to 0.

   For example: `setParticleSetProp(particleSet, 0, 100, 0, 0)`. Calls `setParticleSetPositions()` using 100 as the "max" value. `opt2` and `opt3` are not used.
    
    Another example: `setParticleSetProp(particleSet, 4, 1, 5, 2)`. Calls `setParticleSetTrails()` using 1 (`opt1`) as the `trailType`, 5 (`opt2`) as the `trailSize`, and 2 (`opt3`) as the range.

* ```C++
  void setParticleSetPosition( particleSetPS &particleSet, uint16_t partNum, uint16_t position, bool rand );
  ```
  Sets a particle's (`partNum`) `startPosition` to the passed in value. If `rand` is true, the start position will be chosen randomly up to the passed in `position`. (generally use the segment set length as the position for `rand`).

* ```C++
  void setParticleSetDirection( particleSetPS &particleSet, uint16_t partNum, uint8_t direction );
  ```
  Sets a particle's (`partNum`) `direction` to the passed in direction. To set the direction randomly, pass in a value >= 2.

* ```C++
  void setParticleSetSpeed( particleSetPS &particleSet, uint16_t partNum, uint16_t baseSpeed, uint16_t range );
  ```
  Sets a particle's (`partNum`) `speed` to the passed in `baseSpeed` (ms). The `speed` is varied by the random factor, `range`, ie `speed = baseSpeed + random(range)`. 

* ```C++
  void setParticleSetSize( particleSetPS &particleSet, uint16_t partNum, uint16_t size, uint16_t range );
  ```
  Sets a particle's (`partNum`) `size` to the passed in size. The `speed` is varied by the random factor, `range`, ie `size = size + random(range)`. 

* ```C++
  void setParticleSetTrailType( particleSetPS &particleSet, uint16_t partNum, uint8_t trailType ); 
  ```
  Sets the type of a particle's (`partNum`) trail. Passing in a `trailType` > 4 (the highest trail type) will force the trail to be chosen randomly from the first three trail types (0, 1, 2). If you want a specific set of trail types chosen randomly, use `setParticleSetTrailRand()`. 

* ```C++
  void setParticleSetTrailSize( particleSetPS &particleSet, uint16_t partNum, uint8_t trailSize, uint8_t range ); 
  ```
  Sets the length of a particle's (`partNum`) trail. The `trailSize` is varied by the random factor, `range`, ie `trailSize = trailSize + random(range)`.

* ```C++
  void setParticleSetBounce( particleSetPS &particleSet, uint16_t partNum, uint8_t bounce ); 
  ```
  Sets a particle's (`partNum`) `bounce` behavior on the passed in bounce value. To set the bounce randomly, pass in a value >= 2.

* ```C++
  void setParticleSetColor( particleSetPS &particleSet, uint16_t partNum, uint8_t colorIndex, bool randColor ); 
  ```
  Sets a particle's (`partNum`) `colorIndex` to the passed in value. If you want the color to be randomly picked from a palette, pass in the palette's length as `colorIndex` and `randColor` as true.

### Functions for More Trail Mode Control:

* ```C++
  void someFunction( uint16_t someArg ); 
  ```
  blah

### Functions for getting colors of particles:

* ```C++
  void someFunction( uint16_t someArg ); 
  ```
  blah

### functions for deleting or resetting particles:

* ```C++
  void someFunction( uint16_t someArg ); 
  ```
  blah

### Other Functions:

* ```C++
  void someFunction( uint16_t someArg ); 
  ```
  blah

