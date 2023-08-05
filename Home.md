The eyecandy library has several basic parts:

* Audio capture and audio data
* Conversion of audio data to shader textures
* Audio texture representations
* Windowing and shader base/helper clases

This wiki explains the technical aspects of the library and how to write programs using the library. It is oriented to developers who are already familiar with .NET6 development. 

If you're just looking for a visualizer, you should look at my [monkey-hi-hat](https://github.com/MV10/monkey-hi-hat) application instead. A Windows binary is available in the [Releases](https://github.com/MV10/monkey-hi-hat/releases) section, and usage is detailed in the [wiki](https://github.com/MV10/monkey-hi-hat/wiki). 

There users and developers alike will also find help setting up your Windows or Linux system for audio loopback in the Quick-Start sections, as well as help understanding audio textures and porting or creating visualization shaders, which are also important topics for writing your own eyecandy-based application.

_Major Dependencies_

* [OpenTK](https://github.com/opentk/opentk)
* GLFW
* [OpenAL Soft](https://github.com/kcat/openal-soft)
* [FftSharp](https://github.com/swharden/FftSharp)
* .NET6
