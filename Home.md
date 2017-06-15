Please create one sketch page per module. Here is a reminder for who is in charge of what:

* `activity`- MSK
* `spectroscopy` - MdVB
* `photometry` - JYL
* `data` - MdVB (Spice tools), MM (database interfaces)
* `imageanalysis` - MSK (comet enhancement), MM (PSF subtraction)
* `thermal` - MM
* `obsutil` - MM + MSK
* `reference` - MM

If you have useful little functions and don't know where to put them, add them to `utils` and we will see later what to do with those functions.

MM: I removed `body` as it got obsolete with changes in`Data` - check it out
MM: I also removed `orbit`, which is not part of `Data`