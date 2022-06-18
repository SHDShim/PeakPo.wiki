Some key output files are saved under [chi filename]-param folders.  These can be used in other plotting softwares and python codes.

Some major files are:

- *.ucfit.jcpds: Unit-cell fitting result output in `jcpds` format.  This can be immediately read back to PeakPo for peak identification.  Note that this file does not have symmetry information.  The file is mostly to plot peak positions together with XRD patterns in a separate python code or other softwares.    
- *.ucfit.output: Unit-cell fitting results in text output.  You can open with any text editor.  
- *.int.cake.npy, *.azi.cake.npy, *.tth.cake.npy: Cake image saved in `npy` format.  `*.int.cake.npy` file has intensity information.  `*.tth.cake.npy` and `*.azi.cake.npy` files have information on two theta angles and azimuthal angles of pixels, respectively.  You can read these files in a python code (see below for example).  
- *.bg.chi: Background fit results in 1D chi format.  
- *.bgsub.chi: Background subtracted X-ray diffraction in 1D chi format.  
- *.peakfit.xls: Peakfitting results in MS Excel format.  
- *.sysinfo.txt: System information file to check compatibility issues.

