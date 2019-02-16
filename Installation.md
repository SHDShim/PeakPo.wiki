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

## Create a conda environment for PeakPo using yml file -- Recommended

__(Note)__ If you previously installed `PeakPo`, you may already have this setup and therefore you may skip.

__(Note)__ We strongly recommend this method over the method describe below, particularly for MacOS.


1. Open `Terminal.app` (for Mac) or `Anaconda Prompt` (for Windows).  

2. Go to the `environments` folder for `yml` files.

```
cd [some_location]/peakpo_7_7_20/environments

ls
``` 


3. Create an environment for `PeakPo`. 

```
conda env create -f [environment_filename].yml
```

For example, run the following in the command line at the `environments` folder.

```
conda env create -f pkpo-7.7.21-macosx-14.10.3-slim.yml
```


You are ready to run `PeakPo`.


## Create a conda environment for PeakPo manually -- For experts

__(Note)__ If you previously installed `PeakPo`, you may already have this setup and therefore you may skip.

`Conda` in Anaconda distribution provides you with virtual environment functionality: [see here for detail](https://conda.io/docs/using/envs.html).  We will make a virtual environment for `PeakPo`.  This example is for `Python` 3.6. 

1. Open `Terminal.app` (for Mac) or `Anaconda Prompt` (for Windows).

2. Create a `conda` environment for `PeakPo`, for example `py36pkpo`:

    ```
    conda create --name py36pkpo python=3.6 anaconda
    ```

3. Switch to the environment:

    For Windows:

    ```
    activate py36pkpo
    ```

    For Linux and Mac:

    ```
    conda activate py36pkpo
    ```

4. Install the `anaconda` meta-package.  

    ```
    conda install anaconda
    ```

    __(Warning)__ Versions between 7.7.10 and 7.7.19, `PeakPo` works only with matplotlib version = 2.1 and pyqt5.  In this case you should do: `conda install matplotlib=2.1`

    __(Warning)__ Versions above 7.7.20 work only with matplotlib version 2.2.x


5. Add `conda-forge` channel.

    ```
    conda config --add channels conda-forge 
    conda config --add channels matsci
    ```

6. Install some necessary packages

    ```
    pip install pytheos periodictable qdarkstyle pyfai==0.15.0 pyopencl --user
    ```


7. Install some necessary packages

    ```
    conda install lmfit uncertainties dill pymatgen
    ```

You are ready to run `PeakPo`.
