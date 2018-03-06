When you have a multi-phase sample, the peak overlaps become a serious problem in phase identification.  In fact, accurate assignments of different peaks are very important for the successful unit-cell refinements and Rietveld refinement.  

`PeakPo` provides visual tools to conduct unit-cell fitting for multiples of phases simultaneously.  You can use this tool before you conduct unit-cell refinement and Rietveld refinements.  `PeakPo` provides two tools to conduct visual unit-cell fitting.

[[https://github.com/SHDShim/peakpo-v7/blob/master/screenshots_for_wiki/Jlist_tweak.png]]

## Tweak in JCPDS

In the `JCPDS` tab, the excel style table allows you to change the b/a and c/a ratios, as well as other parameters.  By adjusting these two values, you can improve the match between the predicted peak positions from JCPDS and the observed positions.  You may also tweak V0, which will move all the peaks to the same direction.

<img src="https://github.com/SHDShim/PeakPo/blob/master/screenshots_for_wiki/Jlist_tweak_list.png" width=600>

In a `tweak` fitting, the volume is always fixed to the value predicted from EOS at the pressure and temperature conditions you have.  So you can think of this as a constrained visual unit-cell fitting.

A useful tool `PeakPo` provides is the jcpds bars.  You can control the height and position of the jcpds bars in the `jcpds` tab.  `PeakPo` provides further control of the `jcpds` bars in the `Main` tab.  If you check the `jcpds by int` box, you will see bar heights proportional to their expected intensities.  If you uncheck the box, `PeakPo` will show `GSAS` style tick marks for the positions.  For this view, you can slide the tick marks up and down using the horizontal sliders in the `jcpds` tab.  By adjusting the position and height, you can move the tick marks for your phase in unit-cell fitting near the observed diffraction pattern.

<img src="https://github.com/SHDShim/PeakPo/blob/master/screenshots_for_wiki/Jlist_tweak_step.png" width=600>

For quick control of the spin boxes in the excel style table, I provide control for step size change.  The small spin box below the table is the step size.  The little push buttons provide shortcut for frequently used steps.  You should click the `Update step` push button to apply a new step size.