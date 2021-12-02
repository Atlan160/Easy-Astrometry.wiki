The tab "search for moving targets" will search for stars/targets that are drifting in one particular direction like comets, asteroids or minor planets would do.
If you havent run "search for same stars" yet, it will be executed beforehands.

The software takes a look at the deviation to the reference star. If the deviation is increasing in one particular direction in time, the target is moving.
Mathematically this is done by fitting a linear function to the deviation (RA, DEC separately) in dependency of time. If the gradient (m in a linear function f(x)=m*x+n) is greater than the threshold (can be set via "set parameters"), the star is regarded as a candidate and its trajectory is plotted. The trajectory is plotted relative to the reference position, meaning a drift of 0 is equal to the reference position.

In the example image you can see that two candidates were found (folder field2 images with 10s exposure). 
Remark: This is not a true asteroid, it is just a random star that was detected in only 3 of 10 images and coincidentally "moved" by 3 arcseconds. This is probably only a measurement error, but serves very well as an example.

In the headline you see the number of the reference file, the number of the star and the drift m in RA,DEC direction. Additionally, you see the reference image plotted. Here you can take a look at the found star.
The drift m describes how many arcseconds the target has moved averaged per image. Every position in every image is plotted and shown as a trajectory. If the drift is significantly high, you will notice it visually.

![Example of a found candidate. This is not a true asteroid, it was just a measurement inaccuracy that I use now as an example. It also has only 3 points which is way to low to really detect a moving target.](https://github.com/Atlan160/Easy-Astrometry/blob/master/Easy-Astrometry/_images/search_for_moving_stars.jpg)

This option is still under heavy development and is more a proof of concept.