[[https://github.com/SHDShim/peakpo-v7/blob/master/screenshots_for_wiki/Jlist_tweak.png]]


## Make a jlist

`PeakPo` enables you to identify phases at different pressures and temperatures.  Key information to provide as a user is `JCPDS` files.  `PeakPo` collects user input of `JCPDS` files and make a `jlist`.  `JCPDS` files can be added to the `jlist` by pressing the `Add jcpds` button in the `Selected` box of the `JCPDS` tab.  

## Control a jlist

The `Selected` box of the `JCPDS` tab provides other functions to make changes for the `jlist`.  For the `Remove jcpds`, `Up jcpds`, and `Down jcpds`, you first have to highlight a jcpds to make a change.

In the excel style table, `PeakPo` provides some options for changes.  You can show/unshow a `jcpds` by checking the checkboxes.  The color of the `jcpds` bars can be controlled in the table.  The table also provides users with a group of spin boxes to tweak parameters for the equation of state and the unit cell.  

## Move a jcpds to ucfit

The `ucfit` push button in the `Selected` box of the `JCPDS` tab moves the highlighted `JCPDS` to the `ucfit` tab.  About how to use `ucfit`, please refer to the separate instruction provided in this Wiki.

## Change properties for all

The `List` box of the `JCPDS` tab contains functions to control all the `JCPDS` files together. 

The `Min. int. for display` spin box receives input for the minimum intensity peak positions to plot in the base pattern and cake image views.

The `Bar vertical scale` slider let you change the height of the `jcpds` bars in the base pattern plot. 

## Load/Save jlist

The `List` box in the `JCPDS` tab provides some useful functions to load/save `jlist`.

The `New` push button initiates the input of a `jlist`.

The `Import` push button allows you to import `jlist` from a `dpp` file saved for different `chi` file.  For example, if you run an experiment for the same sample, the candidate phase may not differ much between different `chi` files.  In this case, instead of keep making new `jlist` when you navigate through the dataset, you can import `jlist` from a `dpp` file you already made.

The `Save` push button allows you to save `jlist`, so that you can make it available for other data analysis.

The `Export` push button does not have a function yet.

## Control JCPDS vertical bars

Peak positions are shown with vertical bars in `PeakPo`.  There are two options.  If the `jcpds by int` checkbox in the `Main` tab is checked, you will get bars proportional to the intensities expected from the `JCPDS`.  

If you uncheck the `jcpds by in` checkbox, you will get `GSAS` style stacks of vertical tick marks below the diffraction pattern.  

You can change the height and vertical position of the vertical bars using the two horizontal sliders provided in the `jcpds` tab.  For example, if you need direct comparison between peak position and your diffraction pattern for weak peaks, you can uncheck the `jcpds by int` box and move the tick marks vertically to the diffraction pattern.  If you want to present the peak positions but have a lot of overlap between different phases, you may consider using the `GSAS` style tick marks. 