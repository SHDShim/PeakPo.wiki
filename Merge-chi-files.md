## Azimuthal integration

For spotty diffraction patterns, it is useful to integrate diffraction image for azimuthal ranges where spots are more clear.  For weak peaks, if you integrate over the entire azimuthal range, these weak diffraction lines cannot be clearly resolved in 1D diffraction pattern.

## Azimuthal integration

In `PeakPo`:

1. Open `cake` image.

2. Conduct azimuthal integration and generate `chi` files using the `Write CHI from current azimuthal range` push button.  You repeat this for different azimuthal ranges where peak of interest is clearly observed.

## Merge chi files

At this moment, you will have a number of `chi` files.  The next step is to add them to a single `chi` file.  This cannot be done in `PeakPo`.  But I provide a script to do this in the `script` folder of the `PeakPo` package.

1. Copy all the `chi` file to the `PeakPo/scripts/chi` folder.

2. Run:

   ```
   $ python merge_chis.py -i ./chi -o output_filename.chi
   ``` 

__(Tip)__ In order for `PeakPo` still show you related `cake` image for the merged file, I recommend to use the following format: original_name.mergedforxxx.chi.  For example, if your original base pattern has a name "aaa_001.chi", your azimuthal
integration files would have a name "aaa_001.from100to110.chi, etc.  Then, for the output_filename for the script above: aaa_001.mergedfor111line.chi.