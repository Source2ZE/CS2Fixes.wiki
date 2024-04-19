## Toggling Respawn (ZE Exclusive)
With our remake of Zombie:Reloaded into CS2 as Zombie:Reborn, and also supported by other CS2 ZE implementations, a new feature has been added that mappers need to use to disable (or re-enable) zombie respawns, typically after a "nuke" at the end of the map. This replaces the old `trigger_hurt` based automatic "repeat kill detectors", which were often vulnerable to false positives.

**All CS2 Zombie Escape maps with a nuke ending must implement this to ensure gamemode compatibility.**

To toggle zombie respawning, create an additional output on whatever entity triggers the nuke targeting `zr_toggle_respawn`, using whatever delay is necessary, with one of the following inputs:
- `Trigger` - A simple toggle: Disables respawns if enabled, enables respawns if disabled
- `Disable` - Disables respawns if enabled, does nothing if already disabled
- `Enable` - Enables respawns if disabled, does nothing if already enabled

Here is an example of using `Trigger` to immediately toggle zombie respawning in Hammer:

![image](https://user-images.githubusercontent.com/47224085/231277918-4bdc8c52-30eb-4231-9746-8c8a61608469.png)

_It will appear as an invalid output, but it will work on a live server_

***