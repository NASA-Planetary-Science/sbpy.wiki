# Haser coma model

Create a Haser coma model for OH at comet Encke and image it from Earth on 2017 Jan 1.

```
from astropy.time import Time
import astropy.units as u
from sbpy import Ephemeris, Activity

# Molecular scale lengths at 1 au
gamma_h2o = 2.4e4 * u.km
gamma_oh = 1.6e5 * u.km

# OH production rate
Q_oh = 1e28 / u.s

# Create the coma
oh_coma = Activity.Haser(Q_oh, gamma_h2o, gamma_oh)

# Get observing geometry for comet Encke on 2017 Jan 1
comet = '2P'
observer = 'G37'  # Lowell/DCT
date = Time('2017-01-01', scale='utc')
eph = Ephemeris.from_horizons(comet, observer, date, smallbody=True)

print('Comet Encke observed from the DCT: rh={:.2f}, Delta={:.2f}'.format(eph.rh, eph.delta))
print('Volume density at 1000 km: {:.4g}'.format(oh_coma(eph, 1000 * u.km)))
print('Column density at 1000 km: {:.4g}'.format(


comet = Body.from_spice('Encke')
```