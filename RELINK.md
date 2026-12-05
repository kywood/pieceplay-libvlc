# Replacing LibVLC in PiecePlay (relinking)

The PiecePlay Android app uses the LibVLC built from this repository. LibVLC, libvlcjni and
GnuTLS are under the GNU LGPL 2.1 (or later); GNU Nettle, GNU MP and the gnulib / libunistring
files inside GnuTLS are used under the GNU LGPL version 3. You may modify these libraries and run
PiecePlay with your modified build. This page explains how.

The app loads LibVLC as ordinary shared libraries from its APK: `lib/<abi>/libvlc.so` (VLC, its
modules and the bundled third-party libraries, statically linked into one library),
`lib/<abi>/libvlcjni.so` (the JNI glue) and `lib/<abi>/libc++_shared.so`. Replacing these files is
the relinking the LGPL provides for. The Java side (`org.videolan.libvlc.*`) is kept unrenamed in
the app, so a library built from this repository with the same Java API works in its place.

## 1. Get the exact sources

Every PiecePlay release names the LibVLC version it uses (for example `3.7.5-lgpl.5`) in its
open source licence screen. For that version:

- this repository at the tag of the same name (`git clone` and `git checkout <tag>`): libvlcjni,
  the VLC patches in `libvlc/patches/` and the build scripts;
- the Release of the same name: `...-vlc-sources.tar.xz` (VLC with the patches applied, as built)
  and `...-contrib-sources.tar` (the upstream source archives of every bundled library, including
  GnuTLS, Nettle and GMP), with `SHA256SUMS`.

## 2. Make your change

- VLC or a module: commit your change in a VLC checkout made by `buildsystem/get-vlc.sh`, export
  it with `git format-patch --thread` and add the file to `libvlc/patches/` after the last one.
  `get-vlc.sh` applies the patches with `git am --message-id` and checks each by its `Message-Id`
  line (see the existing patches for the format).
- A bundled library (GnuTLS, Nettle, GMP, FFmpeg, ...): change its rules or add a patch under
  `vlc/contrib/src/<name>/` the same way (as patch `0022` does for FFmpeg), or replace the source
  archive and its line in `vlc/contrib/src/<name>/SHA512SUMS`.
- libvlcjni (Java/JNI): edit `libvlc/` directly. Keep the public Java API unchanged, or the app
  cannot call it.

## 3. Build

Linux (or WSL2) with Docker. The compilers and the NDK come from the official VideoLAN build
images named in `buildsystem/pieceplay-docker-build.sh`.

```sh
# one checkout per ABI: arm64, arm, x86_64 or x86
./buildsystem/pieceplay-docker-build.sh arm64 t
# -> libvlc/jni/libs/arm64-v8a/libvlc.so, libvlcjni.so, libc++_shared.so
```

- The second argument is the licence profile. PiecePlay releases from `3.7.5-lgpl.5` on use `t`
  (LGPL 2.1 build plus GnuTLS, needed for Chromecast); earlier ones use `a` (no GnuTLS). Use the
  profile of the release you replace; `README.md` describes both.
- The build stops if a GPL-only source file ends up linked (`buildsystem/pieceplay-gpl-sources.py`).
- Optional AAR: copy the other ABIs into `libvlc/jni/libs/` and run
  `./buildsystem/pieceplay-docker-aar.sh` (`PIECEPLAY_AAR_ABIS=arm64-v8a` for one ABI).
- The same build runs on GitHub Actions: fork this repository and start the "Reproduce AAR"
  workflow (`license`, `abis` inputs). Its `libs-<abi>` artifacts hold the three libraries.

## 4. Put the libraries into the app

Android only installs signed packages, and an update must carry the same signature as the
installed app. Your modified app is therefore signed with your own key and installed in place of
the store version (uninstall the store version first; its data is not kept).

1. Get the app's APK files from your device:

   ```sh
   adb shell pm path com.gamenuri.pieceplay        # lists base.apk and split_config.*.apk
   adb pull <each path>
   ```

   The native libraries are in the ABI split (for example `split_config.arm64_v8a.apk`), or in
   the single APK if there is only one.
2. Replace `lib/<abi>/libvlc.so`, `lib/<abi>/libvlcjni.so` and `lib/<abi>/libc++_shared.so` in
   that APK with your build (for example with `zip` after extracting, keeping the paths). Keep
   the libraries uncompressed and page-aligned:

   ```sh
   zip -0 -r split_config.arm64_v8a.apk lib/arm64-v8a/libvlc.so lib/arm64-v8a/libvlcjni.so lib/arm64-v8a/libc++_shared.so
   zipalign -P 16 -f 4 split_config.arm64_v8a.apk aligned.apk
   ```
3. Sign every APK of the set with the same key of your own (Android SDK build-tools):

   ```sh
   apksigner sign --ks my.keystore base.apk
   apksigner sign --ks my.keystore aligned.apk   # and every other split
   ```
4. Install the set:

   ```sh
   adb uninstall com.gamenuri.pieceplay
   adb install-multiple base.apk aligned.apk <other splits>
   ```

Features that depend on the original signature (Google sign-in or Play services checks, if any)
may not work in a re-signed app; playback through LibVLC does not depend on them.

## 5. Questions

Open an issue in this repository.
