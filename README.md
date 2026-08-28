# Automatic-Loop-Media-Player
## What is it?

A lightweight Qt 6 desktop application that continuously displays a looping video overlay above other applications.

The application starts with a default video and keeps it playing continuously while other applications are in use.

## Features

- Always-on-top video overlay
- Continuous video playback
- Looping playback
- Minimal desktop UI
- Built with Qt 6 and CMake
- Allows changing the video using a local source / online download link

## How does it look?

It's the small video player in the bottom-right corner.

[demo.webm](https://github.com/user-attachments/assets/9602c6b6-5df3-45b6-9085-9cc69905cdf6)

## Building

This project requires Qt 6.8 or newer.

If Qt is installed in a non-standard location, provide its installation path when configuring:

```bash
cmake -S . -B build \
    -DCMAKE_PREFIX_PATH="/wherever/Qt/is/installed"

cmake --build build
```

This should generate an executable in "./build". Run it :

```bash
./build/automatic-loop-media-player
```

## Origin

This project was developed by modifying the Qt Multimedia Media Player example:

[https://code.qt.io/cgit/qt/qtmultimedia.git/tree/examples/multimedia/video/mediaplayer?h=6.11](https://code.qt.io/cgit/qt/qtmultimedia.git/tree/examples/multimedia/video/mediaplayer?h=6.11)

The original Qt code and applicable licensing information are retained where required.
