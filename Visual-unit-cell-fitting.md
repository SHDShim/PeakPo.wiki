When you have a multi-phase sample, the peak overlaps become a serious problem in phase identification.  In fact, accurate assignments of different peaks are very important for the successful unit-cell refinements and Rietveld refinement.  

`PeakPo` provides visual tool to conduct unit-cell fitting for multiples of phases simultaneously.  You can use this tool before you conduct unit-cell refinement and Rietveld refinements.  `PeakPo` provides two tools to conduct visual unit-cell fitting.

## Tweak in JCPDS

[[https://github.com/SHDShim/peakpo-v7/blob/master/screenshots_for_wiki/Jlist_tweak.png]]

In the `JCPDS` tab, the excel style table allows you to change the b/a and c/a ratios, as well as other parameters.  By adjusting these two values, you can improve the match between the predicted peak positions from JCPDS and the observed positions.  You may also tweak V0, which will move all the peaks to the same direction.

In a `tweak` fitting, the volume is always fixed to the value predicted from EOS at the pressure and temperature conditions you have.  So you can think of this as a constrained visual unit-cell fitting.

A useful tool `PeakPo` provides is the jcpds bars.  You can control the height and position of the jcpds bars in the `jcpds` tab.  `PeakPo` provides further control of the `jcpds` bars in the `Main` tab.  If you check the `jcpds by int` box, you will see bar heights proportional to their expected intensities.  If you uncheck the box, `PeakPo` will show `GSAS` style tick marks for the positions.  For this view, you can slide the tick marks up and down using the horizontal sliders in the `jcpds` tab.  By adjusting the position and height, you can move the tick marks for your phase in unit-cell fitting near the observed diffraction pattern.


## Move a jcpds to ucfit

[[https://github.com/SHDShim/peakpo-v7/blob/master/screenshots_for_wiki/Ucfit.png]]

However, it is not always helpful to have the fixed volume constraints in the unit-cell fitting.  For this, I provide direct control on the unit-cell parameters individually in the `Ucfit` tab.

1. You select a phase in the `jcpds` list by highlighting a phase name and click the `To Ucfit` pushbutton.  This will send the phase to the `Ucfit` tab.

2. Go to the `Ucfit` tab and you will find the phase you just sent in the list.  In the excel style table, you will see all the unit-cell parameters individually in the double spin boxes.  You can individually control the parameters.  Note that this process is unconstrained to the EOS.

3. I recommend you to uncheck the `jcpds by int` box in the `Main` tab.  You will see the vertical bars for the phase in Ucfit plotted from the bottom to the top of the diffraction pattern view.  This will help you to compare well with diffraction pattern and cake image.

## Convert Ucfit result to JCPDS

[[https://github.com/SHDShim/peakpo-v7/blob/master/screenshots_for_wiki/Output_for_conversion.png]]

Often you want to convert the Ucfit result, unconstrained direct fit for individual unit cell parameters, to JCPDS, constrained fit for axial ratios.  

1. Go to the `JCPDS` tab and highlight the phase you want to make conversion to.  Press the `To output` button.

2. Go to the `Ucfit` tab and highlight the phase you want to make conversion from.  Press the `To output` button.

3. Go to the `Output` tab.  You will find both JCPDS and Ucfit phases you just sent.  For conversion, you need to find the axial ratio information in the Ucfit output window.  You also need the axial ratio information in the JCPDS output window.  There are two different axial ratios.  You need to choose b0/a0 and c0/a0, instead of b/a and c/a.

4. To get tweak factors for these two axial ratios, you need to calculate (b/a)_from_Ucfit / (b0/a0).  You do the same for c/a.  Then you can type these numbers directly in the tweak boxes in the `JCPDS` tab.

5. In order to completely reproduce the Ucfit result in the JCPDS tweak, you also need to match the V in the JCPDS box and the V in the Ucfit box.  This can be achieved by tweaking V0 in the `JCPDS` tab, for example.