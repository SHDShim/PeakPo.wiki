Some key output files are saved under [chi filename]-param folders.  These can be used in other plotting softwares and python codes.

Some major files are:

- *.ucfit.jcpds: Unit-cell fitting result output in `jcpds` format.  This can be immediately read back to PeakPo for peak identification.  
- *.ucfit.output: Unit-cell fitting results in text output.  You can open with any text editor.  
- *.azi.cake.npy, *.tth.cake.npy: Cake image saved in `npy` format.  You can read this information in a python code (see below for example).  
- *.bg.chi: Background fit results in 1D chi format.  
- *.bgsub.chi: Background subtracted X-ray diffraction in 1D chi format.  
- *.peakfit.xls: Peakfitting results in MS Excel format.  
- *.sysinfo.txt: System information file to check compatibility issues.


## Example code for plotting cake image in python

If your data file name is `my-data.chi`:

```python
import numpy as np
import matplotlib.pyplot as plt

img = np.load('my-data.int.cake.npy')
x = np.load('my-data.tth.cake.npy')
y = np.load('my-data.azi.cake.npy')

plt.imshow(img, vmax=100, extent=[x.min(), x.max(), y.min(), y.max()], aspect="auto")
plt.show()
```