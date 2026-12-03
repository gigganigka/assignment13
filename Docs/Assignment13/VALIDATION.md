# Validation — 2026-12-03

Prepared on the complete Assignment 12 source tree. Included checks are recorded in CHECK_RESULTS.txt. Python asset/source checks and C# tree-sitter syntax parsing do not compile the game against Unity or compile Shader Graph/HLSL for a platform.

Offline checks cover unique GUIDs and references, three data-driven level layouts/save wiring, sound/mixer assets, actual Shader Graph objects/slot directions/alpha path, shader/material/tuning references, URP overrides, particle recipe limits, real gameplay hooks, one timeScale writer, scaled camera motion, input preservation through cosmetic freeze and the measured FPS/comparison UI source paths.

Tools → Assignment 13 → Check Juice Assets and Time Safety contains actual Unity checks for the imported graph shader/material, particle shader, profile overrides and the pure HitStopState. Cases include realtime expiry, repeated hits, pause mid-freeze, focus suspension/return, explicit resume, cancellation and invalid/oversized durations. These editor checks have **not** been run here. Live audit checks the camera's post-processing and actor material in Play Mode.

No Unity Editor, Unity assemblies/compiler, iPhone or audible/visual play session is available in the preparation environment. Pending: Unity import and shader compilation; by-eye particle/flash/win visibility/readability; pause/scene/focus/held-touch regressions; actual Windows/Web builds; native iOS export/signing if required; phone multitouch; 30+ FPS measured in busy gameplay; actual Profiler connection; phone FPS and Profiler screenshots; narrated MP4 with matched side-by-side takes. No build, screenshot or performance/recording result is fabricated.

The original audio settings/save format and gameplay balance are preserved. Existing Assignment 11/12 checks remain available. Earlier documents describe earlier tasks; Assignment13 docs govern this submission.
