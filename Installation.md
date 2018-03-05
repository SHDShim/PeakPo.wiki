Although I provide executables (see [install without Python](https://github.com/SHDShim/PeakPo/wiki/PeakPo-executables)), the best way to run `PeakPo` is to install `Python` and run with it. We have tested `PeakPo` in both Windows and Mac OS X. We did not test for Linux, but it should be fine.

## Install Python

We recommend to install [Anaconda distribution of Python](https://www.continuum.io/downloads), which is free for academic use. Please download Python version 3.5 or higher for your OS.  Installation should be straightforward with their graphical installer.

## Download the latest version (less stable but with more features)

1. Make a folder to install `PeakPo`, such as `peakpo-7.7.16`.

2. Open a terminal and navigate to the folder.

3. In the terminal window, copy, paste, and hit the `return` key for the line below.

    ```
    git clone https://github.com/SHDShim/PeakPo .
    ```

(Note) Don't forget the period at the end of the line above.

## Download a stable version

1. Download zipped file from the [github releases](https://github.com/SHDShim/peakpo/releases).  Choose the latest stable version from the website.  

2.  Under a folder you want to install `PeakPo`, unzip the downloaded file.

## Create a conda environment for PeakPo

__(Note)__ If you previously installed `PeakPo`, you may already have this setup and therefore you may skip.

`Conda` in Anaconda distribution provides you with virtual environment functionality: [see here for detail](https://conda.io/docs/using/envs.html).  We will make a virtual environment for `PeakPo`.  This example is for `Python` 3.6.  But you may do the same for `Python` 3.5.

Open `Terminal.app` (for Mac) or `Anaconda Prompt` (for Windows).

1. Create a `conda` environment for `PeakPo` named `py36pkpo`:

    ```
    conda create --name py36pkpo python=3.6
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

3. Install the `anaconda` meta-package.  

    ```
    conda install anaconda
    ```

__(Warning)__ From version 7.7.10, `PeakPo` works only with matplotlib version >= 2.1 and pyqt5.

4. Add `conda-forge` channel.

    ```
    conda config --add channels conda-forge
    ```

5. Install `pytheos`, `periodictable`, and `qdarkstyle`.

    ```
    pip install pytheos, periodictable, qdarkstyle
    ```

6. Install `pyfai`

    ```
    pip install pyfai
    ```

 (2017/09/16 I have an error, when I try 'conda install -c cprescher pyfai'

7. Install `pymatgen`:

    ```
    conda install -c matsci pymatgen
    ```

8. Run the following line.

    ```
    conda install lmfit, uncertainties, dill, pyopencl
    ```
You are ready to run `PeakPo`.