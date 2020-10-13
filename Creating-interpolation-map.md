Suppose we have run `Piff` on a night and all shapes are in `filename = 'shapes_2019_09_17_fid1.hdf'`.

```python
import numpy as np
import pandas as pd
from ziff.stats import BinnedStatistic

filename = 'shapes_2019_09_17_fid1.hdf'

# Get histogram
shapes = pd.read_hdf(filename)
bs = BinnedStatistic(shapes, groupby=['ccd'])
bins_u, bins_v, hist = bs.get_spatial_bs('T_data', norm_key = 'T_data', statistic = 'median', nbins = 100) # Histogram on the sizes
# care of NaNs, which are mainly located in-between quadrants
hist[np.isnan((hist))] = 1

# Do the interpolation
from scipy.interpolate import RegularGridInterpolator
interp = RegularGridInterpolator((bins_u[0:-1],bins_v[0:-1]), hist, bounds_error=False, fill_value=1)

# Saving
import pickle
with open('interpolator.pkl', 'wb') as f:
    pickle.dump(interp, f)

```
To plot the map:
```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
ax.imshow(hist.T, origin = 'lower', extent = (bins_u[0], bins_u[-1], bins_v[0], bins_v[-1]))
```

