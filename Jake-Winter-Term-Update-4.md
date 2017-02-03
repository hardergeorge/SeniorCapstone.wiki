### Plans for the coming week

- Dive into the visual representation that we have for the Sun/Moon on the simulator
- Change background colors based on eclipse percentage at a certain time
  - A state of totality should result in a very dark background and hills
- Make the front end a bit more streamlined (Prettier)
- Mobile friendly implementation 

### Progress this week

- Sun/Moon visually updated
- Eclipse totality time more accurate by changing libraries used.
   - Went from Ephemeris to MeeusJs for the computations
- Functions written to compute the percentage of the eclipse at a given time 
   - Not fully functional yet as some discrepancy has been found between the sun/moon visual display and computed times from Xavier's website.

### Problems encountered

- We found discrepancy between the sun/moon positions in the simulator versus Xavier's website for partial eclipse times
   - In other words: the times he provides for a given location differ from our computed Sun/Moon positions at the same time
