# AndroidJniBug

A small app that reproduces a bug in the Android runtime (ART) on 64-bit ARM: after native code calls a Java method, constants in the native code can turn into 0.

Fixed in Android 10.

## What you see

`nativeTest()` calls `Worker.work()`, a Java method with a long loop, and then logs an array that should be `2, 2, 3, 4`. On an affected device, items 1 and 2 are 0.

Seen on:

- Nexus 5X: Android 7.1.2 and 8.1.0
- Huawei CPN-W09: Android 7.0

## Run it

Use the release build on a 64-bit ARM device with an affected Android version:

```
./gradlew installRelease
adb logcat -s TEST
```

- **Release build:** the bug needs optimized native code. A debug build sets the constants after the Java call, so nothing is lost. The release build is signed with the debug key, which the Android build tools create on each computer.
- **NDK version:** the build doesn't pin one. With NDK 27 and 29 the compiled code doesn't use the affected registers, so the bug probably won't show. The app was written in 2021, so try an NDK from then.
- **Java version:** Gradle 6.7.1 needs Java 15 or older.

## Cause

This comes from reading the ART source, not from debugging on a device.

1. While a long loop runs, ART switches to a compiled version of the method partway through (on-stack replacement, OSR).
2. The code that makes the switch, `art_quick_osr_stub`, didn't save registers `d8` to `d15`. The ARM64 calling convention says a called function must preserve them.
3. ART clears the new stack frame to 0 first, so the compiled method can restore those registers as 0 when it returns.
4. The native compiler can keep two neighbouring `int` constants in one of those registers during the call. That matches items 1 and 2 becoming 0 together.

ART source: [Android 8.1, without the save](https://android.googlesource.com/platform/art/+/refs/tags/android-8.1.0_r1/runtime/arch/arm64/quick_entrypoints_arm64.S), [Android 10, with it](https://android.googlesource.com/platform/art/+/refs/tags/android-10.0.0_r1/runtime/arch/arm64/quick_entrypoints_arm64.S). Android 9 has the same gap as 8.1, so it is probably affected too.

Fix: [Save floating point registers in art_quick_osr_stub](https://github.com/LineageOS/android_art/commit/956f9fadb33619edb3480d2fe1de144b56814b7e) (April 2019, Google bug 130313339).
