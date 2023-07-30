The eyecandy library has several basic parts:
* Audio capture and audio data
* Conversion of audio data to shader textures
* Audio texture representations
* Windowing and shader base/helper clases

This wiki explains these parts of the library and how to use them. It also explains how to configure Windows and Linux audio loopback, since that is required to intercept the audio being played on the computer, and how to get GLFW support on Raspberry Pi (currently Raspbian, which is based on Debian 11 aka Bullseye).

_Major Dependencies_

* [OpenTK](https://github.com/opentk/opentk)
* OpenGL ES 3.2
* GLFW
* [OpenAL Soft](https://github.com/kcat/openal-soft)
* [FftSharp](https://github.com/swharden/FftSharp)
* .NET 6.x
