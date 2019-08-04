### I cannot open `dpp` files (which are from synchrotron beamline or were saved while ago).

This is related to the incompatibility between different versions for `dill` and `pyfai` which are key modules for saving/loading information in `dpp` files.  To avoid problem, one may create different `conda` environments with different versions of `dill` and `pyfai` and switch between them in case you find incompatibility.  You can find such setup files in the `./environments` directory in `*.yml` files.  Please use them for making new environments with different combinations of `pyfai` and `dill`.  The `pkpo2017` environment works `dpp` files saved up to 2017 for example.

I currently provide those environment files only for macOS.  I have a plan to add more environment files for linux and windows in near future.  At the moment, you can follow instructions in `expert installation` section of this wiki for creating different `conda` environments.


### PeakPo does not remember the changes in background ROI in the process tab when I open a new base pattern.  Can I fix this?

`PeakPo` works faster because it saves temporary files and use it if you have the `Use for background subtraction` checkbox in the `Temporary files` box in the `Process` tab checked.

You want to uncheck the box if you want to change your background.  Once you go through entire dataset without the box checked, you can check the box back.

A simpler way is to delete the `temporary_pkpo` folder in your data folder.


### How to save/print the plots?

If you click the floppy diskettes icon, it will ask you various file formats which you can save the plot to.  I recommend to save plots in pdf.  If so, you can open the file in illustrator and edit it if necessary.  If you need white background, you make uncheck the `Night view` checkbox.  You will have white background.

Before such output, you may change the window size until you achieve the best result.  You can also tweak the plot by clicking the equalizer icon.  There you can find sliders to control margins and spacings.

The graph with arrow icon allows you to tweak the axis individually.