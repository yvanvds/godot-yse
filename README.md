# godot-yse

The [YSE sound engine](https://github.com/yvanvds/yse-soundengine) for Godot 4: 3D sound,
mixing, DSP, patches, synthesizers, MIDI and generative music, from GDScript.

**Status: just started, nothing to use yet.** The [issues](https://github.com/yvanvds/godot-yse/issues)
are the plan.

## What it will be

A Godot addon (GDExtension) that is as complete as
[dart-yse](https://github.com/yvanvds/dart-yse): everything in YSE's C API can be used
from GDScript, and a check fails when something is missing. On top of that it fits in with
Godot: sounds load from `res://`, engine callbacks are signals, there are nodes for sounds
and the listener in a 3D scene, and the help is in the editor.

Platforms: Linux and Windows first, then Android.

## Licence

GPL-3.0-or-later, as YSE itself. See [`LICENSE`](LICENSE). A game that ships with this
addon has to follow the GPL for its code.
