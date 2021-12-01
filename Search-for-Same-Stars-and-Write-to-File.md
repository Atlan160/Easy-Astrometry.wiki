The option "search for same stars and write to file" is correlating the found stars of different images with each other.
Some remarks on the images
* The images should be (roughly) from the same point in the sky
* The images should be plate solved again so that guiding errors or inacurate alignment can be resolved
* In case you want to detect a moving target, it should move less than some arcseconds per image, otherwise it will be detected as two different stars.

The software picks the image with the most stars inside as a reference image and creates a file for every star with its ID number. Every row stands for a different image.
In this file the following keywords are given:
* ID: a unique number for every star in every image
* xpos: x pixel coordinate of the stars center
* ypos: y pixel coordinate of the stars center
* RA/deg: right ascension coordinate of the star in degree. Calculated from the image header
* DEC/deg: declination coordinate of the star in degree. Calculated from the image header
* flux: unscaled brightness of the star. Usually the 2D integral of the stars pixel values
* mag: unscaled magnitude, calculated from flux. Still, the magnitude difference of two stars is equal to their true difference in magnitude
* dev_ra_in_arcsec: the deviation of every star in ra direction compared to the reference star (the reference star has dev=0)
* dev_dec_in_arcsec: the deviation of every star in dec direction compared to the reference star (the reference star has dev=0)
* RMS in arcsec: Root mean square in arcseconds. This is the true (ra and dec) deviation to the reference star. Its the same RMS as in guiding graphs.

When averaging the mag of a star over all images and compare that to a comparison star, one can calculate the true magnitude of a star. This data is the base for finding variable stars or moving targets.


![same stars](https://github.com/Atlan160/Easy-Astrometry/blob/master/Easy-Astrometry/_images/search_for_same_stars.jpg)

