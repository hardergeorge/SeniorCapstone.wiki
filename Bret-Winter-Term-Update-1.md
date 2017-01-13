### Plans for the coming week

- Investigate whether or not accurate eclipse times can be estimated by interpolating the pre-computed points
  published by Nasa. 
  - @dakoner requested we investigate this as the eclipse time that we currently compute
    ephemeris js is not accurate to the minute - it is up to ~20mins off for some locations. This does not
    cause a problem visually, but if we want to show a timestamp it will cause issues.
  - The next step is to try interpolating while modeling the Earth as a sphere. I already tried modeling 
    the U.S. as a 2d plane, but the interpolation only worked on the path of totality (where it had +/- 1 
    second accuracy).
- Connect with @dakoner regarding progress open-sourcing the current image processor / image processor manager
  code.
- Present updated requirements document to McGrath.

### Progress this week

- Talked to @dakoner about open-sourcing existing image processor / image processor manager code. He is 
  working on creating an external repo with this code so that we can all (him included) collaborate on it there. 
- Completed documenting requirements changes from the end of last term. Got revised requirements document signed
  by @dakoner.
- Implemented basic 2d interpolation code in Python using `scipy` to see if we would be able to interpolate
  pre-computed eclipse time values from Nasa. 

### Problems encountered
- 2d interpolation code mentioned above did not work for locations off the path of totality.