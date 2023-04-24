<summary><b><u>Home</u></b></summary>
<!--<details open></details>-->
<summary><b><u>Starter Guide</u></b></summary>

  * Specs Overview and Wiring LEDs
  * Basic Setup
  * More Advanced
  * Palettes and Util Classes
  * Beyond

<summary><b><u>Segments</u></b></summary>

  * Segment Basics
  * Section Types
  * Rainbows and Gradients (color modes)
  * Advanced Segment Usage (single, bri, DLED) 
  * Segment Vars & Functions
  * Segment Drawing Functions

<summary><b><u>Palettes</u></b></summary>

  * Palette Basics
  * Palette Functions
  * Palette Utility Classes
    * Palette Blender
    * Palette Cycle
    * Palette Single Cycle
    * Palette Slider
    * Palette Noise

<summary><b><u>Patterns</u></b></summary> 

   * Pattern Basics
   * Pattern Functions

<summary><b><u>Effects</u></b></summary> 

  * Effects Basics
  * Color Modes
  * Effect Utility Classes
    * Effect Set
    * Effect Set Fader
    * Effect Fader

<summary><b><u>Effect List</u></b></summary>
<details><summary>Show/Hide List</summary>

  * Breath
  * Breath Eye **_Seg Line_**
  * Rainbow Cycle
  * Rainbow Cycle **_Seg Line + Seg_**
  * Cross Fade Cycle
  * Twinkle **_Seg Line_**
  * Twinkle2 _Seg Line + Seg_
  * Twinkle Fast _Seg Line + Seg_
  * Shifting Sea _Seg Line_
#include "Effects/ShiftingRainbowSeaSL/ShiftingRainbowSeaSL.h"
#include "Effects/FairyLightsSLSeg/FairyLightsSLSeg.h"
#include "Effects/DissolveSL/DissolveSL.h"
#include "Effects/SoftTwinkleSL/SoftTwinkleSL.h"
#include "Effects/GlimmerSL/GlimmerSL.h"
#include "Effects/ShimmerSL/ShimmerSL.h"
#include "Effects/TheaterChaseSL/TheaterChaseSL.h"
#include "Effects/GradientCycleSL/GradientCycleSL.h"
#include "Effects/GradientCycleFastSL/GradientCycleFastSL.h"
#include "Effects/StreamerSL/StreamerSL.h"
#include "Effects/StreamerFastSL/StreamerFastSL.h"
#include "Effects/RollingWavesSL/RollingWavesSL.h"
#include "Effects/RollingWavesFastSL/RollingWavesFastSL.h"
#include "Effects/RollingWavesSL2/RollingWavesSL2.h"
#include "Effects/ParticlesSL/ParticlesSL.h"
#include "Effects/LarsonScannerSL/LarsonScannerSL.h"
#include "Effects/PoliceStrobeSL/PoliceStrobeSL.h"
#include "Effects/StrobeSLSeg/StrobeSLSeg.h"
#include "Effects/Fire2012Seg/Fire2012Seg.h"
#include "Effects/Fire2012SL/Fire2012SL.h"
#include "Effects/PrideWPalSL/PrideWPalSL.h"
#include "Effects/PrideWPalSL2/PrideWPalSL2.h"
#include "Effects/RainSeg/RainSeg.h"
#include "Effects/RainSL/RainSL.h"
#include "Effects/Pacifica/PacificaPS.h"
#include "Effects/PacificaHueSL/PacificaHueSL.h"
#include "Effects/Lava/LavaPS.h"
#include "Effects/PlasmaSL/PlasmaSL.h"
#include "Effects/Noise16/Noise16PS.h"
#include "Effects/NoiseSL/NoiseSL.h"
#include "Effects/NoiseWavesSL/NoiseWavesSL.h"
#include "Effects/NoiseGradSL/NoiseGradSL.h"
#include "Effects/Fireworks/FireworksPS.h"
#include "Effects/FirefliesSL/FirefliesSL.h"
#include "Effects/EdgeBurstSL/EdgeBurstSL.h"
#include "Effects/ColorMeltSL/ColorMeltSL.h"
#include "Effects/RainbowFontsSL/RainbowFontsSL.h"
#include "Effects/SegWaves/SegWaves.h"
#include "Effects/SegWavesFast/SegWavesFast.h"
#include "Effects/ScannerSL/ScannerSL.h"
#include "Effects/Breath/BreathPS.h"
#include "Effects/BreathEyeSL/BreathEyeSL.h"
#include "Effects/PatternShifterSL/PatternShifterSL.h"
#include "Effects/PatternShifterSeg/PatternShifterSeg.h"
#include "Effects/ColorWipeSLSeg/ColorWipeSLSeg.h"
#include "Effects/ColorWipeSec/ColorWipeSec.h"
</details>

<summary><b><u>Other Utility Classes</u></b></summary>
 
  * Utility Classes Basics
  * Add Glitter
  * Rate Ctrl
  * Rand Rate Ctrl
  * Rate Randomizer
  * Segment Set Check
  * Segment Offset Cycler 
  * Color Mode Fill

<summary><b><u>Utility Function Sets</u></b></summary>

  * Utility Functions Basics
  * Color Utils
  * General Utils
  * Math Utils

<summary><b><u>Contributing</u></b></summary>
  * Creating Your Own Effects
  * More



