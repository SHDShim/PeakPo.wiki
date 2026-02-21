# PeakPo 7.9.x installation

```bash
conda create -n pkpo2026 python=3.11 -y
```

```bash
conda activate pkpo2026
```

```bash
python -m pip install --upgrade pip
```

For Windows:

```zsh
python -m pip install PyQt5==5.15.9 PyQt5-sip==12.12.2
```

For MacOS:

```zsh
python -m pip install PyQt5==5.15.10 PyQt5-sip==12.17.2
```

Now install all necessary modules (for both MacOS and WinOS from here to the end)

```bash
python -m pip install pytheos dill fabio h5py hdf5plugin lmfit numpy pandas periodictable pillow pyfai pymatgen scipy statsmodels uncertainties xlwt ipython
```

`Pymatgen` requires a higher version of `Matplotlib`, which causes a segmentation fault. Therefore, I need to do the following to resolve this issue.

```zsh
python -m pip uninstall matplotlib
```

```zsh
python -m pip install matplotlib==3.7.5
```

`PeakPo` never works with matplotlib other than 3.7.5.  So far pyqt5 5.15.10 is fine.  

```
pymatgen 2025.10.7 requires matplotlib>=3.8, but you have matplotlib 3.7.5 which is incompatible.
```

This error message above does not cause any major issue so far.

# How to update (PeakPo 7.8.x)

If you have installed `PeakPo` before, you may conduct Step 2 below only.  Make sure you update paths in `peakpo.bat` or `peakpo.command` for the new version if you use those to run `PeakPo`. 

# Installing PeakPo 7.8.x in Anaconda/Miniconda

## Step 1: Install Anaconda or Miniconda

If you have previously installed `PeakPo`, you may already have Anaconda or Miniconda set up. In that case, you can skip Steps 1 and 2 and proceed directly to Step 3 for an update. If you need to create a new environment, start from Step 2.

Download and install Anaconda or Miniconda for your operating system from the official website:  
🔗 [https://www.anaconda.com/distribution/](https://www.anaconda.com/distribution/)

**For macOS users:**  
- The PyQt version used in this release is supported only on Intel-based Macs.  
- If you are using an Apple Silicon Mac (M1/M2/M3), you need to run Terminal in Rosetta mode and install the Intel version of Anaconda/Miniconda.  
  See instructions in this website:  
  🔗 [Rosetta Installation Guide](https://taylorreiter.github.io/2022-04-05-Managing-multiple-architecture-specific-installations-of-conda-on-apple-M1/)

---

## Step 2: Download PeakPo

1. Open **Terminal** (macOS/Linux) or **PowerShell** (Windows), and navigate to a directory where you want to install `PeakPo`. For example:

    ```sh
    cd ~
    mkdir Python
    cd Python
    ```

2. Create a folder for `PeakPo` installation:

    ```sh
    mkdir PeakPo-7.8.0
    cd PeakPo-7.8.0
    ```

3. Clone the `PeakPo` repository:

    ```sh
    git clone https://github.com/SHDShim/PeakPo .
    ```

---

## Step 3: Create a Conda Environment

`Conda` in the Anaconda distribution provides virtual environment functionality. [Learn more here](https://conda.io/docs/using/envs.html). We will create a virtual environment for `PeakPo`.

1. Open **Terminal** (macOS/Linux) or **Anaconda PowerShell** (Windows).
2. Navigate to the `PeakPo` environments folder:

    ```sh
    cd ~/Python/PeakPo-7.8.0/peakpo/environments
    ```

3. Create a `conda` environment for `PeakPo` (replace `pkpo2022fbs` with your preferred name):

    **For macOS:**
    ```sh
    conda env create --name pkpo2022fbs --file pkpo2022fbs-mac.yml
    ```

    **For Windows:**
    ```sh
    conda env create --name pkpo2022fbs --file pkpo2022fbs-win.yml
    ```

4. Activate the environment:

    ```sh
    conda activate pkpo2022fbs
    ```

You are now ready to run `PeakPo`.

---

## Step 4: Run PeakPo

1. Navigate to the `peakpo` folder:

    ```sh
    cd ~/Python/PeakPo-7.8.0/peakpo
    ```

2. Activate the environment and launch `PeakPo`:

    ```sh
    conda activate pkpo2022fbs
    python -m peakpo
    ```

---

## Running PeakPo with a Desktop Shortcut

If you prefer launching `PeakPo` by double-clicking an icon:

1. Locate the `shortcuts` folder inside `PeakPo`.
2. Edit `peakpo.bat` (Windows) or `peakpo.command` (macOS) to match your environment setup.
3. Save the file and move it to an easily accessible location, such as your **Desktop** or **Applications** folder.

---

## Executables

Executables are no longer provided due to technical issues. However, older versions are still available.

Download for your OS from the link below:  
🔗 [Older Versions](https://drive.google.com/drive/folders/0B0kkQLbYpQDYfnlZZ09wcXltTjhRUDMydkx4R3o4TTUxcXlsTHJHOGlsNXo1ZkJUZ2JlWFk?resourcekey=0-Y-yblW6lsAIfbyA8qKrUmQ&usp=sharing)

