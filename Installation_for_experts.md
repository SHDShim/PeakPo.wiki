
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

## Download PeakPo - a stable version

1. Download zipped file from the [github releases](https://github.com/SHDShim/peakpo/releases).  Choose the latest stable version from the website.  

2.  Under a folder you want to install `PeakPo`, unzip the downloaded file.