The best way to run `PeakPo` is to install `Python` and run with it. We also provide executables (see [install without Python](https://github.com/SHDShim/PeakPo/wiki/PeakPo-executables)), but they could be slower.

## Install Anaconda Python

We recommend to install [Anaconda distribution of Python](https://www.continuum.io/downloads), which is free for academic use. Download Python version 3.6 for your OS.

## Download PeakPo

1. Open Terminal.app or anaconda prompt.

2. Go to a folder to install peakpo files.

    ```
    cd [path_for_peakpo_folder]
    ```

3. Make a folder to install `PeakPo`:

    ```
    mkdir [peakpo-version_number]

    cd [peakpo-version_number]
    ```

4. In the terminal window, copy, paste, and hit the `return` key for the line below.

    ```
    git clone https://github.com/SHDShim/PeakPo .
    ```

    (Note) Don't forget the period at the end of the line above.

## Create a conda environment for PeakPo using yml file -- Recommended

__(Note)__ If you previously installed `PeakPo`, you may already have this setup and therefore you may skip.

1. Open `Terminal.app` (for Mac) or `Anaconda Prompt` (for Windows).  

2. Go to the `[peakpo-version_number]/environments` folder for `yml` files.

    ```
    cd [some_location]/[peakpo-version_number]/environments

    ls
    ``` 


3. Create an environment for `PeakPo`. 

    ```
    conda env create -f [environment_filename].yml
    ```

    For example, run the following in the command line at the `environments` folder.

    ```
    conda env create -f pkpo-7.7.21-macosx-14.10.3.yml
    ```

You are ready to run `PeakPo`.