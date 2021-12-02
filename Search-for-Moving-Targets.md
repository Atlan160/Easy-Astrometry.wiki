The tab "search for moving targets" will search for stars/targets that are drifting in one particular direction like comets, asteroids or minor planets would do.
If you havent run "search for same stars" yet, it will be executed beforehands.

The software takes a look at the deviation to the reference star. If the deviation is increasing in one particular direction in time, the target is moving.
Mathematically this is done by fitting a linear function to the deviation (RA, DEC separately) in dependency of time. If the gradient (m in a linear function f(x)=m*x+n) is greater than the threshold (can be set via "set parameters"), the star is regarded as a candidate and its trajectory is plotted. The trajectory is plotted relative to the reference position, meaning a drift of 0 is equal to the reference position.

This option is still under heavy development and is more a proof of concept.