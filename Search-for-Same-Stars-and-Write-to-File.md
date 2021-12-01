The option "search for same stars and write to file" is correlating the found stars of different images with each other.
Some remarks on the images
* The images should be (roughly) from the same point in the sky
* The images should be plate solved again so that guiding errors or inacurate alignment can be resolved
* In case you want to detect a moving target, it should move less than some arcseconds per image, otherwise it will be detected as two different stars.

The software picks the image with the most stars inside as a reference image and creates a file for every star with its ID number.
In this file the following keywords are given:

![same stars](https://github.com/Atlan160/Easy-Astrometry/blob/master/Easy-Astrometry/_images/search_for_same_stars.jpg)

