# Table of contents
* [Haser coma model](#haser-coma-model)
* [Vectorial coma model](#vectorial-coma-model)

# Haser coma model

Create a Haser coma model (Haser 1957) for OH at comet Encke and image it from Earth on 2017 Jan 1.

## Code
```python
from scipy import integrate
import aplpy
from astropy.time import Time
import astropy.units as u
from sbpy import activity, utils
from sbpy.ephemeris import Ephemeris
```

Molecular scale lengths at 1 au, Cochran and Schleicher 1993
```python
gamma_h2o = 2.4e4 * u.km
gamma_oh = 1.6e5 * u.km
```

Fluorescence band efficiency for OH 0-0 band at 3090 Å (r-dot = 0 km/s), Schleicher and A'Hearn 1988
```python
L_N = 2e-15 * u.erg / u.s / u.molecule * u.au**2
```

OH production rate
```python
Q_oh = 1e28 * u.molecule / u.s
```

Create the coma
```python
oh_coma = activity.Haser(Q_oh, gamma_h2o, gamma_oh)
```

Get observing geometry for comet Encke on 2017 Jan 1
```python
comet = '2P'
observer = 'G37'  # Lowell/DCT
date = Time('2017-01-01', scale='utc')
eph = Ephemeris.from_horizons(comet, observer, date, smallbody=True)
```

Show some calculations.  Here, `total_number` assumes a circular aperture.  Rectangular apertures may also be common (e.g., spectroscopic slit), so we may want to think more about how to handle this.
```python
print('Comet Encke observed from the DCT: rh={:.2f}, Delta={:.2f}'.format(eph.rh, eph.delta))
print('Volume density at 1000 km: {:.4g}'.format(oh_coma.volume_density(1000 * u.km, eph)))
print('Column density at 1000 km: {:.4g}'.format(oh_coma.column_density(1000 * u.km, eph)))
print('Total number within 1000 km: {:.4g}'.format(oh_coma.total_number(1000 * u.km, eph)))

F = L_N / eph.rh**2 * oh_coma.total_number(1000 * u.km, eph)
print('3090 Å OH band flux within 1000 km radius aperture: {:.4g}'.format(F))
```

Simulate an image of the 0-0 band and display it.
```python
fov = (100, 100) * u.pixel
scale = 1 * u.arcsec / u.pixel
rho = utils.rarray(fov) * scale
im = L_N / eph.rh**2 * oh_coma.column_density(rho, eph)

fig = aplpy.FITSFigure(im.value)
fig.show_colorscale(cmap='viridis')
fig.colorbar.set_axis_label_text('Flux ({})'.format(im.unit))
```

## Notes
`astropy.units` does not have the `molecule` unit.  Perhaps we should create one, though.  It does have `mole`.

Above, I used a class named `Ephemeris` for the ephemeris data.  There probably should be some close relationship between `Ephemeris` and `astropy`'s `SkyCoord`.

How to handle different apertures for the Haser model?  The above assumes a circular aperture.  Rectangular apertures and Gaussian beams are also common.

# Vectorial coma model
For the vectorial model of Festou (1981), we create and instance of the `Vectorial` class, but otherwise the script is the same.  Following the [Web Vectorial Model](http://www.boulder.swri.edu/wvm/input_desc.html) inputs:
```python
v_h2o = 0.85 * u.km / u.s  # speed of the parent
tau_h2o = 86430 * u.s      # total lifetime of the parent
tau_h2o_d = 101730 * u.s   # parent disassociative lifetime
v_oh = 1.05 * u.km / u.s   # speed of daughter
tau_oh = 1.29e5 * u.s      # total lifetime of daughter
oh_coma = activity.Vectorial(Q_oh, v_h2o, tau_h2o, tau_h2o_d, v_oh, tau_oh)
```