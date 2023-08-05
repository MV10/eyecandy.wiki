The eyecandy library has several basic parts:

* Audio capture and audio data
* Conversion of audio data to shader textures
* Audio texture representations
* Windowing and shader base/helper clases

This wiki explains these parts of the library and how to use them. 

Since only developers will care about a library, I assume you are already using (or able to obtain) the .NET SDK and Visual Studio or some other IDE. For help setting up the other parts of your system, refer to the [Windows](https://github.com/MV10/monkey-hi-hat/wiki/1.-Windows-Quick%E2%80%90Start) or [Linux](https://github.com/MV10/monkey-hi-hat/wiki/2.-Linux-Quick%E2%80%90Start) Quick-Start pages in the monkey-hi-hat wiki. Although that wiki is about the visualization program which uses eyecandy, nearly all of the setup process is actually in support of eyecandy.

_Major Dependencies_

* [OpenTK](https://github.com/opentk/opentk)
* GLFW
* [OpenAL Soft](https://github.com/kcat/openal-soft)
* [FftSharp](https://github.com/swharden/FftSharp)
* .NET6

Raspberry Pi will require OpenGL ES 3.2, and although the Pi is no longer an important target from me, everything in the library, the visualization program I'm writing, and the shaders, are still currently pegged to that version -- mostly because I'm converting WebGL-based shaders right now, and WebGL is based on OpenGL ES 2.0.