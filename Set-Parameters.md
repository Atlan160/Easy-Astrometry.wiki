If you have successfully loaded light images, you can test and set parameters for further processing. Click on "Astrometry" and then on "Set parameters".
On the left side you see the name of the parameter and on the right side the possibility to change the parameter. The parameters should be set in a way that all stars are detected and no artifacts are wrongly detected.
You can always hover the mouse over the label and you will see a tooltip explaining the parameter

![Where to find Set Parameters](https://github.com/Atlan160/Easy-Astrometry/blob/master/Easy-Astrometry/_images/set_parameters.jpg)

### parameter explanation
1. fwhm in pixel
Increase for bloated, big stars (e.g. due to bad seeing or defocusing) and decrease the value for sharp and tiny stars. The value 2-6 works very well for most of the images

2. sigma
The number of standard deviations a pixel value has to be in to not be clipped. All pixel values that lie within sigma are take to define the background.
The value definitely has to be lower than the threshold value.

3. threshold
A possible star has to have a higher pixel value than threshold times the standard deviation. Decrease this value to detect fainter stars with the danger of wrongly detecting artifacts. Increase this value to detect less stars but also decrease the chance of detecting artifacts.

4. distance tolerance of stars in arces
A star that occurs in more than one image has to be within this range to be detected as the same star. Depending on the quality of your plate solving the position of stars can vary by 1-2 arcseconds from image to image. You should not go lower than 2" unless you know what you are doing.
If you go too high (>10"), stars that are close to each other may not be correctly distinguished as separate stars.

5. image number for test
With this slider you can choose the image number you want to test the settings at. The images are ordered the way you imported them. Try out different images to make sure most stars are detected in every image.
Dont worry if you dont get every star detected in every image, this is normal.

![Testing the parameters](https://github.com/Atlan160/Easy-Astrometry/blob/master/Easy-Astrometry/_images/set_parameters_plot.jpg)

In an extra window your selected image is shown with all detected stars. The stars have an ID which is unique for every star in an image. The image is inverted for better visibility. This means stars appear as dark spots and the background is white. You can zoom in with the magnifying glas in the upper control bar. The stars are ordered from lower left to upper right. It can happen that stars do not have the same number in different images, since not every star is detected in every image.
