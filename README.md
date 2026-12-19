# Hz Tool for Meta Quest

A small "Unknown Sources" (sideloaded) app for Meta Quest that shows your headset's display info and lets you ask for a refresh rate.

## What's in the app
- A big live readout of the refresh rate, plus a live FPS counter
- The refresh rates the screen reports, plus device model, Android version, screen size and DPI
- A 1-120 Hz slider (with -10 / -1 / +1 / +10 buttons and 72 / 90 / 120 presets) and an **Apply** button that asks the system for that rate, then checks what really happened

## Honest limits
- Quest screens don't run at 1 Hz. The lowest normal rate is 72 Hz (60 Hz is for video apps only). Quest 3S tops out at 120 Hz. Quest 3 can go higher on new software.
- Quest lets each app choose its refresh rate for itself while you are inside it (through OpenXR). This is a normal 2D app, so it can only *ask*, and Quest may ignore it. The message under **Apply** tells you what really happened.
- A version that really sets the rate would have to be an immersive OpenXR app. That is the next step.

## Get the APK (no PC needed)
1. Put these files in a GitHub repo, using the paths listed below.
2. Open the **Actions** tab. The *Build APK* workflow runs by itself (or press **Run workflow**). It takes a few minutes.
3. When it is green, open **Releases > Latest build** and download `HzTool-debug.apk`.
4. On the Quest: turn on Developer Mode in the Meta Horizon phone app, download the APK in the Quest Browser, and install it with an APK installer app. Open it from **Library > Unknown Sources**.

## Files
```
.github/workflows/build.yml
settings.gradle
build.gradle
src/main/AndroidManifest.xml
src/main/java/com/hztool/quest/MainActivity.java
README.md
```
