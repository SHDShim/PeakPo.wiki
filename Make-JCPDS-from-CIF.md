In order to overlay the expected peak positions of candidate phases, you should provide data in a `jcpds` file format.  

At the moment, the `jcpds` PeakPo use is a simple text with crystallographic parameters and equation of state parameters.  

Together with `PeakPo`, I provide a python script to convert CIF files to JCPDS.  

## Where to get CIF files

CIF files of candidate phases can be downloaded from web database, such as:

- [American Mineralogist Crystal Structure Database](http://rruff.geo.arizona.edu/AMS/amcsd.php)

- [Inorganic Crystal Structure Database](http://icsd.ill.fr/icsd/index.php)

- [Crystallography Open Database](http://www.crystallography.net/cod/index.php)

- [Crystallographic and Crystallochemical Database for Minerals and their Structural Analogues](http://database.iem.ac.ru/mincryst/index.php)


## cif2jcpds

`cif2jcpds` script is the one that converts gif to jcpds.  It is located under `PeakPo-V7/jcpds_from_cif`.  

1. In `Terminal.app` or `Anaconda Prompt`, navigate to the folder.

2. Copy your cif to the folder.

3. Run:

   ```
   $ python cif2jcpds.py -i file_name.cif -o file_name.jcpds
   ```

4. Open the newly created `jcpds` file with a text editor and change lines for the equation of state parameters.  A new jcpds file has: k0=200, k0p=4, and alpha=1e-5.

Do not move this script out of this folder. If you do so, you need to modify the script.