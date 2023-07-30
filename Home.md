The eyecandy library has several basic parts:
* Audio capture and audio data
* Conversion of audio data to shader textures
* Audio texture representations
* Windowing and shader base/helper clases

This wiki explains these parts of the library and how to use them. It also explains how to configure Windows and Linux audio loopback, since that is required to intercept the audio being played on the computer, and how to get GLFW support on Raspberry Pi (currently Raspbian, which is based on Debian 11 aka Bullseye), and how to enable OpenGL ES version 3.2 on that version of the Pi OS.

_Major Dependencies_

* [OpenTK](https://github.com/opentk/opentk)
* GLFW
* [OpenAL Soft](https://github.com/kcat/openal-soft)
* [FftSharp](https://github.com/swharden/FftSharp)
* .NET 6.x

Raspberry Pi will require OpenGL ES 3.2, and although the Pi is no longer an important target from me, everything in the library, the visualization program I'm writing, and the shaders, are still currently pegged to that version -- mostly because I'm converting WebGL-based shaders right now, and WebGL is sort of similar to OpenGL ES.