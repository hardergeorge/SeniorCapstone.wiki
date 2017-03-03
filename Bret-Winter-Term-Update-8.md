### Plans for the coming week

- Get final feedback from @dakoner, @scrubskip, and Gonglue regarding simulator and tweak as needed.
- Support @scrubskip as needed with integration of the simulator into the Eclipse Megamovie website.

### Progress this week

- Implemented solution to enable larger sun/moon in the simulator (discussed in last week's post).
  This actually turned out to be very cool! And it uses Legrange polynomial interpolation, which automatically
  makes it that much cooler!
- Updated the color changing behavior during eclipses following Gonglue's feedback. This includes changing the 
  the way that the color changing is actually done to the background - we now use CSS filters - and changing the
  overall simulator darkening behavior. For the latter, the simulator was changed so that instead of darkening 
  linearly with the percentage of eclipse at a given time, the darkening happens as a function of the percentage
  of eclipse raised to the sixth power. This has the effect of keeping the simulator very bright right up until
  total eclipse occurs, when it gets very dark very quickly. This is the desired behavior - Gonglue described 
  the look he wanted as "sudden darkness" when the eclipse occurs. This achieves this.
- Jake and George made some other progress on the simulator. Specifically, they added an eclipse path overlay to 
  the Google Map, and fixed a bug with the search bar.

### Problems encountered

- None