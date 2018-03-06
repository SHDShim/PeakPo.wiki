[[https://github.com/SHDShim/peakpo-v7/blob/master/screenshots_for_wiki/Ucfit.png]]

While the `tweak` is convenient, it is not always helpful to have the fixed volume constraints in the unit-cell fitting.  For this, I provide direct control on the unit-cell parameters individually in the `Ucfit` tab.

1. Select a phase in the `jcpds` list by highlighting a phase name and click the `Ucfit` pushbutton.  This will send the phase to the `Ucfit` tab.

2. Go to the `Ucfit` tab and find the phase you just sent in the list.  In the excel style table, you will see all the unit-cell parameters individually in the double spin boxes.  You can individually control the parameters.  Note that this process is unconstrained to the EOS.

3. I recommend you to uncheck the `jcpds by int` box in the `Main` tab.  You will see the vertical bars for the phase in Ucfit plotted from the bottom to the top of the diffraction pattern view.  This will help you to compare well with diffraction pattern and cake image.

It also provides a quick change for the step size.

<img src="https://github.com/SHDShim/PeakPo/blob/master/screenshots_for_wiki/Ucfit_stepsize.png" width=400>