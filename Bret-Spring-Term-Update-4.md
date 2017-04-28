### Plans for the coming week
- Update design document to match current requirements
- Incorporate erosion/dilation into image processing pipeline
- Incorporate "jitter method" into image processing pipeline
- Finalize simulator tweaks

### Progress this week

- Experimented with erosion/dilation for image processor preprocessing
- Ran image processor on large set of automatically generated (using blender) images ground truth
- Fixed a couple bugs in the image processor
  - Circles were not scaled up when saved to `metadata.txt` if the working image was smaller than the original
  - Circles rendered on PNGs with an alpha channel appeared transparent. Changed image processor to open images in "color" mode, discarding PNG alpha channels
- Worked with Google/Berkeley team on minor set of simulator improvements
- Took team photo for poster, made final changes to poster, *got it approved by client!*
- Updated requirements to more closely match what we ended up doing, specifically with regard to the image processor, *got them approved by client!*
  - Our client treated us similar to an internal software dev team and told us what he'd like done in a bit of an ad-hoc fashion. This worked really well, it just resulted in or requirements having to evolve.

### Problems encountered
- None