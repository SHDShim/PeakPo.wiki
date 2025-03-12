<img src="https://www.dropbox.com/scl/fi/jaqfzlwpizr37zmyl0wvh/Jlist_tweak.png?rlkey=qhg5m4p2cfzss63zmiu8a47kw&raw=1" width=800>

## Make a jlist

`PeakPo` enables you to identify phases at different pressures and temperatures.  Key information to provide as a user is `JCPDS` files.  `PeakPo` collects user input of `JCPDS` files and make a `jlist`.  `JCPDS` files can be added to the `jlist` by pressing the `+` button in the `Selected` box of the `JCPDS` tab.  

<img src="https://www.dropbox.com/scl/fi/yjmgnvjo3dwmqumj6rnk7/Jlist_tweak_menu.png?rlkey=mufaphazbvedt5bnouo6bj5vr&raw=1" width=500>

## Control a jlist

The `Selected` box of the `JCPDS` tab provides other functions to make changes for the `jlist`, such as removing a jcpds and moving a JCPDS file up/down in the list.  For these operations, highlight a JCPDS file first.

In the excel style table, `PeakPo` provides some options for changes.  You can show/unshow a `jcpds` using the checkboxes.  The color of the `jcpds` bars can be selected.  The table also provides users with a group of spin boxes to tweak parameters for the equation of state and the unit cell.  

## Move a jcpds to ucfit

The `Ucfit` push button in the `Selected` box of the `JCPDS` tab moves the highlighted `JCPDS` to the `ucfit` tab.  About how to use `Ucfit`, please refer to the separate instruction provided in this Wiki.

## Load/Save jlist

The `List` box in the `JCPDS` tab provides some useful functions to load/save `jlist`.

The `New` push button initiates the input of a `jlist`.

The `Import` push button allows you to import `jlist` from a `dpp` file saved for different `chi` file.  For example, if you run an experiment for the same sample, the candidate phase may not differ much between different `chi` files.  In this case, instead of keep making new `jlist` when you navigate through the dataset, you can import `jlist` from a `dpp` file you already made.

The `Save` push button allows you to save `jlist`, so that you can make it available for other data analysis.

The `Save XLS` push button enables you to save the JCPDS files in an excel file.