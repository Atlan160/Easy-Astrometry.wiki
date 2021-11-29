
## Technical Introduction
The software is completely written in Python and uses astropy to extract the lumincance data from the images. Since I want the software to be as user-friendly as a scientific software can be, I use TKinter for visualisation and matplotlib. Nevertheless there will be scripts to automatically process gathered data by the telescope via console. Currently every image have to be pre- platesolved for analyzis with e.g. astap, but there is a mode under development which only needs one plate solved image to extract the pixel scale and image rotation.
