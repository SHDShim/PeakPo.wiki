### 2022/06/13, version 7.7.34:

* From this version, versions of the used python modules will be fixed for a while and emphasize more on executables to avoid version issues involving python modules.

### 2020/03/18, version 7.7.30:

* Major update including unit-cell fitting function with other minor improvements.  

### 2019/08/01, version 7.7.24:

* Fix long-standing Jlist ordering issue.

* Complete compact conda env setups for macos.

### 2018/05/13, version 7.7.20a:

* First version with matplotlib 2.2 support.

* This version will not work with matplotlib 2.1.  Therefore, upgrade of your matplotlib needed.

### 2018/05/13, version 7.7.19:

* Last version with matplotlib 2.1 support.
* Add warning message for bad jcpds files and ignore them.
* Add "save twk jcpds" function.
* Improve output information, adding tweak v0, unit cell parameter information.
* Add checkbox to control the behavior of 1 bar calculation.
* Change default behavior for 1 bar to calculation rather than table viewing.

### 2018/03/16, version 7.7.17: 

* Add load/save for cake gray scale.  The info is saved in *.cakeformat file.
* Output P,T values in the peakfit.xls files.  We recommend *.dpp to be saved before xls save, because P,T in dpp is saved in xls.

### 2018/03/04, version 7.7.16: 

* Add shortcut icons for frequently used functions.  
* Improve icons.  
* Add bookmarking function for diffraction files.
* Add more tabs to distribute functions better.
* Change the step size mechanism for P and T.
* Change Waterfall label style changes and match with table.
* Restore large pressure-temperature values at the top left corner.
* Option to add hkl indices to the cake view.
* Option to add/remove waterfall file name labels.
* Add option to add azimuthal integration directly to waterfall.
* Add step size control for the JCPDS tweaks and UCFit.
* Remove separate tab for information and help.  They are now popups.

### 2017/10/19, version 7.7.10

Last version with `matplotlib 2.0`.  After this version, `PeakPo` will be only compatible with `matplotlib 2.1` or higher.  So make sure you update your `matplotlib`.  