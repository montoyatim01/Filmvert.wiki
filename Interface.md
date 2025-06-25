# Interface

### **Menu Bar**
<!-- Menu Bar -->
the menu bar contains all of the main menu options, the list of rolls, as well as the display color settings. These color settings are an opportunity to view the image in various color settings for use in exporting.

### **Thumbnail View**
![thumbnailView](images/UnsavedLoading.png)
All of the active roll's images. The source filename is displayed underneath the image. If the image is loading in from disk, an orange dot will appear to the left of the filename.
**NOTE**: When this dot appears, any changes to the image will not be displayed until the image has finished loading.
Any image with unsaved changes will show an purple dot to the right of the filename.

### **Parameters**
#### **Global**
The values for the analysis and grade operations are set up for individual RGB channel adjustments, as well as global (all-channel) adjustments. They are keyed accordingly:
![slidersGuide](images/SlidersGuide.png)

For the sliders in the main window, holding **shift** while dragging them will drag them at a slower speed. This *does not* apply to the sliders within the color picker popups.

A popup with the opportunity to adjust based on Hue/Sat/Value is available by clicking the color square.

#### **Top Bar**
<!--  Top bar Image -->
**Rotate Left** and **Rotate Right** will change the orientation of the image. **Flip Vertical** and **Flip Horizontal** will flip/mirror the image. The orientation is saved in the metadata of the XMP, and any exported images.

**Show Crop** will display the crop box on the image viewer. Rotation can be adjusted.
**Apply Crop** will apply the current crop settings to the image.
***Note: When crop is enabled, the analysis region and min/max points will not be visible.***

#### **Analysis**
![analysis](images/Analysis_Section.png)
The **Base Color** can be set by holding Cmd + Shift, and clicking and dragging in the image viewer over an area of the clear base. If no film base is visible, this can be left at its default value and analysis will attempt to work around it.

**Analysis Bias** controls how much the image is blurred before scanning for the white point and black point. This helps to smooth out any single pixel anomolies, and provide a more accurate sample of the true brightest and darkest parts of the image.
At times it may be necessary to play with various settings to achieve a neutral starting point.

**Display Analysis Region** shows/hides the analysis crop points in the image viewer.

**Analyze** will trigger an analysis with the set crop points, base color, and bias. This will set the **Analyzed Black Point** and **Analyzed White Point**.

**Reset Analysis** resets the analyzed white point/black point.

**Display Min/Max Points** will display the located minimum/maximum luminence areas in the image used for the white point/black point values. Pasted analysis values from other images will not show a min/max point.

#### **Analysis Adjustments**
**Analyzed Black Point** and **Analyzed White Point** are the darkest and lightest parts of the image. These values can be adjusted to change the balance of the image. In the color window adjustment, the **H** and **S** values can be adjusted to shift the image between white balance and tint values. The **V** value can be adjusted to shift the white point up/down globally


#### **Grade**
![gradeSection](images/GradeSection.png)
After adjusting the analyzed black point and white point, there are basic grading tools to further adjust the image.

**Temperature** and **Tint** adjust the white balance of the images

**Saturation** will adjust the overall saturation of the image.

**Black Point** and **White Point** function in the same way as the analyzed black point and white point. They are there for further customization if desired.

**Lift** **Gamma** and **Gain** function as they would in a standard color corrector, adjusting the shadows, midtones, and highlights respectively.

**Offset** globally shifts the image values up or down, much like printer lights.

**Multiply** applies a multiplication factor against the image.


#### **Status**
![StatusDisplay](images/StatusDisplay.png)
Below the parameters are a couple of options, a status print out, as well as a histogram.

**Bypass Grade** will bypass all operations performed in the **Grade** section. This is useful for A/B changes made after the initial inversion.

**Bypass Render** will bypass both grade and inversion showing the raw un-inverted image.

The **Histogram Slider** will adjust the intensity of the displayed histogram. The checkbox will show/hide the histogram.

The histogram is calculated based on the **Analysis Region** points set. This is useful for excluding film borders and scanning equipment from calculation.
