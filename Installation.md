The best way to run `PeakPo` is to install `Python` and run with it. We also provide executables (see [install without Python](https://github.com/SHDShim/PeakPo/wiki/PeakPo-executables)), but they could be slower.

## Install Python

We recommend to install [Anaconda distribution of Python](https://www.continuum.io/downloads), which is free for academic use. Download Python version 3.6 for your OS.

## Download PeakPo - the latest version (less stable but with more features)

1. Make a folder to install `PeakPo`, such as `peakpo-[version_number]`.

2. Open a terminal and navigate to the folder.

3. In the terminal window, copy, paste, and hit the `return` key for the line below.

    ```
    git clone https://github.com/SHDShim/PeakPo .
    ```

    (Note) Don't forget the period at the end of the line above.

## Download PeakPo - a stable version

1. Download zipped file from the [github releases](https://github.com/SHDShim/peakpo/releases).  Choose the latest stable version from the website.  

2.  Under a folder you want to install `PeakPo`, unzip the downloaded file.

## Create a conda environment for PeakPo

__(Note)__ If you previously installed `PeakPo`, you may already have this setup and therefore you may skip.

`Conda` in Anaconda distribution provides you with virtual environment functionality: [see here for detail](https://conda.io/docs/using/envs.html).  We will make a virtual environment for `PeakPo`.  This example is for `Python` 3.6. 

Open `Terminal.app` (for Mac) or `Anaconda Prompt` (for Windows).

1. Create a `conda` environment for `PeakPo` named `py36pkpo`:

    ```
    conda create --name py36pkpo python=3.6 anaconda
    ```

2. Switch to the environment:

    For Windows:

    ```
    activate py36pkpo
    ```

    For Linux and Mac:

    ```
    source activate py36pkpo
    ```

## Install packages in the `py36pkpo` environment

1. Install the `anaconda` meta-package.  

    ```
    conda install anaconda
    ```

    __(Warning)__ Versions between 7.7.10 and 7.7.19, `PeakPo` works only with matplotlib version = 2.1 and pyqt5.  In this case you should do: `conda install matplotlib=2.1`

    __(Warning)__ Versions above 7.7.20 work only with matplotlib version 2.2.x


2. Add `conda-forge` channel.

    ```
    conda config --add channels conda-forge 
    conda config --add channels matsci
    ```

3. Run the following line.

    ```
    pip install pytheos periodictable qdarkstyle pyfai==0.15.0 pyopencl --user
    ```


4. Run the following line.

    ```
    conda install lmfit uncertainties dill pymatgen
    ```

You are ready to run `PeakPo`.

## Some tips for problems

A few useful commands for customization.

1. To see what is installed in your conda environment.
    ```
    conda list
    ```

2. To see what is installed through pip.
    ```
    pip freeze
    ```

3. To install specific version for pip.
    ```
    pip install your_package==0.10.10 --user
    ```

4. To install specific version for conda.
    ```
    conda install your_package=0.10.10
    ```

## Problems and fixes

(2019/02/15) It appears that some MacOS 10.14 has issues that creates the following error.  This error seems to cause crash for the resize and change colors etc.  This website (https://github.com/sqweek/dialog/issues/24) basically said this is Apple's side, so we just have to wait.

```
objc[47008]: Class FIFinderSyncExtensionHost is implemented in both /System/Library/PrivateFrameworks/FinderKit.framework/Versions/A/FinderKit (0x7fff9f905210) and /System/Library/PrivateFrameworks/FileProvider.framework/OverrideBundles/FinderSyncCollaborationFileProviderOverride.bundle/Contents/MacOS/FinderSyncCollaborationFileProviderOverride (0x12db19dc8). One of the two will be used. Which one is undefined.
```

(2019/02/15) We noticed segfault 11 error for three MacOS machines with different OS versions so far when the main window is resized.  I have a customized version to get around this problem.  It could be related to recent updates as other old installations are fine.

Here is a simple fix.  Basically we want the window size fixed.  Go and open ./peakpo/view/qtd.py.  Make the following change in line 18.

```
#MainWindow.resize(QtCore.QSize(sizeObject.width()-50, sizeObject.height()-50)) #931, 750
MainWindow.setFixedSize(QtCore.QSize(sizeObject.width()-50, sizeObject.height()-50)) #931, 750
#MainWindow.setMinimumSize(QtCore.QSize(10, 750)) #0, 750
#MainWindow.setMaximumSize(QtCore.QSize(16777215, 16777215))
```


(2019/02/14) Do not upgrade pyfai and Stick with version 0.15.0, if you have old dpp files.  The dpp is version dependent particularly for pyfai.  This is a nasty problem.  I should address this better in the future.  

```
pip install pyfai==0.15.0 --user
```

(2018/03/07) The issue below still not resolved.  

(2017/09/16) Do not use `conda` to install `pyfai`.  I had an error for `conda install -c cprescher pyfai`  