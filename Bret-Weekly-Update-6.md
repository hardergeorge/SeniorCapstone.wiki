### Plans for the coming week

- Work on design document.
- Revise requirements/tech review based on updated requirements from @dakoner.
- Continue work on eclipse simulator.

### Progress this week

- Met with @dakoner, discussed computations for the eclipse simulator, specifically regarding how to.
  determine eclipse time for a given location. This is the time that the simulator will initialize to.
- Began working on eclipse simulator.

### Problems encountered

- Running into some issues computing eclipse time for a given location. @dakoner sent over some Python
  code that can do this accurately, we have been unable to reproduce this entirely with JavaScript yet though.
  We are working on converting the horizontal parallax of the moon to angular size right now.
- We have also been running into some issues with inconsistent computations between SunCalc and Ephemeris JS.
  We are currently investigating these issues.