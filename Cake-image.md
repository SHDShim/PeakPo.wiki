## Open a poni file

[[https://github.com/SHDShim/peakpo-v7/blob/master/screenshots_for_wiki/Cake.png]]

Cake image is the unrolled diffraction image.  Therefore it is not truly raw data but contains important information which cannot be obtained just by diffraction pattern.  

`PeakPo` plots a cake image of your base pattern directly above the base pattern, assisting accurate peak identification.  In order to process a `tif` image file to a `cake` image, `PeakPo` needs to know the calibration parameters.  Therefore, a `poni` file should be provided first.

You may input a `poni` file by pressing the `Get PONI` push button in the `Cake` tab.

## Plot a cake image

`PeakPo` assumes that your `tif` file has the same file name as your base pattern file (only difference is the file extension) and exists in the same folder where the base pattern is located.  Therefore, it won't ask you to find the `tif` file.  As soon as a `poni` file is provided, `PeakPo` processes the related `tif` to a `cake` image.  `PeakPo` does not plot raw `tif` image.  

## Control a cake image

`Peakpo` provides slide bars and a spin box to control the contrast of the `cake` image.  In the `View` box of the `Cake` tab, you can find the slide bars to control the intensities for the white and black colors in the `cake` image.  You cannot invert the gray scale, meaning that you cannot assign the white color to the high intensity.  Black is always for the high intensity.  

Sometimes a few intense diffraction spots can dominate the intensity distribution of a `cake` image.  In this case, the gray scale changes a lot with small changes in the horizontal slide bars.  In order to prevent this issue, `PeakPo` provides a spin box where you can set the maximum value of the slide bar for black.  The number in the spin box is in percentage of the maximum intensity in your `cake` image.  

In order to apply the changes you made, you need to press the `Apply` push button in the box.

## Mask cake image

Under development.

## Make a chi file for an azimuthal angle range

Sometimes you have a few diffraction spots from a course grained polycrystalline samples.  Although they are intense locally in the `cake` image, if you have only a few of them, the integration for the entire azimuthal angle range is not ideal because those peaks will become very weak in the 1D pattern. In this case, it is desirable to integrate for a narrow azimuthal angle range where the diffraction spots exist.  

`PeakPo` provides a push button, called "Wright CHI from current azimuthal range", in the `Cake` tab for this.  First, you should zoom in the area in the `cake` image.  Then you can press the button.  In this case, `PeakPo` reads azimuthal angle range from the zoom in image you made, but integrates over the entire two theta range.

## Change the vertical size of a cake image

In the `View` box of the `Cake` tab, `PeakPo` provides a slide bar for the vertical size of the `cake` image.  You need to press the `Apply` button to apply the change to the plot.  