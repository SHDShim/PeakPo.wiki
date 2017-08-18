## Background parameters

The parameters used for background subtraction can be found in the `Process` tab.  It is convenient feature but also you need to be careful in using this function.  This is the reason why default setting for the `Bg sub` checkbox in the `Plot control` box in the `Main` tab is uncheck.  

When the `Bg sub` checkbox is not checked, you will find a raw base pattern plotted together with a dashed line, which is the background fitting results by the `PeakPo`.  You may be very careful if the background does not take away any intensities from diffraction peaks and if the background introduces any artifacts in the subtracted pattern.  Some strange background fitting behavior is quite common mostly at the minimum and maximum x values.  Therefore, when you begin a new experiment, I strongly recommend you to play with the background parameters in the `Process` tab.  The most important parameters to change to find optimal values for your diffraction pattern are `ROI Min` and `ROI max`.

Once you find satisfactory results you can perhaps user the same background fitting parameters for the rest of your experiments as long as the background and the two theta range remain similar.

