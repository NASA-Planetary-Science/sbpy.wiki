# Haser coma model

Create a Haser coma model for OH at comet Encke and image it from Earth on 2017 Jan 1.

## Code
```
import aplpy
from astropy.time import Time
import astropy.units as u
from sbpy import ephemeris, activity, util

# Molecular scale lengths at 1 au, Cochran and Schleicher 1993
gamma_h2o = 2.4e4 * u.km
gamma_oh = 1.6e5 * u.km

# OH production rate
Q_oh = 1e28 * u.molecule / u.s

# Create the coma
oh_coma = activity.Haser(Q_oh, gamma_h2o, gamma_oh)

# Get observing geometry for comet Encke on 2017 Jan 1
comet = '2P'
observer = 'G37'  # Lowell/DCT
date = Time('2017-01-01', scale='utc')
eph = ephemeris.from_horizons(comet, observer, date, smallbody=True)

print('Comet Encke observed from the DCT: rh={:.2f}, Delta={:.2f}'.format(eph.rh, eph.delta))
print('Volume density at 1000 km: {:.4g}'.format(oh_coma.volume_density(eph, 1000 * u.km)))
print('Column density at 1000 km: {:.4g}'.format(oh_coma.column_density(eph, 1000 * u.km)))

# Simulate an image of the 0-0 band at 3090 Å
fov = np.array((100, 100)) * u.arcsec
pixelscale = 1 * u.arcsec / u.pixel
L_N = 2e-15 * u.erg / u.s / u.molecule * u.au**2  # Schleicher and A'Hearn 1988, for r-dot = 0 km/s at 1 au
rho = util.rarray((100, 100)) * u.arcsec
im = L_N / eph.rh**2 * oh_coma.column_density(eph, rho)

# display it
fig = aplpy.FITSFigure(im.value)
fig.show_colorscale(cmap='viridis')
fig.colorbar.set_axis_label_text('Flux ({})'.format(im.unit))
```

## Notes
`astropy.units` does not have the `molecule` unit.  Perhaps we should create one, though.  It does have `mole`.