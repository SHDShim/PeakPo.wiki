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