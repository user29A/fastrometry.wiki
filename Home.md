## Introduction

Fastrometry is a Python-based fast world coordinate solution solver for the FITS standard astronomical image. By fast we mean solutions in milliseconds, aside from catalogue queries requiring server time to outside sources, such as "astroquery". It is designed for use by professional astronomers who have an expected basic knowledge of the telescope and detector system that they work with or are otherwise receiving astronomical images from: If the user can supply the approximate field center, and the approximate field scale, then they can expect WCS solutions almost instantaneously. 

The fastrometry solver is based upon the trigonometric algorithm as described here: 

https://iopscience.iop.org/article/10.1088/1538-3873/ab7ee8 

It is also implemented in the Windows FITS image processor and viewer here:

https://github.com/user29A/CCDLAB




