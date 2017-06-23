# Data Sketches

New proposal: in the `data` module we provide classes for orbital elements (`OrbElements`), ephemerides (`Ephemerides`), physical properties (`PhysProp`), and observations (`Observations`). These classes can be instantiated to load data from databases, populate them manually, use them as input and output for functions from other modules.

## OrbElements

```python
from astropy.time import Time
import astropy.units as u
from sbpy.Data import OrbElements

# retrieve elements from databases
epoch = Time('2018-05-14', scale='utc')
orb = OrbElements.from_horizons('ceres', epoch=epoch)
orb = OrbElements.from_mpc('ceres')
orb = OrbElements.from_astdys('ceres')

# manually set elements
orb = OrbElements(number=1, 
                  name='Ceres', 
                  a=2.7674*u.au, 
                  e=.0756)
orb.i = 10.59321*u.deg
print(orb.GM)  # default is the Sun = 6.67259 (± 0.00030) x 10-11 kg-1 m3 s-2  (MSK)

# convert state vector into orbit (MSK)
import astropy.coordinates as coords
r = coords.HeliocentricTrueEcliptic(coords.CartesianRepresentation(x=1, y=0, z=0, unit=u.au))
v = coords.HeliocentricTrueEcliptic(coords.CartesianRepresentation(x=30, y=0, z=0, unit=u.km / u.s))
orb = OrbElements.from_state(r, v)

# derive ephemerides using pyephem
from sbpy.Data import Ephemerides
eph = Ephemerides.from_pyephem(orb, 
                               location={'name':'Flagstaff', 
                                         'geolon':XXX, 
                                         'geolat':YYY, 
                                         'altitude':'2100'},
                               epoch=epoch)

# using oorb to fit manually provided ephemerides
eph = Ephemerides(ra = ra_data, dec=dec_data, epochs=epoch_data)
orb = Ephemerides.orbfit(eph)
```
`orb` is an astropy.table; all functions provide the same core columns (a, e, i, epoch ...) but differ in secondary information.


## Ephemerides

```python
from sbpy.Data import Ephemerides
from astropy.time import Time

epoch = Time('2018-05-14', scale='utc')

eph = Ephemerides.from_mpc('ceres', '568', epoch)
eph = Ephemerides.from_horizons('ceres', '568', epoch)
eph = Ephemerides.from_imcce('ceres', '568', epoch)
eph = Ephemerides.from_astorb('ceres', '568', epoch)

# check observability 
import ObsUtil from sbpy
obsplot = ObsUtil.plot([eph1, eph2, eph3])
script = ObsUtil.script([eph1, eph2, eph3])

# get ephemerides from orbital elements using PyEphem
orb = OrbElements(number=1, 
                  name='Ceres', 
                  a=2.7674*u.au, 
                  e=.0756,
                  ...)
eph = Ephemerides.from_pyephem(orb, 
                               location={'name':'Flagstaff', 
                                         'geolon':XXX, 
                                         'geolat':YYY, 
                                         'altitude':'2100'},
                               epoch=epoch)
```

## PhysProp

```python
from sbpy.Data import PhysProp
from astropy import Units as u

phys = PhysProp.from_astorb('ceres')
phys = PhysProp.from_sbdb('ceres')

phys.diam = 1000*u.km
phys.pv = 0.1

H = phys.H_from_diam_and_pv()

# use physical properties in thermal
from sbpy import Thermal

thermalflux = Thermal.neatm(phys, eph, eta=1.2, reflected_solar=True)
```

## Observations

```python
from sbpy.Data import Observations

mpc = Observations.mpc('ceres')  # create a table of observations from MPC
img = Observations.image_search('ceres') # create a list of images
pds = Observations.pds_ferret('ceres') # return all data from PDS
```
