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
