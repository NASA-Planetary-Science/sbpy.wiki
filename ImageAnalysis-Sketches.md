# Cometary image enhancements
```python
import matplotlib.pyplot as plt
from astropy.io import fits
from sbpy.image import CometaryEnhancement, centroid

im = fits.open('comet.fits')

# cometary enhancement techniques typically need subpixel centering
gyx = 101, 99  # y, x guess
cyx = centroid(im[0].data, gyx, method='comet')  # use the special comet centering method

# One class to join them all?
enhance = CometaryEnhancement(im, cyx)

fig, axes = plt.subplots(2, 2)
axes[0, 0].imshow(enhance.azavg_norm())          # divide by azimuthal average, default parameters
axes[0, 1].imshow(enhance.azavg_norm(nth=360))   # use 1 deg steps for x, y to r, th conversion
axes[1, 0].imshow(enhance.rho_norm())            # 1/rho normalization
axes[1, 1].imshow(enhance.rvsf(a=1, b=1, n=0.1)) # radially variable spatial filter

# allow single line enhancements?
axes[1, 0].imshow(CometaryEnhancement.rho_norm(im=im[0].data, yx=cyx))
```