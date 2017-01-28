### Plans for the coming week

- Explore options for improved Sun/Moon altitude/azimuth computations.
- Continue working on UI/feature improvements following feedback from @dakoner, @scrubskip, and Gonglue (UX 
  designer).

### Progress this week

- Altered view rendering of Sun/Moon y position in frame.
- Implemented simulator zoom mode.
- Met with @dakoner, @scrubskip, and Gonglue regarding simulator feedback.
- Updated zoom mode to center Sun in frame following feedback from @scrubskip.
- Verified that the reason the simulator looks inaccurate in locations like San Diego (where there is only a 
  partial eclipse) is inaccurate ephemeris JS computations.
- Considered/brainstormed various methods for improving ephemeris computations.

### Problems encountered

- Discovered that ephemeris JS is not accurate enough to render sun/moon position correctly.