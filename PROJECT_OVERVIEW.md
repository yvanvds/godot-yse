# Project overview

The design, and the decisions behind it. Keep it current in the same change that alters it.

## Layers

| Layer | Where | What |
| ----- | ----- | ---- |
| Engine | `third_party/yse-soundengine` (submodule) | libyse. Only its C API (`YseEngine/c_api/include/yse_c/`) is used |
| Binding | `src/` | C++ with godot-cpp: Godot classes around the C handles, one file per subsystem |
| Generated binding | `src/generated/` | The DSP processors: about 2,200 of the 2,850 C functions, written by `tools/` from the headers and a spec |
| Godot layer | `addons/yse/` | What users install: the libraries, nodes, editor help |
| Tests and demo | `tests/`, `demo/` | GUT tests in headless Godot on the offline engine; a demo project |

## Decisions

- **The C API, not the C++ API.** It is the only entry point YSE supports for bindings, it
  has no C++ ABI to match, and the coverage can be checked by script. What it lacks is
  added in YSE, with an issue there, not worked around here.
- **The engine is a submodule at a fixed commit, built from source** together with the
  extension. YSE 3.4.0 plays every sound 6.4 % too high at 44.1 kHz
  (yvanvds/yse-soundengine#1548, fixed after it) and has no `~modal`, so the pin is a
  commit of `dev`. Move it to a release tag once there is one with both.
- **Names**: `Yse` + the name in YSE: `YseSound`, `YseChannel`, `YsePatcher`. The engine
  itself is the singleton `Yse`. Methods and properties in `snake_case`; a C getter and
  setter pair is one property. Enums belong to the class that uses them.
- **Lifetime**: classes are `RefCounted` and own their C handle. What the engine still
  reads (a buffer that plays, a patcher in a sound) is kept alive by a reference, so
  GDScript can never free something the engine uses.
- **Threads**: the C API is used from the main thread, and `Yse` updates the engine once
  per frame by itself. Callbacks of the engine become signals on the main thread. No
  GDScript ever runs on the audio thread.
- **Errors**: a call that can fail returns a Godot `Error` or a `bool`, and the reason is
  in the output, as other Godot classes do. Never a crash.
- **Godot's own audio** keeps working beside it. YSE opens its own output device.
- **Files**: `res://` and `user://` paths work everywhere YSE takes a file name, also in
  an exported game, where they are inside the `.pck`.

## Verified before the start

On 2026-12-29, with Godot 4.8 on Linux: a GDExtension on the C API played a tone from
GDScript at the right pitch, closed cleanly, and godot-cpp built in under a minute. godot-cpp
is versioned by itself since 10.0; the Godot version is chosen with `GODOTCPP_API_VERSION`.
Fedora has no static libstdc++, so `GODOTCPP_USE_STATIC_CPP=OFF` is needed there.
