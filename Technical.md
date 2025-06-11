# Technical Information

## **Image Import Pipeline**

#### **Pakon/raw-data images**
raw-data file images (like those generated from Pakon scanners) are read in, and a 2.2 gamma correction is applied (identical to the operation performed by the [Pakon Planar Raw Converter](https://github.com/alibosworth/pakon-planar-raw-converter)). From there the selected IDT is applied to bring the image into Linear AP1 (ACEScg).

#### **Camera Raw Images**
RAW images from digital cameras and scanners are debayered using LibRaw. Debayer settings depend on the **Performance Mode** setting. With it **enabled**, images are debayered in half res using the PPG algorithm (user_qual option 2).

With **Performance Mode** ***disabled***, images are debayered in full-res, using the selected algorithm in the user preferences (default AMaZE - 10).

**NOTE:** On export all images are debayered in full res using the user-selected algorithm, regardless of the performance mode settings.

Images are debayered directly into Linear ACES (AP0, and an AP0 -> AP1 matrix operation is performed).

#### **Standard Image Formats**
Standard image formats are read using OpenImageIO. Images are read directly into full 32-bit floating point buffers. From there the selected IDT is applied to bring the images into Linear AP1 (ACEScg).


## **Performance Mode**
Performance mode is a feature that will dynamically load/unload rolls as the selected roll changes. It also will scale images down to a max resolution on import to speed up working. The **Roll Timeout** user preference setting dicatates how long a roll needs to be inactive/in the background before it is unloaded. This will prevent rolls from rapidly loading/unloading should you swap between them quickly.

**NOTE:** Images are always exported at their original resolution, regardless of the performance mode settings.

<!-- Roll loading -->
When cycling between rolls, images that are currently re-loading will show an orange dot next to their filename in the thumbnail viewer.

## **Color Pipeline**
![colorPipeline](images/ColorPipeline.png)
Filmvert utilizes OpenColorIO as its color pipeline. Pakon and standard image formats are brought into the working Linear AP1 (ACEScg) colorspace using an Input Device Transform (IDT). By default this is set to sRGB display, as most standard images are likely to be in sRGB. In testing, the inverse display transform has provided a better result for images than the other sRGB input profiles within the OCIO config.

Within the grade parameters, the **Lift**, **Gamma**, **Gain**, **Offset**, and **Multiply** operations occur within the [JPLog2 colorspace](https://colourlab.ai/jplog2/) (JPLog2 Gamma, AP1 color primaries). This is to give a better feel to those controls and to function a bit more as a color corrector, than a mathematical grade.

On export, images are rendered, and the selected Output Device Transform (ODT) is applied. This makes it easy and practical to bring images into other applications/other workflows while maintaining compatibility.

For example, exporting out as ADX10 to bring into a standard video color corrector as a standard film scan.


## **Inversion Math**
The following pseudo-code with comments describes the initial inversion pipeline:
```
invertedPixel = (baseColor / rawPixel) * 0.1;
// The base color divided by the input pixel.
// Multipled down to bring into a sane range.

wpbpPixel = (invertedPixel - blackPoint) / (whitePoint - blackPoint);
// Setting the analysis white point and black point.

// Grade operations
// OCIO Output Transform

```

The full image processing pipeline can be found in the ```glslKerenls.h``` header file.
