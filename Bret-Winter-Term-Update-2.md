### Plans for the coming week

- Review projection code that projects sun / moon onto view canvas. We think this may be inaccurate currently.
- Get eclipse time 2d interpolation (described below) working in JavaScript.

### Progress this week

- Achieved very good (within 1 minute accuracy) results computing eclipse time using 2d interpolation
  with scipy. This accuracy extends across the United States, both inside and outside the path of totality,
  including in areas that were previously causing problems like Florida.
- Told @dakoner that this is our big development term, so we are hoping to get working on the image processor / 
  image processor manager components of our project as soon as possible. He is planning to open source these as
  soon as possible.
  

### Problems encountered

- Image processor / image processor manager code has not yet been open sourced. We spoke to @dakoner about this 
  and conveyed that this is our big development term and that we would like to get working on them as soon as  
  possible.