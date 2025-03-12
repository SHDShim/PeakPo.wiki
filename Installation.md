## Install in Anaconda/Miniconda

### Step 1. Install Anaconda/Miniconda distribution of Python

If you previously installed `PeakPo`, you may already have this setup and therefore you may skip Step 1 and Step 2, and go to Step 3 just for an update.  If you need to create a new environment, you may start from Step 2.

Download from [https://www.anaconda.com/distribution/](https://www.anaconda.com/distribution/) for your OS and install.  For MacOS users, PyQT used in this version is supported only for Intel Mac's.  For Apple Silicon Mac's, turn Terminal in Rosetta mode and download Anaconda/Miniconda for Intel Mac (see instructions in [this google slide](https://docs.google.com/presentation/d/11nTraMvenpO7E3Cg7NAH2Qa4UpTwjJVcexdU-CPNE9Q/edit?usp=sharing)).

### Step 2. Download PeakPo

1. In Terminal (or powershell), go to a folder where you will install the `PeakPo` files.  For example,

    ```
    cd ~
    ```
    ```
    mkdir Python
    ```
    ```
    cd Python
    ```

2. Make a folder to install `PeakPo`:

    ```
    mkdir PeakPo-7.8.0
    ```
    ```
    cd PeakPo-7.8.0
    ```

3. In the terminal window, copy, paste, and hit the `return` key for the line below.

    ```
    git clone https://github.com/SHDShim/PeakPo .
    ```

### Step 3. Create a conda environment

`Conda` in Anaconda distribution provides you with virtual environment functionality: [see here for detail](https://conda.io/docs/using/envs.html).  We will make a virtual environment for `PeakPo`.  

1. Run `Terminal.app` (for Mac) or `Anaconda powershell` (for Windows).  All the commands below should be typed or copied to the terminal.

2. Change directory to `PeakPo-X.X.X/peakpo/environments`

3. Create a `conda` environment for `PeakPo`, for example `pkpo`:

    ```bash
    conda env create --name pkpo2022fbs --file pkpo2022fbs-mac.yml
    ```

   or

    ```bash
    conda env create --name pkpo2022fbs --file pkpo2022fbs-win.yml
    ```


4. Switch to the new environment (in this example `pkpo2022fbs`):

    ```
    conda activate pkpo2022fbs
    ```

You are ready to run `PeakPo`.

### Step 4. Run PeakPo

1. Go to the `peakpo` folder.  

    ```
    cd ~/Python/PeakPo-7.8.0/peakpo
    ```

2. Run the following commands in Terminal:

    ```
    conda activate pkpo2022fbs
    ```
    ```
    python -m peakpo
    ```

### If you want to run PeakPo by double clicking an icon

Find `shortcuts` folder and update `peakpo.bat` (Windows) or `peakpo.command (MacOS).  Once finished, save and move the file to where you can have easier access, such as desktop or Application folder.

## Executables

I do not make executables any more because of technical issues.  The link below provides only older versions.

Download for your OS from [here](https://drive.google.com/drive/folders/0B0kkQLbYpQDYfnlZZ09wcXltTjhRUDMydkx4R3o4TTUxcXlsTHJHOGlsNXo1ZkJUZ2JlWFk?resourcekey=0-Y-yblW6lsAIfbyA8qKrUmQ&usp=sharing) and install.
