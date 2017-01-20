### Plans for the coming week

- Improve the slider for selecting eclipse time
   - This includes added notches or values to show the time ranges the user can select
- Port the interpolation that Bret did to JavaScript (George will be looking into this soon)
- Update display of eclipse (View may be misleading for users)

### Progress this week

- 2D interpolation for predicting eclipse totality times for locations in the US working very accurately. We still need to port this to JavaScript (Mentioned above), which may pose a significant challenge.
- Added a time display in the upper right corner of the simulator to show the predicted eclipse time when simulating the eclipse. 
- Map for selecting locations for simulation (Instead of typing a location into the bar) almost fully working

### Problems encountered

- Still waiting for image processor and image processor manager code to be open sourced for us to use 
- Added notches to an mdl slider isn't the most trivial task
- Sun/moon display may be a little off when simulating the solar eclipse at certain locations