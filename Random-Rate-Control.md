See the [Documentation Guide](https://github.com/AlbertGBarber/PixelSpork/wiki/Effect-Documentation-Notes) for help understanding each page section.

## Description:
A utility that combines the effects of [Rate Control](https://github.com/AlbertGBarber/PixelSpork/wiki/Rate-Control) and [Rate Randomizer](https://github.com/AlbertGBarber/PixelSpork/wiki/Rate-Randomizer) to produce an output rate that varies around a base rate +/- a set limit. For example with a base rate of 80 and and range of +/- 20, the output rate could be any number between 60 and 100. The utility smoothly transitions to the current target rate before choosing a new target. You can use the output rate to randomly vary the speed of an effect. 

The randomized rate is stored as `outputRate`. 

You can use the output rate in your effects like:

```C++
yourEffect.rate = &yourRandRateControl.outputRate;
//The line above binds an effect's "rate" setting to the "outputRate" of the rate control utility
//Because the effect's update "rate" is a pointer, but the utility's outputRate is not, 
//we use "&" to bind it by address.
//Note that this means that both settings point to same place in memory
//If you want to change the effect's rate to something else, you'll need to bind it to a new variable.
``` 

Note that you cannot use the `outputRate` in an effect's constructor, you must bind it after the effect has been created.

## Notes:

* You can change all of the utility's settings on the fly.

* The utility always starts a new transition to an new random rate when it reaches the current target rate. For a one-time transition see [Rate Control](https://github.com/AlbertGBarber/PixelSpork/wiki/Rate-Control).

* The utility will shift towards the target rate by 1 every update, so the utility's update `rate` controls how fast the output rate transitions.

* The upper random range limit _**must be**_ greater than the lower limit! ie, `rateRangeMax > rateRangeMin`.

* You can have the utility pause for a set time (`pauseTime`) once a transition is complete. Once the pause time is up, the utility will start a new transition. However, because the utility picks the next target rate at random, it's possible (likely even!) that the new target will be quite close to the current rate. This means that the utility will pause again, leaving the output rate relatively the same for an extended period of time. 

  To combat this, and keep the rate varied, the pause time is scaled by the difference between the current and target rate. The larger the rate difference, the closer the pause time will be to the `pauseTime` setting. So, when the rate difference is small, we transition to it quickly and only pause for a moment, but when the difference is large, we spend more time transitioning and pause for longer. Overall, this helps the rate vary more often, while still preserving pausing functionality.

  The scaling is controlled by `usePauseRatio` (bool) and is turned on by default. When turned off, the pause time will always be the `pauseTime` setting. Note that the `pauseTime` setting is _`not`_ modified by the scaling (the utility uses an internal variable for the actual pause time), so you can change if freely.

## Example Calls: 
```PHP
RandRateCtrlPS randRateCtrl(80, -60, 40, 0, 160);
/*  Produces a rate chosen randomly using base of 80ms, 
    and upper and lower bounds of -60, +40ms,
    so the output rate will be vary from 20 to 120.
    The pause time between rate transitions is 0.
    The output rate will be adjusted every 160ms. */
```

## Constructor Definitions:
```C++
RandRateCtrlPS(uint16_t BaseRate, int32_t RateRangeMin, int32_t RateRangeMax, uint16_t PauseTime, uint16_t Rate);
```
## Constructor Inputs:

* uint16_t* **[baseRate]()** The base rate for the output rate. The random output rates are calculated as `baseRate + random(rateRangeMin, rateRangeMax)`. Like the utility's update `rate`, this is a pointer, allowing you to bind it to an external variable. By default it's bound the effect's local variable, `baseRateOrig`.

* int32_t **[rateRangeMin]()** (it can be negative) -- The lowest possible random amount to be added to the `baseRate`. _**Must be**_ less than `rateRangeMax`.

* int32_t **[rateRangeMax]()** (it can be negative) -- The highest possible random amount to be added to the `baseRate`. _**Must be**_ greater than `rateRangeMax`.

* uint16_t **[pauseTime]()** -- The time (ms) the utility will pause for after finishing a transition.

* uint16_t* **[rate]()** -- Update rate (ms). Is a pointer, allowing you to bind it to an external variable. By default it's bound the effect's local variable, `rateOrig`. See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `rate` entry for more. 

## Outputs:

* uint16_t **[outputRate]()** -- The output rate of the utility (see intro).

## Other Settings:

* bool **[usePauseRatio]()** (default true) -- If true, then the utility will adjust the pause time after each transition in proportion to the difference between the current output rate and the new target rate (see notes in intro).

* bool **[active]()** (default true) -- If false, the utility/effect will be disabled (updates() will be ignored). See [common vars](https://github.com/AlbertGBarber/PixelSpork/wiki/Common-Effect-Variables-and-Functions) `active` entry for more details.

## Class Functions:

* ```C++
  void reset();
  ```
  Picks a new random update rate and removes any pauses.

* ```C++
  void resetToBaseRate(); 
  ```
  Resets the `outputRate` to the `baseRate`. Also turns the utility off by setting `active` to false.

* ```C++
  void pickNewRate(); 
  ```
  Picks a new end rate to transition to (you shouldn't need to call this).

* ```C++
  void update();
  ```
  Updates the effect. 

## Flags:

* bool **[paused]()** -- Set true when the utility is paused. Is reset to false once the pause time has passed.

