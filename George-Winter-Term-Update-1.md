### Plans for the coming week

- Read Google Maps API docs about how to give users the ability to drop markers/pins on maps
- Implement the above functionality 
- Verify that the addition of the map is what @dakoner had in mind 
  - After talking with @dakoner last week we began wok to add a map, in our meeting next week we will show him how the      work went and make sure it is what he requested 
- Deliver the updated requirements to Kevin
- Connect with Vee over email about what we did over break and what we have planned

### Progress this week

- Added an expanding and collapsing Google map to the eclipse simulator
  - Map was connected to the location search box
  - Markers appear on map in the location that the user entered
- Searches in the location search box are now restricted to the United States

### Problems encountered
- The Google maps API has a documented issue where location searches cannot be restricted to groups of countries (i.e. US, Canada, and Mexico). This causes some complications with respect to the requirement that the simulator is restricted to North America.