## Problems and fixes

#### 2019/03/11
* I found that the updated versions of `pyFAI` (v 0.17.0), `fabio` (v 0.8.0), `qdarkstyle` (v 2.5.4), `pyqt5` (v 5.9), and `pyopencl` (v. 2018.2.5) are all fine with `PeakPo`, if I install these with `conda` (unsure about `pip`).  

* However, `dill` is a huge problem now.  If you have a lot of `dpp` files saved previously, please stay with dill version `0.2.6`.  For example, if you update your dill to `0.2.8.2`, you won't be able to read old `dpp` files made with `dill 0.2.6`.

* To get around this problem, you can create two environments: one with `dill 0.2.6` and the other with `dill 0.2.8.0` and the switch between these two environments depending on your `dpp` version.  A useful command for this is:

```
conda install dill==0.2.6 # This forces installation of particular version in your conda environment.
```


#### 2019/02/15   
* For version 7.7.20, it appears that some MacOS 10.14 has issues that creates the following error.  This error seems to cause crash for the resize and change colors etc.  This website (https://github.com/sqweek/dialog/issues/24) basically said this is on Apple's side, so we just have to wait.  

* However, if you use the `yml` file provided with the package (see the installation instruction) to make a conda environment for `PeakPo`, you will not have this problem.

```
objc[47008]: Class FIFinderSyncExtensionHost is implemented in both
/System/Library/PrivateFrameworks/FinderKit.framework/Versions/A/FinderKit (0x7fff9f905210) and 
/System/Library/PrivateFrameworks/FileProvider.framework/OverrideBundles/FinderSyncCollaborationFileProviderOverride.bundle/Contents/MacOS/FinderSyncCollaborationFileProviderOverride (0x12db19dc8). 
One of the two will be used. Which one is undefined.
```

* For version 7.7.20 or higher, do not try to fix the problem below.  Just live with it for now.  It is not harmful.  If you update h5py, it will break your environment and PeakPo will not work.

```
/Users/DanShim/anaconda/envs/peakpo7720/lib/python3.6/site-packages/h5py/__init__.py:34: FutureWarning: Conversion of the second argument of issubdtype from `float` to `np.floating` is deprecated. 
In future, it will be treated as `np.float64 == np.dtype(float).type`. from ._conv import register_converters as _register_converters
```

* For version 7.7.20, ignore the warning below.  It is because of Mojave, if you use macOS.  There is nothing we can do for now.  It is not harmful at the moment.

```
WARNING:pyFAI.opencl.common:Unable to import pyOpenCl. Please install it from: http://pypi.python.org/pypi/pyopencl
```

#### 2019/02/14

* For version 7.7.20, we noticed segfault 11 error for three MacOS machines with different OS versions so far when the main window is resized.  I have a customized version to get around this problem.  It could be related to recent updates as other old installations are fine.  

* Here is a simple fix.  Basically we want the window size fixed.  Go and open ./peakpo/view/qtd.py.  Make the following change in line 18.

```
#MainWindow.resize(QtCore.QSize(sizeObject.width()-50, sizeObject.height()-50)) #931, 750
MainWindow.setFixedSize(QtCore.QSize(sizeObject.width()-50, sizeObject.height()-50)) #931, 750
#MainWindow.setMinimumSize(QtCore.QSize(10, 750)) #0, 750
#MainWindow.setMaximumSize(QtCore.QSize(16777215, 16777215))
```


#### 2019/02/14 

* For version 7.7.20, Do not upgrade pyfai and Stick with version 0.15.0, if you have old dpp files.  The dpp is version dependent particularly for pyfai.  This is a nasty problem.  I should address this better in the future.  

```
pip install pyfai==0.15.0 --user
```

#### 2018/05/13

* From version 7.7.20, `PeakPo` can work with matplotlib 2.2.x.  But it won't work with matplotlib 2.1.x (not tested).  To use matplotlib 2.1.x, you need to stay with `PeakPo` 7.7.19 or older.

#### 2018/03/07

* Do not use matplotlib 2.2.0 yet.  It is not fully compatible yet.  Stay with 2.1.x.
* Use matplotlib 2.1.x in order to avoid crash when the tweak and ucfit steps are used.
* Use PyQt5, 5.6.2 in particular.

#### 2017/09/16  

* Do not use `conda` to install `pyfai`.  I had an error for `conda install -c cprescher pyfai`.   