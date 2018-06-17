**KNLMeansCL** requires a compatible CPU or GPU (see list above) and the [Visual C++ Redistributable Package for Visual Studio 2015](http://www.microsoft.com/en-us/download/details.aspx?id=48145).

**Compatible CPU**
- AMD 15h (Bulldozer) Family CPU/APU or greater (at least [AMD APP SDK v2.6](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk)).
- Intel 1st (Nehalem) Core CPU or greater (at least [OpenCL Runtime 13.1](http://software.intel.com/en-us/articles/opencl-drivers)).

**Compatible GPU**
- AMD HD 5800 Series GPU or greater (at least [Catalyst 11.12](http://support.amd.com)).
- Intel HD Graphics 2500 or greater (at least [OpenCL Drivers 2013](http://software.intel.com/en-us/articles/opencl-drivers)).
- NVIDIA GeForce GT 640 or greater (at least [Video drivers 350.12 WHQL](http://www.nvidia.com/download/find.aspx)).

Although not tested the program should be compatible with OpenCL accelerators.

Full [list](http://www.khronos.org/conformance/adopters/conformant-products#opencl) of all OpenCL conformant products maintained by the Khronos Group.

If your device is not compatible with OpenCL 1.2, you can try this legacy version [0.6.11](/Khanattila/KNLMeansCL/releases/tag/v0.6.11). Install [Visual C++ Redistributable Package for Visual Studio 2013](http://www.microsoft.com/en-US/download/details.aspx?id=40784).