### I cannot open `dpp` files (which are from synchrotron beamline or were saved while ago).

This is because of the incompatibility between different versions of `dill` and `pyfai` which are key modules for saving/loading information in `dpp` files.  

**If you use downloaded/installed PeakPo from google drive:** Please contact me (shdshim@gmail.com).  I can compile a right PeakPo version for you.

**If you are familiar with python and anaconda:** To mitigate the problem, I recommend to create different `conda` environments with different versions of `dill` and `pyfai` and switch between them in case you find incompatibility.  Please use them for making new environments with different combinations of `pyfai` and `dill`.  The instruction is available in the `Installation` page of this Wiki.
  
  
### PeakPo does not remember the changes in background ROI in the process tab when I open a new base pattern.  Can I fix this?

`PeakPo` works faster because it saves temporary files and use it if you have the `Use for background subtraction` checkbox in the `Temporary files` box in the `Process` tab checked.

You want to uncheck the box if you want to change your background.  Once you go through entire dataset without the box checked, you can check the box back.
  
  
### How to save/print the plots?

If you click the floppy diskettes icon in the `matplotlib` toolbar, it will ask you various file formats which you can save the plot to.  I recommend to save plots in `pdf`.  If so, you can open the file in illustrator and edit it if necessary.  If you need white background, you make uncheck the `Night view` checkbox.  You will have a white background.

Before such output, you may change the window size until you achieve the best result.  You can also tweak the plot by clicking the equalizer icon.  There you can find sliders to control margins and spacings.

The graph with arrow icon in the `matplotlib` toolbar allows you to tweak the axis individually.