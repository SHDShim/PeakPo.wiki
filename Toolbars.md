## Toolbar for the Plot

<img src="https://www.dropbox.com/scl/fi/33mhnfo4pd4ywg67l9ndu/Icons.png?rlkey=qv14kex1rod3upncf2hpolbhv&raw=1" width=800>

`PeakPo` uses the `matplotlib` package to generate plots. Although `matplotlib` can be slow, it produces high-quality, publication-ready plots.

`PeakPo` provides basic plot controls through several functions available in the toolbar, which are based on the features of `matplotlib`. You can find detailed information on the navigator toolbar supported by the icons above on [this website](https://matplotlib.org/users/navigation_toolbar.html?highlight=navigator).

The toolbar also displays readings for the current cursor position, including the two-theta angle, intensity, and d-spacing.

The `Pan` and `Zoom` icons allow you to adjust the behavior of the mouse. If either of these modes is active (indicated by a blue icon), you will not be able to read the position. To exit these modes, simply click the icon again.

Additionally, if you hold the `y` key while drawing a zoom box in `Zoom` mode, the x-axis range will remain fixed while only the y-axis is adjusted.

## Toolbar for Frequently Used Functions

<img src="https://www.dropbox.com/scl/fi/98gbxo6cy86io42nj9tv4/toolbar.png?rlkey=jwrto5zn41b08hiy0wflxl6u0&raw=1" width=800>

`PeakPo` includes its own toolbar for frequently used functions. From left to right, the icons represent the following actions:
- "Zoom out"
- "Save session"
- "Open previous file"
- "Add current pattern to waterfall list"
- "Open next file"
- "Increase pressure"
- "Decrease pressure"
- "Increase temperature"
- "Set temperature to 300 K"
- "Decrease temperature"

The step sizes for file navigation, pressure changes, and temperature adjustments are all taken directly from the step size spin boxes in the main tab.

## Plot Control Box

<img src="https://www.dropbox.com/scl/fi/t4skzw6w50xizojiffygd/PlotControl.png?rlkey=9k21ln7e48340p0sigr0yqvin&raw=1" width=800>

In the `Main` tab, `PeakPo` provides the `Plot Control` box with several checkboxes that offer shortcuts to control the plot:

- If the **Cake** and **Waterfall** checkboxes are selected, `PeakPo` will plot those components, assuming the setup for the cake image and waterfall patterns has been done in the **Cake** and **Waterfall** tabs, respectively.

- **Cake labels** display marker labels for the azimuthal integrations (refer to the section on azimuthal integration for details).  
- **Waterfall labels** show the file name labels for the 1D patterns in the waterfall list.

- The **Vert. cursor** option changes the cursor to a red-dashed vertical line that extends from the bottom of the base pattern plot to the top of the cake image plot. This facilitates comparison between the cake image and the 1D diffraction patterns. Note that the cursor movement may be slower if you are using a low-performance computer.

- If the **jcpds in ptn** and **jcpds in cake** checkboxes are selected, colored vertical bars for `JCPDS` will be plotted in the base pattern and cake views, respectively. However, the setup for `JCPDS` should be done in the **JCPDS** tab before `PeakPo` can display these.

- The **jcpds by int.** checkbox determines whether intensity information from `JCPDS` files is plotted. If unchecked, vertical bars will be plotted at diffraction peak positions. When unchecked, `GSAS`-style peak position bars will appear.

- You can display the Miller indices using the **hkl in ptn** and **hkl in cake** checkboxes.

- If **Auto Y scale** is checked, the y-axis of the diffraction pattern plot will automatically adjust to the maximum intensity when you trigger a plot change.

- The **Bg sub** checkbox, when selected, shows the background-subtracted diffraction patterns. If unchecked, the raw diffraction pattern with the calculated background will be shown.

- If **Vert. cursor** is checked, the mouse cursor will change to a red dashed vertical line, which extends from the 1D diffraction pattern to the 2D cake image. This allows for a direct comparison between the 1D and 2D features.
