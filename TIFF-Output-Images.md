# Output Formats

This document provides useful details about the output images as well as information that may be necessary for custom, programmatic processing of the images. Currently, if a separate target image is used, unfortunately only the color managed and spectral artwork images are outputted. The corresponding target images are not saved.

## Color Managed
The color managed image is the calibrated image of the artwork. The image is a 16 bit, uncompressed, [ProPhoto RGB](https://en.wikipedia.org/wiki/ProPhoto_RGB_color_space) tiff. Except for the artist tag, it is a standard tiff file and can be opened by common image viewers and editing programs. The artist tag contains the matrices that were used with the preprocessed spectral image to create the color managed image. 

The output filename is in the format: `BeyondRGB_CM_<UNIX timestamp>.tiff`. 

### TIFF properties
| Tag             | Value       |
|-----------------|-------------|
| Artist (more info below)| Custom JSON data |
| Width           | Image width |
| Height         | Image height |
| SamplesPerPixel | 3           |
| BitsPerSample   | 16          |
| RowsPerStrip    | 1           |
| PhotoMetricInterpretation | RGB |
| PlanarConfiguration | Chunky  |
| ICC Profile | ProPhoto.icm binary |
| Orientation     | Top Left     |
| Software     | BTRGB v<X.X.X> |
| Make (if found in RAW) | Camera make |
| Model  (if found in RAW) | Camera model |

### Artist Tag

The JSON data contains three objects:
- `ColorSpace`: A string of the color space name.
- `Offset_opt`: A matrix containing the optimized offset values subtracted from every corresponding channel of each pixel in the preprocessed spectral image.
- `M_opt`: A matrix multiplied by the preprocessed spectral image (after `Offset_opt` was subtracted) to yield this color managed image.

The `cv_type` parameter of the matrix objects is the OpenCV matrix type identifier (like CV_32FC1). Currently, the matrix type is always CV_32FC1 so the bitmap data can be assumed as an array of 32-bit floating point numbers.

```
{
  "ColorSpace": "<Color space name>",
  "M_opt": {
    "cols": <uint>,
    "rows": <uint>,
    "cv_type": <uint>,
    "data": [<float32> array of length (cols x rows)]
  },
  "Offset_opt": {
    "cols": <uint>,
    "rows": <uint>,
    "cv_type": <uint>,
    "data": [<float32> array of length (cols x rows)]
  }
}
```

## Spectral Image
The spectral image is a stack of the preprocessed input channels. Although this image is not calibrated in anyway, the artist tag contains the optimized matrices used to create both the color managed image, and the calibrated 36-channel spectral reflectance stack. Each channel in the spectral reflectance stack represents the reflectance across the entire image for a given wavelength. The wavelengths of those 36-channels are in the range 380-730nm inclusively at 10nm increments.

Six channels is not a common format for tiff files. The image is marked as grayscale with five extra unspecified channels. While this image is not intended for use in common viewers, some may be able to show a grayscale image of the first channel (the red channel from the first input image). A potentially better format than what is currently used would be a multi-page tiff, with each channel saved as a separate grayscale image. This format would be preferential because editing tools like GIMP can open each page as a separate layer. Unfortunately this format was not implemented due to a lack of time.

The output filename is in the format: `BeyondRGB_SP_<UNIX timestamp>.tiff`

### TIFF properties
| Tag             | Value       |
|-----------------|-------------|
| Artist (more info below)| Custom JSON data |
| Width           | Image width |
| Height         | Image height |
| SamplesPerPixel | 6           |
| BitsPerSample   | 16          |
| RowsPerStrip    | 1           |
| PhotometricInterpretation | BlackIsZero |
| ExtraSamples | 5 all Unspecified |
| PlanarConfiguration | Chunky  |
| Orientation     | Top Left     |
| Software     | BTRGB v<X.X.X> |
| Make (if found in RAW) | Camera make |
| Model  (if found in RAW) | Camera model |

### Artist Tag

The JSON data contains four objects:
- `ColorSpace`: A string of the color space name.
- `Offset_opt`: A matrix containing the optimized channel offset values that can be subtracted from this image before multiplying by `M_opt` to yield the color managed image.
- `M_opt`: A matrix that when multiplied by the preprocessed spectral image (after `Offset_opt` was subtracted) yields the color corrected image in the XYZ profile connection space.
- `M_refl_opt`: A matrix that can be multiplied by this preprocessed spectral image to create the 36 channel spectral reflectance stack.

The `cv_type` parameter of the matrix objects is the OpenCV matrix type identifier (like CV_32FC1). Currently, the matrix type is always CV_32FC1 so the bitmap data can be assumed as an array of 32-bit floating point numbers.

`M_opt` and `Offset_opt` are used together to create the color managed image while only `M_refl_opt` is needed to create the spectral reflectance stack.

```
{
  "ColorSpace": "<Color space name>",
  "M_refl_opt": {
    "cols": <uint>,
    "rows": <uint>,
    "cv_type": <uint>,
    "data": [<float32> array of length (cols x rows)]
  },
  "M_opt": {
    "cols": <uint>,
    "rows": <uint>,
    "cv_type": <uint>,
    "data": [<float32> array of length (cols x rows)]
  },
  "Offset_opt": {
    "cols": <uint>,
    "rows": <uint>,
    "cv_type": <uint>,
    "data": [<float32> array of length (cols x rows)]
  }
}
```

# Matrix operations

All matrices stored in the artist tag are formatted such that they should the left matrix in the multiplication. Here is an example of using M_opt (after Ch1 through Ch6 have had the corresponding offsets subtracted):
```
⌈ X_pcs ⌉   ⌈ M_1,1 ... M_1,6 ⌉   ⌈ Ch1 ⌉
| Y_pcs | = | M_2,1 ... M_2,6 | X | ... |
⌊ Z_pcs ⌋   ⌊ M_3,1 ... M_3,6 ⌋   ⌊ Ch6 ⌋
```

However, when the image bitmap is loaded into an OpenCV Mat object with the image's width, height, and channel dimensions, it is not in the correct format needed for the right matrix. The OpenCV image matrix can be converted to the right matrix format using the following:
```
cv::Mat right_matrix = im.reshape(1, im.rows * im.cols).t();
```
Reshaping the matrix header to `channels = 1`, `rows = number of pixels`, and `columns = number of original channels` converts the image matrix to this format (without copying data):
```
[ Ch1 Ch2 Ch3 ... ChN ]
```
This format is the transpose of the desired right matrix, and therefore transposing it gives us the correct format:
```
⌈ Ch1 ⌉
| ... |
⌊ Ch6 ⌋
```
Since transposing in OpenCV actually copies data, the resulting image matrix needs to be re-transposed (copying all the image data a second time) and shaped back to its original dimensions. However, copying all the image data twice can be avoided by using the matrix property: `(MxI)t = It x Mt`. Since we already have the transpose of the right matrix (the reshaped image matrix), transposing the much smaller left matrix, and swapping the left/right order of multiplication will yield a result that does not need to be re-transposed to the correct image matrix format (only reshaping which doesn't copy data).
```
                                                  ⌈ M_1,1 M_2,1 M_3,1 ⌉
[ X_pcs Y_pcs Z_pcs ] = [ Ch1 Ch2 Ch3 ... ChN ] X |  ...   ...   ...  |
                                                  ⌊ M_1,N M_1,N M_3,N ⌋   
```