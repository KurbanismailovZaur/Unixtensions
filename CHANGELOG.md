# v2.0.3

- Added [English](https://mashabela.notion.site/Unixtensions-English-43fb35befbee81cf9b90d6f9c08eb8f4) and [Russian](https://mashabela.notion.site/Unixtensions-43fb35befbee81fc87e2dc39e9e117f3) API guides to the README.
- Linked the documentation and changelog in Unity Package Manager. The runtime API is unchanged.

# v2.0.2

- Corrected the author name so Unity Package Manager groups Unixtensions with the other Codomaster packages.

# v2.0.1
### Update README.md.

- README.md was updated.

# v2.0.0
### Breaking changes and improvements.

- Renamed the package to `com.codomaster.unixtensions`, assembly and namespace to `Unixtensions`; moved scripts to `Runtime`.
- Unity 6 is now required. Switched to the MIT license.
- Moved random selection, shuffling and `MinBy`/`MaxBy` helpers to `IList<T>`.
- Renamed `AsString` to `AsDisplayString` and `RemoveRange(index)` to `RemoveFrom(index)`.
- Removed most camera setters, `CanvasScalerExtensions`, `SceneReference`, the missing-script editor utility, and indexed `With` overloads for colors and quaternions.
- Reduced runtime allocations, fixed numeric and layer-mask helpers, and improved API documentation.

# v1.1.0
### Fixes and new methods.
- `GetRandomElement` methods renamed to `GetRandom`. 
- `Except` and `Shuffled` methods now return list. 
- Added `Shuffle` and `Swap` methods to `IList`. 
- Added `AsRect` method to `Transform`. Added `Rotate` method to `Vector2`.

# v1.0.6
### fixes and updates:
- Added support for `Approx` and `WithRandomSign` methods to `double`. 
- Remove `MaxComponentIndex` and `MinComponentIndex` methods, now just use `Max/MinComponent` instead.
- Small fixes.
