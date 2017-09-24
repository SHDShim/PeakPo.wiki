## What do you need

The minimum requirement for `PeakPo` is 1D diffraction patterns in the `chi` format.  In order to use full functionality of `PeakPo`, you need the following: 

- __`chi` files__  For example, `chi` files integrated from `DIOPTAS`.

- __`tif` or `mar345` files__  Diffraction images files.  Basically the raw data files.

- __`poni` file__  This is the calibration file you make in `DIOPTAS`.  

- __`jcpds` files__ Diffraction peak position files.  Some files are provided in my [JCODS GitHub repo](https://github.com/SHDShim/JCPDS).

## Where to save data files

The best practice for `PeakPo` is to copy the `chi`, `tif`, and `poni` files of your dataset all in the same data folder.  This data folder can be located anywhere in your hard drive.  You do not have to have the data folder under the `PeakPo-V7` folder.  In fact, I strongly recommend not to save any data files there because you do not want to mix the `PeakPo` files with your data files.  Note that you will overwrite files in the `PeakPo-V7` folder when you update `PeakPo`.

For the `jcpds` files, I recommend to have them in a folder separate from data files.  

## What does it plot

[[https://github.com/SHDShim/peakpo-v7/blob/master/screenshots_for_wiki/Waterfall.png]]

`PeakPo` has the following components for plotting.

- __Base pattern__ is a 1D diffraction file in the `chi` format.  This is the minimum required component to run `PeakPo`.  It is shown in the bottom half of the `PeakPo` window image above.

- __Cake__ is a processed 2D diffraction image.  `PeakPo` reads the `tif` file (associated with your base pattern) and the `poni` file to make cake images and plot them directly above the associated base pattern. 

- __Waterfall patterns__ are diffraction files you want to compare with the base pattern.  These patterns are stacked above the base pattern in `PeakPo`. It is shown at the bottom half of the `PeakPo` window together with your base pattern.

- __Jlist__ is a list of the `JCPDS` files which have information on the peak positions and intensities together with the Miller indices of different materials.  `JCPDS` also contains information on equation of state and therefore allow `PeakPo` to calculate changes in the lattice constants at different pressures and temperatures.  `Peakpo` enables you to tweak the peak positions by changing the axial ratios of the candidate phases.  This is particularly important for lower symmetry phases with strong sensitivity of the axial ratios to pressure and temperature.  It is shown in both bottom and top half of the plot.

- __Ucfit__ is also shown as vertical bars as `JCPDS`.  The relative peak positions of `JCPDS` can be changed by tweaking the axial ratios. The reason axial ratios are tweaked instead of the individual unit-cell axes is because the unit-cell volume is constrained by the equation of state.  However, this restriction can be inconvenient in some cases.  `Ucfit` allows you to control directly the axial lengths, instead of their ratios.  However, keep in mind that the unit-cell volume can be no longer correct for the equation of state and the pressure-temperature conditions.  Otherwise, the way `Ucfit` behaves is the same as `JCPDS`.  

- __Background__ is the internally fitted results to subtract large backgrounds in some diffraction patterns.  Although the background subtraction is convenient and powerful, you should be very careful not to overfit or underfit the background, which can lead to mis-interpretation of peak positions and peak existence. If you choose raw diffraction pattern plotting (unchecking the `Bg sub` checkbox in the `Main` tab), `PeakPo` shows fitted background for your inspection.

- __Peak fitting__ allows you to conduct least-square fitting of the diffraction peaks.  It can take advantage of `jlist` for finding initial values for peak positions and assigning the Miller indices.