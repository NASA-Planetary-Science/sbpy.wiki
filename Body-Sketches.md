## Body Sketches

    from sbpy import Body as body

    ceres = body('1 Ceres') # provide a name/designation/number

    # set properties manually (by default, all properties are None)
    import astropy.units as u

    ceres.diam = 1000*u.km
    ceres.pv = 0.09

    ceres.taxon = 'C' 

    # get properties from database
    from sbpy import Data as data
    xxx

Do we want to use `set` and `get` function for attributes? The advantage could be that we could, e.g., check if the taxonomy is valid and that we have a sample spectrum available...

### Class Attributes:

Physical Properties:
* diam (diameter, km if no other unit is used)
* pv (geometric albedo in V band)
* absmag (absolute magnitude in V band)

