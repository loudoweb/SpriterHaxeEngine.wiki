### New features
1. v1 uses only one scml for all Spriters. v2 can now set a scml when creating a Spriter with addSpriter. If you don't set the scml, it will use the default scml set in the SpriterEngine parameters.
1. New macro that serializes your scml(s) to save parsing time in your app
1. Reverse : Play your animation backward
1. Reflect : Play your animation forward/backward
1. flip by inverted scale
1. [Compilations flags](https://github.com/loudoweb/SpriterHaxeEngine/wiki/Compilation-flags)

### Bug fixes and improvements
1. The scml is no longer cloned for each Spriter(less allocations). All current state data of the animation is moved from the scml to the Spriter. (TODO / in progress)
1. less allocations by reusing static instances (SpatialInfo and TimelineKey)
1. fix sub entities time