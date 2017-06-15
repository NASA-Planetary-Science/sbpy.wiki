# Reference Sketches

The `reference` class will be used to collect references (DOIs?) for individual analyses. The class provides a function that translates the DOIs to bibtex or text pieces using the `ADS` package.

The backbone of `reference` is a list of `OrderedDict`s, each containing the following items: `method`, `implementation`.   

```python

from sbpy import Reference
from astropy import Time
from astropy import units as u
from sbpy import Thermal
from sbpy.Data import Ephemerides, PhysProp

# example: estimate flux for Ceres

ref = Reference()

epoch = Time('2019-03-12 12:30:00', scale='utc', ref=ref) # add astropy reference 
eph = Ephemerides.from_horizons('2015 HW', '568', epoch, ref=ref) # add Horizons reference 

phys = PhysProp()
phys.diam = 0.3*u.km
phys.pv = 0.3

lam = np.arange(1, 20, 5)*u.micron

therm = Thermal.neatm(eph, phys, lam, eta=1.2, ref=ref) # add neatm reference
therm = Thermal.frm(eph, phys, lam, ref=ref) # add frm reference

print(ref.to_bibtex())
print(ref.to_text())