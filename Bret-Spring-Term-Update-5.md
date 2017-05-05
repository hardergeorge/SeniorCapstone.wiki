### Plans for the coming week
- Update design document to match current requirements
- Create totality image classifier using Google Cloud Vision and single
  layer neural network

### Progress this week

- Incorporated erosion/dilation into image processing pipeline
  - Ran comparison of image processor performance using `ImgProcPipelineBase`
    and `DilationPipeline`. `DilationPipeline` performed well, exceeding
    `ImgProcPipelineBase` overall, with one outlier.
- Finalized simulator tweaks

### Problems encountered
- None