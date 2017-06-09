# Data Sketches

```python
    from sbpy import Data as data
    
    # query ephemerides
    eph = data.Ephemerides(objectname)
    eph.query_horizons(observatory, epoch)
    eph.query_imcce(observatory, epoch)
    eph.query_astorb(observatory, epoch)
    eph.query_mpc(observatory, epoch)

    # query orbital elements
    el = data.Elements(objectname)
    el.query_horizons(center, epoch)
    el.query_astdys()
    el.query_mpc()

    # query physical properties
    phys = data.PhysicalProperties(objectname)
    phys.query_astorb()

    # query observations
    obs = data.Observations(objectname)
    obs.query_mpc()
    obs.image_search(date)
    obs.pds_ferret()
```

