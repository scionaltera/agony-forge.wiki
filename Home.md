# Agony Forge

Agony Forge is a web based MUD codebase written in Java using Spring Boot.

## Current Status

At the moment Agony Forge is not yet a complete MUD engine. It is a new take on an [older project](https://github.com/scionaltera/agony-engine) which needs quite a bit of new groundwork and planning before it will be usable. Watch this space!

## Versioning

The Agony Forge is currently in `v0.y.z` versions, which means anything is fair game for development. If you're following the pull requests you can expect to see massive refactors, breaking changes in the database update scripts and full database wipes as fairly routine events. The codebase is in very early stages right now and I need the flexibility to adjust as I go. The version numbers are not incremented according to any rigid formula right now. I just increment when I feel like it's appropriate.

When it's time I'll move to `v1.0.0` and adopt a more formal `vx.y.z` versioning scheme:

* Breaks in backwards compatibility (e.g. changes that would require wiping the database) will increment the `x`, or "major" version.
* Substantial refactors or rewrites that visibly and significantly change the game can also increment the `x`, or "major" version. There is no expectation that a `v3.y.z` and a `v2.y.z` version of the game would be at all compatible or even similar to one another, although I will always try to provide a smooth upgrade path from one major version (greater than zero) to the next.
* Each quarter will roll the `y`, or "minor", version number and create a release bundle with all the regular enhancements and bug fixes from throughout the prior quarter. *Individual pull requests need not increment any version number.*
* Critical bug fixes (e.g. security flaws or exploitable bugs) that cannot simply wait for the next release will increment the `z` number.