#### Benchmark ####

| | cmode | AviSynth | VapourSynth |
| :--------------- | :---------------: | :---------------: | :---------------: |
| YUV420P8 | False | 37 fps  | 35 fps  |
| YUV420P9  | False | - | 33 fps |
| YUV420P10  | False | -  | 33 fps  |
| YUV420P16  | False | 35 fps  | 34 fps  |
| YUV444P8  | True | 28 fps  | 27 fps  |
| YUV444P9  | True | -  | 22 fps  |
| YUV444P10  | True | -  | 23 fps  |
| YUV444P16  | True | 23 fps  | 23 fps  |
| RGB24  | - | - | 27 fps  |
| RGB27  | - | - | 23 fps  |
| RGB30  | - | - | 23 fps  |
| RGB48  | - | - | 23 fps  |
| RGBA32 | - | 28 fps  | - |

1280x720, KNLMeansCL(d=1, a=2, s=4, device_type="GPU"), version 0.7.0.

Tested with the following configuration: Intel Core i5 2500K (4.2GHz), 8GB DDR3-1600 MHz, NVIDIA GeForce GTX 760, Windows 10 64bit.