The best way to run `PeakPo` is to install `Python` and run with it. We also provide executables (see [install without Python](https://github.com/SHDShim/PeakPo/wiki/PeakPo-executables)), but they could be slower.

## Install Python

We recommend to install [Anaconda distribution of Python](https://www.continuum.io/downloads), which is free for academic use. Download Python version 3.6 for your OS.

## Download PeakPo - the latest version (less stable but with more features)

1. Make a folder to install `PeakPo`, such as `peakpo-7.7.16`.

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

    __(Warning)__ From version 7.7.10, `PeakPo` works only with matplotlib version >= 2.1 and pyqt5.
    __(Warning)__ 2018/03/07, `PeakPo` has issues with matplotlib version >= 2.2.  Stay with matplotlib 2.1.x.  To make sure you can do the following.

    ```
    conda install matplotlib=2.1
    ```

2. Add `conda-forge` channel.

    ```
    conda config --add channels conda-forge 
    conda config --add channels matsci
    ```

3. Install `pytheos`, `periodictable`, `qdarkstyle`, and `pyfai`.

    ```
    pip install pytheos periodictable qdarkstyle pyfai
    ```
    (2017/09/16) Do not use `conda` to install `pyfai`.  I had an error for `conda install -c cprescher pyfai`  
    (2018/03/07) The issue above still not resolved.

4. Run the following line.

    ```
    conda install lmfit uncertainties dill pyopencl pymatgen
    ```

You are ready to run `PeakPo`.