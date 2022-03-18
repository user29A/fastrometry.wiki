## Function Call

fastrometry.........

## Function Options

### fastrometryopts

Function options can be set with the call

fastrometryopts -opts list...............

## madatory

### -scale

This is the approximate field scale, in arcseconds per pixel. If no "scalebnds" are supplied then a +-5% range bound is assumed.

### -scalebnds

This is the "plus or minus" range of the field scale, in the same units as the field scale of arcseconds per pixel. Zero is a valid option, if the scale is known precisely.

### -npts

The number of points to use in both the catalogue and source extraction. Suggest 25 for good wavelength correspondence between the catalogue and image; 50 for poor correspondence; 100 for very poor; 200 for a hope and a prayer and you might crash your system...but it still works often.

### -RA

The approximate right-ascension of the field center of the image.

### -DEC

The approximate declination of the field center of the image.






