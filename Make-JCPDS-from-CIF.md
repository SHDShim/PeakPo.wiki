In order to overlay the expected peak positions of candidate phases, you should `jcpds` files.  

At the moment, the `jcpds` format which `PeakPo` uses is a simple text with crystallographic parameters and equation of state parameters.  

Together with `PeakPo`, I provide a python script to convert `cif` files to `jcpds` files.  

## Where to get CIF files

CIF files for a wide range of materials can be downloaded from web databases, such as:

- [American Mineralogist Crystal Structure Database](http://rruff.geo.arizona.edu/AMS/amcsd.php)

- [Inorganic Crystal Structure Database](http://icsd.ill.fr/icsd/index.php)

- [Crystallography Open Database](http://www.crystallography.net/cod/index.php)

- [Crystallographic and Crystallochemical Database for Minerals and their Structural Analogues](http://database.iem.ac.ru/mincryst/index.php)


## cif2jcpds

`cif2jcpds` script converts `cif` files to `jcpds` files.  It exists under the `PeakPo/scripts` directory.  

1. Download `cif` files from the databases above.

2. Copy your `cif` files to the `PeakPo/scripts` folder.

3. In `Terminal.app` or `Anaconda Prompt`, navigate to the folder.

4. Run:

   ```
   $ python cif2jcpds.py -i file_name.cif -o file_name.jcpds
   ```

5. Open the newly created `jcpds` file with a text editor and change lines for the equation of state parameters.  A new `jcpds` file has: k0 = 200 GPa, k0p = 4, and alpha = 1e-5 as default values.

__(Warning)__ Do not move this script out of this folder. If you do so, you need to modify the script.  

__(Recommendation)__ I strongly recommend to move `jcpds` and `cif` files from the `PeakPo/scripts` folder to elsewhere.  Note that when you update `PeakPo`, these files could be deleted if they remain inside the `PeakPo` directory.  

A user friendly version of the converter can be found [here](https://github.com/willsunustc/pyJCPDS).  The code uses the `ds_jcpds` module and parts in the `cif_to_jcpds` script, so the `jcpds` made from the converter should be compatible with `PeakPo`.

__(Warning)__ Extremely high or low K0' may crash PeakPo.