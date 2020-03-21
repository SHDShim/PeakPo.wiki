The `PeakFit` tab consists of three sub tabs: `Sections`, `Peaks`, and `Config`.

## Setup a fit section

It is challenging and slow to fit the entire angular range of a diffraction pattern in once.  Therefore, `PeakPo` has `Sections` where you define an angular range for conducting peak fitting.  It is normally good idea to include 1-5 lines in a section.  It is also important to make sure that peaks are sufficiently away from the edges of the section. The pattern below shows a good example.

To select a section, activate `zoom` mode by clicking the magnifying lens shape icon in `matplotlib` toolbar.  Then you can draw a red dashed rectangle for a fit section.

[[https://github.com/SHDShim/peakpo-v7/blob/master/screenshots_for_wiki/PeakFit1.png]]

Once you are happy with the section setup, you can go to the `Peaks` tab in `PeakFit` and then click the `Set` button.  Now you can see the excel table shaped area becomes pink, ready for peak position inputs.

## Import starting peak positions from JCPDS Tweak

The next step is to input starting values for peak position.  You may manually provide such values by clicking the positions in the graph after clicking the `From mouse` button.  If you do right click then you can remove previously selected positions.  When you left click you will see dashed vertical line showing up in the graph.  At the same time you will find a line added to the pink excel table area with hkl = 000.  

[[https://github.com/SHDShim/peakpo-v7/blob/master/screenshots_for_wiki/PeakFit2.png]]

Note that if your `zoom` button in the matplotlib toolbar is at `pressed` state (darkened), then the manual mouse input would not work.  In this case, you first have to click the `zoom` icon button first to release the state to mouse input.

However, the real strength of `PeakPo` is to be able to use the tweak information for the starting values of peak fitting.  If you click the `From jlist` button, you will see many vertical dashed lines showing up and also many lines of information showing up in the pink area.

[[https://github.com/SHDShim/peakpo-v7/blob/master/screenshots_for_wiki/PeakFit3.png]]

You may find that Miller indices and phase names are successfully populated in the fit starting value table.  However, as shown below, some JCPDS predicted lines do not exist with sufficient intensity in your diffraction pattern, likely because they are weak lines.  In this case, you can delete those lines by moving your mouse cursor near to those peaks and do right click.

[[https://github.com/SHDShim/peakpo-v7/blob/master/screenshots_for_wiki/PeakFit4.png]]

## Configure starting values and conditions for fitting

Potential problem you can run into for the situation like above figure, is that the weak line at 10.75 degree would be very difficult to fit for `PeakPo` because numerical side of the code would just to try decrease residue wherever they exist.  To prevent such cases, the `Config` tab in the `PeakFit` tab provide some control for the peak fitting process.

`Center range` defines angular range where peak position should exist from the starting value.  If you have done very nice tweak, a smaller value for this would give you tight control.  In general, 0.3 degree works fine.

`Initial FWHM` defines initial values for peak widths.  

`Max FWHM` defines maximum value of peak widths.  This prevent a situation where peak fitting function tries to fit broad left over features after background subtraction.  

In the `Config` tab, you can also control order of polynomial background function.  Note that this background is different from the background you define in the `Bkgn` tab.  This function is normally to remove small background residues after subtracting background from the `Bkgn` function.  

Another important feature in the `Config` tab is the `Vary` checkboxes.  Each check box is assigned to a peak parameter, such as amplitude, center, FWHM, or n_L.  You can fix some parameters during peak fitting if necessary.  For unstable peak fitting, this provides very powerful handle on the problem.

[[https://github.com/SHDShim/peakpo-v7/blob/master/screenshots_for_wiki/PeakFit5.png]]

## Conduct fitting and save the results

Now you are ready to perform numerical part of the peak fitting.  You just have to go back to the `Peaks` tab and click the `Fit` button.

[[https://github.com/SHDShim/peakpo-v7/blob/master/screenshots_for_wiki/PeakFit6.png]]

After sometime (typically a few second), you will see red curves appearing on top of white curves.  The red curve is the calculated diffraction pattern after peak fitting.  Now your pink area table shows the fit result.

If you are not happy with the fitting, you can click the `Fit` button once more.  If that does not fix  your problem, then you may want to reconfigure the fitting setup (meaning that you go back a few steps back).

Once you are happy with the result, then click the `Save` button.  Once you click the `Save` button, the pink area turns white and the table becomes empty.  Now the fit information is moved and saved to the `Sections` tab.  You can click the `Sections` tab and check the last row.  That row should have your latest peak fitting result.  

Now, if you click the disk-shaped `Save` icon in the `PeakPo` toolbar, the table area becomes white, which means the information is now saved in the `dpp` file.  

[[https://github.com/SHDShim/peakpo-v7/blob/master/screenshots_for_wiki/PeakFit7.png]]

## Some tips

It is normally good idea to check Cake when you conduct peak fitting.  You can check if some features in 1D pattern is indeed diffraction rings or diffraction dots in the cake pattern.

If you find that some features are not from diffraction, you must mask the feature for more accurate peak fitting.  `PeakPo` provides some level of masking (see azimuthal integration).  Or you can use `Dioptas` to do masking. In that case, don't forget to reintegrate to a `chi` file and read the new `chi` file in `PeakPo`.

