## Introduction
Fastrometry is a Python implementation of the fast world coordinate solution solver for the FITS standard astronomical image. It is designed for use by professional astronomers who have an expected basic knowledge of the telescope and detector system that they work with or are otherwise receiving astronomical images from: If the user can supply the approximate field center (+-25%), and the approximate field scale (+-10%), then they can expect WCS solutions almost instantaneously.

The fastrometry solver is based upon the trigonometric algorithm as described here:

https://iopscience.iop.org/article/10.1088/1538-3873/ab7ee8

It is also implemented in the Windows FITS image processor and viewer here:

https://github.com/user29A/CCDLAB

## Theory
The world coordinate system for the FITS standard is solved in intermediate coordinate space, where spherical sky coordinates are transformed into a planar coordinate grid such that planar image coordinates might then be scaled, rotated, and shifted through a transformation matrix relative to some reference point to align with the intermediate coordinate grid. This transformation solution can then be used to transform 2D image locations to spherical sky coordinates.

The coefficients of the transformation matrix are what determine the scale, rotation, and reference point in the image, and thus these are what need to be solved for in a least-squares solution between the intermediate sky coordinates and the image coordinates. The problem is, one first requires a set of corresponding coordinates from a catalogue in sky coordinates and coordinates from the image, for the least squares to then function upon.

To solve that problem, we look for patterns which are invariant to rotation, shifting, and tolerance within the scale estimate, between the intermediate sky coordinates and the image coordinates. By searching for matching patterns under such conditions, one may then determine which coordinates from a sky catalogue must match to which coordinates from the image sources, and then perform the WCS least-squares solution upon these matching coordinates.

## Troubleshooting 

The following list should help the user where they find that they cannot get a fast solution:

1.  **Wavelengths**: There is no WCS solver which could ever be created for the situation where the source coordinates in an image have no correspondence to source coordinates in a catalogue. How could such a situation arise? By wavelength differential between your image and whatever detector created the catalogue. Different wavelengths see different objects on the sky. If the wavelengths are close then they should see the same objects, otherwise with even moderate wavelength differential the sky can appear completely different. How can a WCS be solved when image sources have nothing to do with catalogue coordinates required to solve the WCS against?

2. **Pointing**: Related to the above, the region of the catalogue extracted must actually correspond to where in the sky the telescope was pointing.

3. **Scale**: Don't forget to provide the correct scale estimate for the image...it can be easy to provide the wrong scale for a new image when you're used to working with a given detector system.

4. **Saturation**: If the image has 

![testtest](https://climateofsophistry.files.wordpress.com/2022/06/figure-1.jpg)

