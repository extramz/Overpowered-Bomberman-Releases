# Native libraries

Each game package includes the native libraries for its platform. The shared asset catalog does not install executable code.

| Directory | Purpose |
| --- | --- |
| windows/x64 | Windows libraries, including the SDL3 controller bridge |
| linux/x64 | Reserved for Linux shared libraries |
| macos/x64 | Reserved for Intel Mac libraries |
| macos/arm64 | Reserved for Apple silicon libraries |
| android/arm64-v8a | 64-bit ARM libraries bundled in the APK |
| android/armeabi-v7a | 32-bit ARM libraries bundled in the APK |

See [Releases](https://github.com/extramz/Overpowered-Bomberman-Releases/releases) for available builds. A reserved directory does not imply a playable build.
