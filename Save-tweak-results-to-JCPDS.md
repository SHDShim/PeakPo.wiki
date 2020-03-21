Sometimes you have a new phase in your diffraction pattern.  Then EOS and crystal structure parameters are not well known and you want to determine these using `PeakPo`.  

`PeakPo` provides tweaks for EOS parameters (K0, K0p, and alpha) and unit-cell parameters (V0, b/a, and c/a).  Sometimes you want to make a new JCPDS based on the tweak result.  This function is available from version 7.7.19.

1. Highlight the name of JCPDS you want to create a new JCPDS for based on tweak parameters.

2. Click the `Save as JCPDS` pushbutton just above the JCPDS table.

3. It will ask if you want to save in a default name.  Just to distinguish from the original JCPDS, the new suggested file name will have "-twk" attached to the name.  This is recommended because you want to make sure that some have been changed from the original.  Note that if you read this new tweaked JCPDS file, you will find that tweak is already applied to the unit-cell parameters and all the tweak parameters are set to 1.0 (no tweak).  In other words, all the original information is lost.

In order to distinguish tweaked JCPDS file, `PeakPo` will add a new comment to the `*-twk.jcpds` files, showing the original JCPDS file name and the diffraction pattern file number where the tweak was made.  So at least you can trace the origin of the tweak.  

Note that you can also see the contents of the JCPDS files by clicking `Show` button in the `JCPDS2` tab.