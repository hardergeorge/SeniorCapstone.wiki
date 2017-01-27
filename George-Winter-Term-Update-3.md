### Plans for the coming week

- Implement the requests outlined during meeting with team from Google (see progress section)
- Research and begin to implement the new path for the simulator
  - We need to find a viable way to use the interpolation results in the simulator. This will require compressing data in a binary format and accessing it via the in-browser JavaScript code. We also need to generate the points that we will pass to the interpolation code to produce this data.
  - We also need to find a means of fixing the math errors in ephemeris.js. This may require a port of python ephemeris of use of tools that will allow Node.js code to be run in the browser.

### Progress this week

- Met with team from Google regarding their concerns and feedback about the simulator
  - They would like to see a play button that allows users to watch the eclipse over a span of 2.5 hours at 16x speed.
  - They have some questions about the accuracy of our renderings, this relates to the issues with ephemeris.js that are mentioned above. 
  - They would like to see the sky darken as the eclipse enters totality as well as some images of a halo/ray effect as the sun and moon move closer together and farther apart.
  - They are hoping to change the toggle zoom feature to keep the sun centered while the moon moves through the viewport as if the camera is panning with the sun.
  
### Problems encountered

- Still waiting on image processor/image processor manager code to be open sourced so we can work on that piece
- The ephemeris.js library is seeming less and less viable. Bret has documented a major discrepancy between it and the python ephemeris library. We need to solve this issue quickly.
- The simulator is taking much more work than anticipated and seems like a priority to the sponsors, this may result in a re-evaluation of the project scope.