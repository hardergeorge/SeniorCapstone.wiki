### Plans for the coming week

- Final simulator tweaks following feedback from Gonglue (see bullet 2 below).
- Make it so that image processor will run through a batch of images and exports results to an HTML file. 
  - This file should include the images in question (both unprocessed and processed). These images should
    be referenced as links to files in Google Cloud Storage.
- Run tests on image processor performance when using a VM with a GPU.

### Progress this week

- Updated simulator following feedback from Gonglue. Made it so that the field of view scales to try to and make
  the sun's path through the frame fill as much horizontal space (up to 90% frame width) as possible.
- Received additional feedback on this latest simulator iteration from Gonglue - he is concernde that the sun
  is sometimes deceivingly low in the sky. This is a byproduct of the change above.
- Setup Google Cloud VM with existing C++ image processing from @dakoner. Got this code running.
- Met with @dakoner - he gave us a list of items he would like completed on the image processor by Tuesday.

### Problems encountered

- None