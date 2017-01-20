### Plans for the coming week

- Find a viable way to port Bret's python sun/moon position interpolation code to JavaScript
- Port interpolation code to JavaScript, integrate into existing code where we currently use the ephemeris library 

### Progress this week

- Finished integration of an expanding and collapsing map into the simulator
  - Users can drop markers on the map to select a location
  - Simulator restricted to the US by both the search box and marker drops 
  - Branch merged into master
  
### Problems encountered

- Still waiting on image processor/image processor manager code to be open sourced so we can work on that piece
- We're having trouble adding in tick marks to the slider because of the Material Design Lite templates we are using for the slider