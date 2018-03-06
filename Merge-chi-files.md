[[https://github.com/SHDShim/peakpo-v7/blob/master/screenshots_for_wiki/Cake_integration.png]]

## Azimuthal integration

For spotty diffraction patterns, it is useful to integrate diffraction image for azimuthal ranges where spots are more clear.  For weak peaks, if you integrate over the entire azimuthal range, these weak diffraction lines cannot be clearly resolved in 1D diffraction pattern.

## Make a chi file for an azimuthal angle range

Sometimes you have a few diffraction spots from a course grained polycrystalline samples.  Although they are intense locally in the `cake` image, if you have only a few of them, the integration for the entire azimuthal angle range is not ideal because those peaks will become very weak in the 1D pattern. In this case, it is desirable to integrate for a narrow azimuthal angle range where the diffraction spots exist.  

`PeakPo` provides a push button, called `Write CHI from current azimuthal range`, in the `Cake` tab for this.  First, you should zoom in the area in the `cake` image.  Then you can press the button.  In this case, `PeakPo` reads azimuthal angle range from the zoom in image you made, but integrates over the entire two theta range.


## Selective integration

In `PeakPo`:

1. Open a `cake` image.

2. Zoom in an area in the `cake` image you want to choose for selective integration and then click `Add` button near the bottom of the `cake` tab.  Repeat this until you include all the areas for selective integration.

3. If you have areas to delete from the list, highlight rows to delete in the excel style table in the `cake` tab.  If you click the `Remove` button, `PeakPo` will highlight the areas you chose for delete in the `cake` image and ask your permission to delete them from the list.  

4. Once you are finished, click the `Integrate` button.

__(Note)__ If you have more areas to pick than block, it may be more efficient to choose areas to block rather than integrate.  In this case, first pick the areas you want to block and then click the `Invert` push button.  You will see that the selected areas are inverted.  

__(Note)__ I strongly recommend to maintain `your_original_chi_filename.process_info.chi` format for any processed data from an original chi file.  If you do so, later when you open these files and make them to base pattern, `PeakPo` will still open the correct image file: `your_original_chi_filename.tif` for example.

## Cake markers

From version 7.7.8, users can save the selected areas for the integration as a marker file.  In the marker list, you may add text to the markers in the excel style table.  You can save the markers and later load from other cake images to compare.  

## Merge chi files

If you have a number of `chi` files with the same two theta angles, you can add multiples of `chi` files and generate a single `chi` file.  This is similar to the concept of accumulation in spectroscopy measurements. Although this merging cannot be done in `PeakPo`, I provide a script to do this in the `script` folder of the `PeakPo` package.

1. Copy all the `chi` file to the `PeakPo/scripts/chi` folder.

2. Run:

   ```
   $ python merge_chis.py -i ./chi -o output_filename.chi
   ``` 

__(Tip)__ In order for `PeakPo` still show you related `cake` image for the merged file, I recommend to use the following format: original_name.mergedforxxx.chi.  For example, if your original base pattern has a name "aaa_001.chi", your azimuthal
integration files would have a name "aaa_001.from100to110.chi, etc.  Then, for the output_filename for the script above: aaa_001.mergedfor111line.chi.