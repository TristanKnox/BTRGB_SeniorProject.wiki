# Backend Dependencies
The following is a list of the open-source libraries that the backend uses. Each of these libraries is installed and managed by [vcpkg](https://vcpkg.io/en/index.html)

* [lcms](https://www.littlecms.com/)
  - DeltaE calculations and some color space conventions
* [libraw](https://www.libraw.org/docs/API-CXX.html):
  - Reading raw image formats
* [Lib Tiff](https://libtiff.gitlab.io/libtiff/)
  - Reading and writing from and to .tiff format
* [websocketpp](https://docs.websocketpp.org/)
  - Base for Backend server
* [Asio](https://think-async.com/Asio/)
  - Required by websocketpp
* [jsoncons](https://github.com/danielaparker/jsoncons)
  - JSON parsing and writing
* [libpng](http://www.libpng.org/pub/png/libpng.html)
  - Writing to png
* [cppcodec](https://vcpkg.info/port/cppcodec)
  - Encoding/decoding base64 image data
* [opencv4](https://opencv.org/opencv-4-0/)
  - Image manipulation
  - Pixel registration
  - Matrix math
  - Min Problem Solver
  - Image Sharpening and Noise Reduction