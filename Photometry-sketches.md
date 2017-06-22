# Photometric function model

## Disk-integrated photometric model

Fit an IAU HG model to observations, and calculate the magnitude `mag` at phase angle `phase`

```python
from sbpy.Photometry import HG
from astropy.modeling import fitting

hg_init = HG()
fitter = fitting.LevMarLSQFitter()
hg_model = fitter(hg_init, phase, mag)
mag = hg_model(phase)
```

Calculate the diameter `dia` of an asteroid from observed magnitude `mag`

```python
from sbpy.Photometry import mag2dia, HG
from astropy import units as u

diameter = mag2dia(mag, rh=1*u.au, delta=1*u.au, phase=0., model=HG(3.2, 0.12))
```

Predict the magnitude `mag` of an asteroid at arbitrary observing geometry

```python
from sbpy.Photometry import dia2mag, HG
from astropy import units as u

mag = dia2mag(dia, model=HG(3.2, 0.12), rh=1*u.au, delta=1*u.au, phase=0.)
```

## Disk-resolved photometric model

Calculate the I/F of a facet at incidence angle `inc`, emission angle `emi`, and phase angle `pha`:

```python
from sbpy.Photometry import ROLO

# use ROLO model as an example here
rolo_model = ROLO(parameters=...)
iof = rolo_model(inc, emo, pha)
```

# Shape model

I'm not sure if we want to implement the shape model functionality in the package, because 3D shape model rendering could be complicated.  I do have my IDL code to do this in a simple algorithm (z-buffer) that I'll be happy to port it into Python.  The performance is OK for shape models of resolution 1 deg or so in lat/lon, although I'm not completely satisfied.  I also had the thought of making use of the 3D rendering packages such as OpenGL and such, but that seems to me a completely separate project to do in the future.

But if we do want to include some simple functionality for shape model, here is some code that I propose.  We also need to discuss whether we want to include the shape model class in Photometry, or make it a separate submodule under sbpy.  I personally prefer the latter.


Calculate a photometric lightcurve of an asteroid

```python
from sbpy.Photometry import Shape, ROLO
from sbpy.Data import Ephemerides, PhysProp
from astropy.time import Time, TimeDelta
from astropy import units as u
import numpy as np
from matplotlib import pyplot as plt

# load shape model into a shape model class Shape
eros_shape = Shape('shape_model_file')

# load physical property class, which contains the pole (RA, Dec)
phys = PhysProp.from_astorb('eros')

# initialize a disk-resolved photometric model
rolo_model = ROLO(parameters=...)

# calculate sub-solar and sub-observer (lat, lon)
epoch = Time('2018-05-14', scale='utc') + TimeDelta(10*u.min)*np.linspace(0,36,20)
mag = []
for e in epoch:
    eph = Ephemerides.from_horizons('eros', '568', e)
    mag.append(eros_shape.total_magnitude(eph, phys, rolo_model))

# make plot
plt.plot_date(epoch.plot_date, mag)
```
