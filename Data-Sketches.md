# Data Sketches

New proposal: in the `data` module we provide classes for orbital elements (`Orbits`), ephemerides (`Ephem`), physical properties (`Phys`), and observations (`Obs`). These classes can be used to load data from databases, populate them manually, use them as input and output for functions from other modules. No need to instantiate these classes. Basically, every function creates an astropy table holding the data - one line per epoch for ephemerides, orbital elements, and observations; single line tables for physical properties. The number of data columns per table may vary; different functions will have different requirements.

## Orbit

```python
from astropy.time import Time
import astropy.units as u
from sbpy.data import Orbit

# retrieve elements from databases
epoch = Time('2018-05-14', scale='utc')
orb = Orbit.from_horizons('ceres', epoch=epoch)
orb = Orbit.from_mpc('ceres')
orb = Orbit.from_astdys('ceres')

# manually set elements from a dictionary or array
orb = Orbit.from_dict({'a': 2.7674*u.au, 
                       'e': .0756,
                       'i': 10.59321*u.deg})

# convert state vector into orbit (MSK)
import astropy.coordinates as coords
r = coords.HeliocentricTrueEcliptic(coords.CartesianRepresentation(x=1, y=0, z=0, unit=u.au))
v = coords.HeliocentricTrueEcliptic(coords.CartesianRepresentation(x=30, y=0, z=0, unit=u.km / u.s))
orb = Orbit.from_state(r, v)
state = Orbit.to_state(orb)

# derive ephemerides using pyephem
from sbpy.data import Ephem
eph = Ephem.from_pyephem(orb, 
                         location={'name':'Flagstaff', 
                                   'geolon':35.199167, 
                                   'geolat':-111.631111, 
                                   'altitude':'2106'},
                         epoch=epoch)

# using oorb to fit manually provided ephemerides
eph = Ephem.from_array([ra, dec, ra_sigma, dec_sigma, epochs, epochs_sigma],
                       names=['ra', 'dec', 'ra_sigma', 'dec_sigma', 'epochs', 'epochs_sigma'])
orb = Orbit.orbfit(eph)

# using rebound to integrate orbit
sim = Orbit.integrate(orb, time=1000*u.year, integrator='IAS15')
orb_future = Orbit.from_rebound(sim)
```

Mike added this here:
```python
print(orb.GM)  # default is the Sun = 6.67259 (± 0.00030) x 10-11 kg-1 m3 s-2  (MSK)
```
I (MM) am not sure if we really need this; is `GM` required for going from state vectors to orbital elements? If so, maybe we should implement it as an optional parameter of `Orbit.from_state`? Otherwise, I don't know where this could be relevant. 


## Ephemerides

```python
from sbpy.data import Ephem
from astropy.time import Time

epoch = Time('2018-05-14', scale='utc')

eph = Ephem.from_mpc('ceres', '568', epoch)
eph = Ephem.from_horizons('ceres', '568', epoch)
eph = Ephem.from_imcce('ceres', '568', epoch)
eph = Ephem.from_astorb('ceres', '568', epoch)

# check observability 
import obsutil from sbpy
obsplot = obsutil.plot([eph1, eph2, eph3])
script = obsutil.script([eph1, eph2, eph3])

# get ephemerides from orbital elements using PyEphem (see above)
```
Requirements:
* Shape model requires sub-solar lat, long, sub-observer lat, long from `Ephem`.

## PhysProp

```python
from sbpy.data import Phys
from sbpy.photometry import diam2mag, HG
from astropy import Units as u

phys = Phys.from_astorb('ceres')
phys = Phys.from_sbdb('ceres')

phys = Phys.from_dict({'diam':1000*u.km, 'pv': 0.1, 'G': 0.15})
eph = Ephem.from_dict({'r': 1*u.au, 'delta': 1*u.au, 'phase': 0})
mag = diam2mag(phys, eph, model=HG())

# use physical properties in thermal
from sbpy.thermal import NEATM

thermalflux = NEATM.flux(phys, eph, eta=1.2, reflected_solar=True)
```

## Miscellaneous

```python
from sbpy.data import Misc

mpc = Misc.mpc_observations('ceres')  # create a table of observations from MPC
eph = Misc.sb_search('test.fits') # create a list of small bodies in FITS image
img = Misc.image_search('ceres') # create a list of images
pds = Misc.pds_ferret('ceres') # return all data from PDS
```
