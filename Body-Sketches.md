## Body Sketches

```python
    from sbpy import Body as body

    ceres = body('1 Ceres') # provide a name/designation/number

    # set properties manually (by default, all properties are None)
    import astropy.units as u

    ceres.diam = 1000*u.km
    ceres.pv = 0.09

    ceres.taxon = 'C' 

    # get properties from database
    from sbpy import Data as data
    
    # two ways of doing this:
    # 1. db query as stand-alone function
    data.get_physical_properties(ceres.ident)

    # 2. db query is inherited by Body from Data
    ceres.get_physical_properties()
    # advantage: can populate property attributes
```

Do we want to use `set` and `get` function for attributes? The advantage could be that we could, e.g., check if the taxonomy is valid and that we have a sample spectrum available...

### Class Attributes:

Physical Properties:
* diam (diameter, km if no other unit is used)
* pv (geometric albedo in V band)
* absmag (absolute magnitude in V band)
* slopepar (photometric slope parameter)
* eph (all ephemerides information)
* elements (all orbital elements)
* rot_period (rotational period)
* shape (parameters of tri-axial ellipsoid, so full-blown shape model)
...
