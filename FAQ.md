### I cannot open `dpp` files (which are from synchrotron beamline or were saved a while ago).

This is due to incompatibility between different versions of `dill` and `pyfai`, which are key modules for saving/loading information in `dpp` files.

**If you use the downloaded/installed PeakPo from Google Drive:** Please contact me at [shdshim@gmail.com](mailto:shdshim@gmail.com). I can compile the right version of PeakPo for you.

**If you are familiar with Python and Anaconda:** To mitigate the problem, I recommend creating different `conda` environments with different versions of `dill` and `pyfai` and switching between them in case you find incompatibility. Please use them to create new environments with different combinations of `pyfai` and `dill`. The instructions for this are available in the `Installation` page of this Wiki.

---

### PeakPo does not remember the changes in the background ROI in the process tab when I open a new base pattern. Can I fix this?

`PeakPo` works faster by saving temporary files and using them if you have the **Use for background subtraction** checkbox in the **Temporary files** box in the **Process** tab checked.

If you want to change your background, you should uncheck this box. Once you go through the entire dataset without the box checked, you can check the box back.

---

### How to save/print the plots?

If you click the floppy disk icon in the `matplotlib` toolbar, it will prompt you to choose from various file formats to save the plot. I recommend saving plots in `pdf`. This format allows you to open the file in Illustrator and make edits if necessary. If you need a white background, uncheck the **Night view** checkbox. This will give you a white background.

Before saving the output, you can adjust the window size to achieve the best result. You can also tweak the plot by clicking the equalizer icon, where you'll find sliders to control margins and spacings.

The graph with the arrow icon in the `matplotlib` toolbar allows you to tweak the axes individually.
