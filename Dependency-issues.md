## Problems and fixes

#### 2019/02/15   
* For version 7.7.20, it appears that some MacOS 10.14 has issues that creates the following error.  This error seems to cause crash for the resize and change colors etc.  This website (https://github.com/sqweek/dialog/issues/24) basically said this is on Apple's side, so we just have to wait.  

* However, if you use the `yml` file provided with the package (see the installation instruction) to make a conda environment for `PeakPo`, you will not have this problem.

```
objc[47008]: Class FIFinderSyncExtensionHost is implemented in both
/System/Library/PrivateFrameworks/FinderKit.framework/Versions/A/FinderKit (0x7fff9f905210) and 
/System/Library/PrivateFrameworks/FileProvider.framework/OverrideBundles/FinderSyncCollaborationFileProviderOverride.bundle/Contents/MacOS/FinderSyncCollaborationFileProviderOverride (0x12db19dc8). 
One of the two will be used. Which one is undefined.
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



## Some useful commands to remember 

A few useful commands for customization.

#### To see a list of modules installed in your conda environment.

```
conda list
```

or

```
pip freeze
```

Note that `conda list` also shows modules installed with `pip`.

#### To install a specific version of a module

```
pip install your_package==0.10.10 --user
```

or

```
conda install your_package=0.10.10
``` 

#### To remove a package

```
conda remove package_name
```

or 

```
pip uninstall package_name
```

#### Create an environment from a `yml` file

```
conda env create -f environment.yml
```

#### Create a `yml` file from current environment for duplicating environment setup

```
conda env export > environment.yml
```

You may edit environment.yml file to change name of the environment and the version restrictions for modules.

#### Force pip install

```
pip install <packagename> --upgrade --no-deps --force-reinstall --user
```

#### Force recompile pip

```
pip install <packagename> --user --force-reinstall --ignore-installed --no-binary :all: 
```