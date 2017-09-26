`PeakPo` is programmed with Python 3.x. 

Although I provide executables (see [install without Python](https://github.com/SHDShim/PeakPo/wiki/PeakPo-executables)), the best way to run `PeakPo` is to install `Python` and run with it. We have tested `PeakPo` in both Windows and Mac OS X. We did not test for Linux, but it should be fine.

## Install Python

We recommend to install [Anaconda distribution of Python](https://www.continuum.io/downloads), which is free for academic use. Please download Python version 3.x for your OS.  Installation should be straightforward with their graphical installer.

## Download the latest version (less stable but with more features)

1. Open a terminal and navigate to the folder where you want to install `PeakPo`.

2. Run the following command in the folder:

    ```
    $ git clone https://github.com/SHDShim/PeakPo
    ```
One downside of this is that it will create `PeakPo` folder and install other things.  If you want to install just contents without creating a new `PeakPo` folder:

    ```
    $ git clone https://github.com/SHDShim/PeakPo .
    ```

Or if you want to create a new folder with particular name and install there.  For example, if you want to organize different versions of peakpo in your hard drive:

    ```
    $ cd /Python/Peakpo
    ```

Then,

    ```
    $ git clone https://github.com/SHDShim/PeakPo version_7_7_3
    ```


## Download a stable version

1. Download zipped file from the [github releases](https://github.com/SHDShim/peakpo/releases).  Choose the latest stable version from the website.  

2. Make a folder for python stuff under your home folder, such as `~/Python` (Mac and Linux).  For Windows, `C:\Users\[Your_User_Name]\Python`.

3.  Under the `~/Python` folder, unzip the downloaded file.  It will create a folder named `~/Python/PeakPo-Master`.  This name is rather long, so rename it to `~/Python/PeakPo`.  Do not change the directory structure below `~/Python/PeakPo`.  Of course, you may copy the `PeakPo` folder to somewhere else.  For this instruction I assume that `PeakPo` is installed in `~/Python/PeakPo`.

4. Under the `PeakPo` folder, you should be able to see a few folders and one of them is `PeakPo`.

## Create a conda environment for PeakPo

__(Note)__ If you previously installed `PeakPo`, you may already have this setup and therefore you may skip.

`Conda` in Anaconda distribution provides you with virtual environment functionality: [see here for detail](https://conda.io/docs/using/envs.html).  We will make a virtual environment for `PeakPo`.  This example is for `Python` 3.6.  But you may do the same for `Python` 3.5.

Open `Terminal.app` (for Mac) or `Anaconda Prompt` (for Windows).

1. Create a `conda` environment for `PeakPo` named `py36pkpo`:

    ```
    $ conda create --name py36pkpo python=3.6
    ```

2. Switch to the environment:

    For Windows:

    ```
    $ activate py36pkpo
    ```

    For Linux and Mac:

    ```
    $ source activate py36pkpo
    ```

3. Install the `anaconda` meta-package.  

    ```
    $ conda install anaconda
    ```

4. Install `pytheos`, `periodictable`, and `qdarkstyle`.  For example:

    ```
    $ pip install pytheos
    ```

5. Install `pymatgen`:

    ```
    $ conda install -c matsci pymatgen
    ```

6. Install `pyfai` (2017/09/16 I have an error if I do the following):

    ```
    $ conda install -c cprescher pyfai
    ```

   Instead:
  
    ```
    $ pip install pyfai
    ```

7. Install some packages from `conda-forge`, such as `uncertainties` and `lmfit`.  For example:

    ```
    $ conda install -c conda-forge lmfit
    ```

8. Also, install `dill` and `pyopencl`:

    ```
    $ conda install dill
    ```
You are ready to run `PeakPo`.