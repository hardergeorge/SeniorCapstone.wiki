### Plans for the coming week

- Begin implementing desktop UI incorporating design from Gonglue's mocks. Focus on building this in a 
  mobile-first/friendly manner.

### Progress this week

- Received Gonglue's design mocks from @dakoner.
- Proposed solutions to problems raised by previously mentioned mocks. See *Problems Encountered* section

### Problems encountered

- UI mocks do not describe desired behavior on mobile.
- UI mocks show some behavior that will potentially cause issues.
  - The hills are quite tall, if left as-is, the sun/moon will not become visible until they are at a 
    non-negligible altitude.
  - The sun/moon in the mocks are very large, much more so than in the current simulator, at least in wide mode.   
    if left as-is, this will make the simulator show the eclipse starting much before it is supposed to.
  - I have proposed some potential solutions for these issues to @dakoner and am currently waiting on feedback on
    these ideas. The ideas are:
    - To solve problem 1, set altitude=0 at a point towards the top of the hills. This would mean that the bottom
      of the hills correspond to altitude<0. This should not cause any problems.
    - To solve problem 2, we could "stretch" degrees at the altitudes around the sun. This would potentially 
      enable us to still have a field of view where there are 80 degrees of altitude, but maintain a large 
      sun/moon.