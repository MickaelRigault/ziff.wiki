New interpolation schemes can be defined in `Ziff.additional_piff_classes`. The new classes are linked to `Piff` during Ziff import within the `__init__`. Class `BasisPolynomialPlusMap` has already been implemented, it assumes a polynomial interpolation on top of a provided map. The map needs to be a pickle save of a `scipy.NDinterpolator`.

Example of usage:

```python
from ziff.ziff import Ziff
imgs = ['ztf_20190301483877_000579_zg_c07_o_q{}_sciimg.fits'.format(i+1) for i in range(4)]

z = Ziff(imgs, load_default_cat= True, build_default_cat = True)
# Define the interp type
z.set_config_value('psf,interp,type','BasisPolynomialPlusMap')
# Define the map path
z.set_config_value('psf,interp,interpolation_map_file','interpolator.pkl')
z.run_piff('gaia_calibration',overwrite_cat=True)
```

See creating interpolation map wiki page.

