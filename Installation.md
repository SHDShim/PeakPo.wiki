
## Create a conda environment for PeakPo manually

__(Note)__ If you previously installed `PeakPo`, you may already have this setup and therefore you may skip.

`Conda` in Anaconda distribution provides you with virtual environment functionality: [see here for detail](https://conda.io/docs/using/envs.html).  We will make a virtual environment for `PeakPo`.  This example is for `Python` 3.6. 

1. Open `Terminal.app` (for Mac) or `Anaconda Prompt` (for Windows).

2. Create a `conda` environment for `PeakPo`, for example `pkpo`:

    (a) For macos (because of the segmentation fault 11 found for `tk == 8.6.9`.

    ```
    conda create --name pkpo python=3.6.6
    ```

    (b) For windows or linux:

    ```
    conda create --name pkpo python=3
    ```

* python < 3.5 does not work with `pymatgen`

3. Switch to the environment:

    ```
    conda activate pkpo
    ```

    __(Warning)__ Versions between 7.7.10 and 7.7.19, `PeakPo` works only with matplotlib version = 2.1 and pyqt5.  In this case you should do: `conda install matplotlib=2.1`

    __(Warning)__ Versions above 7.7.20 work only with matplotlib version 2.2.x

5. Install some necessary packages

    (a) for mac osx only

    ```
    conda install -c conda-forge tk=8.6.8
    ```

    (b) for all os's

    ```
    conda install -c conda-forge pyqt matplotlib uncertainties pymatgen lmfit periodictable fabio xlwt qdarkstyle
    ```

    (c1) If you have `dpp` files made in 2017 or before (pkpo2017):

    ```
    conda install -c conda-forge pyfai=0.14.2 dill=0.2.8.2
    ```

    If the command above returns error not finding any of these old version:

    ```
    pip install pyfai=0.14.2 dill=0.2.8.2 --user 
    ```

    (c2) If you have `dpp` files made in 2018 (pkpo2018):

    ```
    conda install -c conda-forge pyfai=0.14.2 dill=0.2.6
    ```

    If the command above returns error not finding any of these old version:

    ```
    pip install pyfai=0.14.2 dill=0.2.6 --user 
    ```

    (c3) If you have `dpp` files made in 2019 or later (pkpo2019):

    ```
    conda install -c conda-forge pyfai dill
    ```

    (d) for all os's

    ```
    pip install pytheos --user
    ```

You are ready to run `PeakPo`.

## Download PeakPo - a stable version

1. Download zipped file from the [github releases](https://github.com/SHDShim/peakpo/releases).  Choose the latest stable version from the website.  

2.  Under a folder you want to install `PeakPo`, unzip the downloaded file.