fastrometry filename -ra value -dec value -scale value

where filename is a positional parameter.

Inside a script, you would import:

from fastrometry import findWCS

and call findWCS(...)

## Mandatory Arguments

### filename

The FITS image file to solve the world coordinate solution for.

### -scale

This is the approximate field scale, in arcseconds per pixel. If no "scalebnds" are supplied then a +-5% range bound is assumed. Identical with the WCS CDELT keyword.

### -ra

The approximate right-ascension of the field center of the image. This can be supplied in either right-ascension sexagesimal format, degree.decimal format, or as the keyword in the FITS file which contains the relevant value in either right-ascension sexagesimal or degree.decimal format. If in sexagesimal format, must be passed as a string (surrounded with quotes).

### -dec

The approximate declination of the field center of the image. This can be supplied in either declination sexagesimal format, degree.decimal format, or as the keyword in the FITS file which contains the relevant value in either declination sexagesimal or degree.decimal format. WARNING: If supplied in sexigesimal format, negative declinations must be preceded with a space (or else the argument parser assumes a new option). If in sexagesimal format, must be passed as a string (surrounded with quotes).

## Fastrometry Options

### -scalebnds

This is the "plus or minus" range of the field scale, in percent value of the 'scale' estimate. Zero is a valid option if the scale is known precisely, and overrides the +-5% assumption default, and will increase solve speed. The lower bound becomes (scale/(1 + scalebnds)) and the upper bound becomes (scale*(1 + scalebnds)).

### -rotation 

Use this to provide an initial estimate of the image field rotation relative to sky coordinates, between +- 180 degrees. Units in degrees. Zero degrees corresponds to the CAST convention, as does positive angle measure, and negative angle is opposite rotation to that. If not supplied then the solver automatically estimates the rotation and also its upper and lower bounds. Can be supplied with rotation bounds via -rotationbnds, and this can increase solve speed.

### -rotationbnds

This is the "plus or minus" range bound of the rotation estimate. Zero is a legitimate value if the rotation is known precisely. If passed without setting -rotation, the rotation will be assumed to be zero, and -rotationbnds will be the +- bound around 0 degrees. Units in degrees. The smaller the range, the faster the solve speed.

### -buffer

A tolerance buffer surrounding the nominal field to expand the search query into. Units in arcminutes. This field can be negative, if one wishes to mitigate image padding in the query.

### -fieldshape

Shape of field to query: "rectangle" (default) or "circle". Circle may only be used if pixwidth and pixheight are equal. Rectangle query uses a polygon query with corners defined by an ad-hoc WCS given the supplied field parameters, whereas circle uses a radius.

### -catalogue

This specifies the catalogue to query for sources in the given nominal image field. The default is Gaia DR3, in its 'g' band. To specify other filter bands, see the -filter option setting. Possible catalogues options are (currently):

'GaiaDR3'

### -filter 

This specifies the filter to use from a given catalogue. Default catalogue and filter are Gaia DR3 in 'g' band. If a specified filter isn't found in a given catalogue (specified or default), an error is thrown. Valid filters for given catalogues are as follows:

GaiaDR3: 'bp' (blue), 'g' (green), 'rp' (red)

### -npts

The number of sources to use in both the catalogue and image source extraction. Suggest 25 for good wavelength correspondence between the catalogue and image; 50 for poor correspondence; 100 for very poor; 200 for a hope and a prayer and you might crash your system...but it still works often. 50 is the default when not supplied.

### -nrefinepts

This is the number of points to use for automatic refinement of the initial solution based on npts; npts must be a relatively smaller value (see comment on npts) given the (n-choose-3)^2 nature of the solver, but the initial solution may be easily refined with a much larger number of points. Default is 500; minimum is npts.

### -pixsat

This is important and very helpful to use if the image is known to have saturated pixels. One can inform the point source extractor the threshold above which sources will be expected to be saturated and form island-plateaus instead of ~Gaussian peaks. For example, a pixel-well may saturate at an ADU value of ~50,000, although it might have a 16-bit ADC which would saturate at 65,536 pixel value. In this case a 'pixsat' should be specified as, say, 45,000, just below the ADU well-depth. Default is ZERO, which means it will be ignored. Any value above zero will be considered as saturation, so be careful.

### -kernelrad

This is the radius of the centroiding kernel used in the point-source extractor. Default, and minimum, is 2, which means that +-2 pixels about a source peak will be used for centroiding the source, i.e., a 5x5 pixel array centered on the source peak is centroided. If the sources are over-sampled then the user might like to set a larger radius such that the kernel samples the complete PSF. The default of 2 assumes that the image source PSFs are critically-sampled.

### -sourcesep

This sets the minimum separation allowed between sources the image, in unit pixels. Default is 25. If it is less than the centroid kernel radius, it is made equal to the centroid kernel radius.

### -vertextol

Default 0.25 degrees. This sets the vertex tolerance within which two vertices of a triangle must match in angle to another triangle in order to be considered a potential pattern-match between the image source coordinates and catalogue source coordinates. Not much testing has been done on this option and 0.25 has always been used. A smaller tolerance will be less forgiving to distortion but would offer faster searching and fewer false-positives, whereas a larger tolerance will be more forgiving to distortion at the expense of slower searching and a higher rate of false-positives.

### -nmatchpoints

This specifies the number of points which must match between the point source list and catalogue list to be considered a solution. Default is 6 points. Minimum is 3 but this is very likely to produce false-positive solutions. 4 or 5 can be used where there are simply very few points in the source image. 6 or higher should guarantee no false positives.

### -nmatchpercent

Same as above but as a percentage of point sources available. Default is 25%.

### -wcsdiagnostics

If this option is provided, fastrometry will write an additional csv file beside the FITS image file which provides diagnostic information about the WCS solution. The PSE centroids, their sky coordinate values via the WCS solution, the corresponding sky coordinates from the catalogue, and then the differentials, are written to the csv diagnostic file.

### -doparallel (not currently available with Python implementation...CCDLAB performs solver in parallel)

The default is true, and runs the WCS solver with parallelism utilizing all available logical cores of the system CPU to search for matching patterns of sources between the catalogue and image sources. If set to false then the solver runs serially on a single logical core. 

### --save

Save the options settings as a file to disk to recall later. User supplies an ID, for example: '--save UVIT'
Useful if frequently processing different telescopic fields, allowing quick input of WCS solver settings. Saves all settings EXCEPT for filename, ra, dec, pmepoch, so that different images but taken from the same telescope can be processed at their unique individual characteristics.

### --load

User supplies an ID that matches that of a previously-saved configuration file. Loads an options settings configuration, which is useful when frequently processing the same telescopic field.

### --verbosity

Sets the verbosity level of console messages. A value of 1 represents normal verbosity and is the default. Set to 0 for a silent run, or 2 for higher verbosity.

### --debug

Enters debug mode. Steps through the program, pausing at intervals to print diagnostic and debugging info to the console and display various plots and images. A debug report will be created and saved in the current working directory. --verbosity is automatically set to 2.

