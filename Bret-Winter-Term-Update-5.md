### Plans for the coming week

- Progress report / document revisions
- Investigate issue described in problems encountered section below. Maybe the issue is due to poor sun/moon
  position calculations? This would then imply there is a bug in our rendering. I really don't know...

### Progress this week

- Implemented UI changes to top bar based on mocks from Gonglue.
- Asked @dakoner if it is possible to obtain new background assets to implement Gonglue's UI.
  We need an image where the sky is transparent, and the valleys on the hills are moved up a bit.
  @dakoner said he will forward this request to Gonglue.

### Problems encountered

- Percent eclipse code is returning weird results - sometimes it says there is up to a 17% eclipse
  when there should in fact be no eclipse. This appears to be due to the value being returned from
  the function that computes the angular separation between the sun and moon. I am not sure what is wrong 
  with this code though, as it is correct (according to the formulas available online) and it works for 
  computing eclipse time (it likely would not work for this if it was in fact incorrect).