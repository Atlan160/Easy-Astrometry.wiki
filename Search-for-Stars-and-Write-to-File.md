When clicking on "Search for stars and write to file" all found stars of every image are written in a file in the folder "data_starsx" with x a consecutive number if the folder already exists.
This may take some time depending on your computer.
The file contains the following key words
* id: a unique number for every star in every image
* xcentroid: x pixel coordinate of the stars center
* ycentroid: y pixel coordinate of the stars center
* peak: maximum pixel value of the star. The maximum possible number here is 2^(bitdepth)-1
* flux: unscaled brightness of the star. Usually the 2D integral of the stars pixel values
* mag: unscaled magnitude, calculated from flux. Still, the magnitude difference of two stars is equal to their true difference in magnitude
* RA: right ascension coordinate of the star in degree. Calculated from the image header
* DEC: declination coordinate of the star in degree. Calculated from the image header

![Example of a data file containing the key words](https://github.com/Atlan160/Easy-Astrometry/blob/master/Easy-Astrometry/_images/search_for_stars.jpg)