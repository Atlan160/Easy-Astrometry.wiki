Welcome to my Github Easy-Astrometry Project.


## General Introduction
The idea of writing my own astrometry software came to my mind when I first discovered that one can control a full telescope setup with a simple Raspberry PI (Kstars, Astroberry, etc.). I thought, why not automate the image aquisition and reduction in the way a survey would to. Even with smaller amateur telescopes it is easy to image faint stars (talking about mag 13 and lower) within seconds.
The current astrometry softwares usually only processes stars I chose. I didnt find any that automatically processes all available stars in the image and searches for a reference star.
If this feature was available, one could search for moving targets (e.g. asteroids, fast moving stars) or measure the brightness of all stars in the image.

This would drastically increase the ability to detect variable stars or asteroids by amateurs and support the professional astronomers with their surveys.
## Technical Introduction
The software is completely written in Python and uses astropy to extract the lumincance data from the images. Since I want the software to be as user-friendly as a scientific software can be, I use TKinter for visualisation and matplotlib. Nevertheless there will be scripts to automatically process gathered data by the telescope via console. Currently every image have to be pre- platesolved for analyzis with e.g. astap, but there is a mode under development which only needs one plate solved image to extract the pixel scale and image rotation.
