**KNLMeansCL** is an optimized OpenCL implementation of the Non-local means de-noising algorithm. The NLMeans filter, originally proposed by Buades et al., is a very popular filter for the removal of white Gaussian noise, due to
its simplicity and excellent performance. The strength of this algorithm is to exploit the repetitive
character of the image in order to de-noise the image unlike conventional de-noising algorithms, which typically
operate in a local neighbourhood.

## Table of contents

* [Requirements](/Khanattila/KNLMeansCL/wiki#requirements) 
* [Filter description]
* [License]
* [ChangeLog](/Khanattila/KNLMeansCL/blob/master/CHANGELOG)

## Requirements

**KNLMeansCL** requires a compatible GPU or CPU.

**Compatible GPU**
- AMD HD 5800 Series GPU or greater (at least [Catalyst 11.12](http://support.amd.com)).
- Intel HD Graphics 2500 or greater (at least [OpenCL Drivers 2013](http://software.intel.com/en-us/articles/opencl-drivers)).
- NVIDIA GeForce GT 640 or greater (at least [Video drivers 350.12 WHQL](http://www.nvidia.com/download/find.aspx)).

**Compatible CPU**
- AMD 15h (Bulldozer) Family CPU/APU (at least [AMD APP SDK v2.6](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk)).
- Intel 1st (Nehalem) Core CPU (at least [OpenCL Runtime 13.1](http://software.intel.com/en-us/articles/opencl-drivers)).

**[Full list](http://www.khronos.org/conformance/adopters/conformant-products#opencl)**