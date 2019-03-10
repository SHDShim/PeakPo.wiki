The best way to run `PeakPo` is to install `Python` and run with it. 

## Install Anaconda Python

We recommend to install Anaconda or Miniconda distribution of python from [here](https://www.anaconda.com).

## Download PeakPo

1. Open `Terminal` (MacOS or Linux) or `Anaconda Prompt` (Windows).

2. Go to a folder where you will install the `PeakPo` files.

    ```
    cd [path_for_peakpo_folder]
    ```

    For example, [path_for_peakpo_folder] can be: `home/python/`


3. Make a folder to install `PeakPo`:

    ```
    mkdir [peakpo-version_number]

    cd [peakpo-version_number]
    ```

    For example, [peakpo-version_number] can be peakpo-7.7.22.

4. In the terminal window, copy, paste, and hit the `return` key for the line below.

    ```
    git clone https://github.com/SHDShim/PeakPo .
    ```

    (Note) Don't forget the period at the end of the line above.

## Create a conda environment for PeakPo

__(Note)__ If you previously installed `PeakPo`, you may already have this setup and therefore you may skip.

1. Open `Terminal` (MacOS or Linux) or `Anaconda Prompt` (Windows).  

2. Go to the `[peakpo-version_number]/environments` folder for `yml` files.

    ```
    cd [some_location]/[peakpo-version_number]/environments

    ls
    ``` 


3. Create an environment for `PeakPo` by: 

    ```
    conda env create -f [environment_filename].yml
    ```

You are ready to run `PeakPo`.