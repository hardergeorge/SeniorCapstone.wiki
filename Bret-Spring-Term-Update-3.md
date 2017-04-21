### Plans for the coming week
- Continue brainstorming "jitter" method (see below)
- Take team photo for poster 
- Update requirements to more closely match what we ended up doing, specifically with regard to the image processor

### Progress this week

- Updated image processor to use [GFlags](https://github.com/gflags/gflags) for command line arg parsing 
- Added command line arguments for several Hough transform parameters following request from @dakoner
- Updated `test` bash script in `run_imgproc_test` to accept flags to be passed to the image processing pipeline. Additionally, these are added to the output HTML file so that it is easy to exactly reproduce a run of the tool.
- Ran image processor on all images that @dakoner has uploaded to Google Cloud Storage, forwarded results to @dakoner
- Brainstormed "jitter" method for small adjustments to circles found by `cv::HoughCircles`
- Requested eclipse glasses from M&S team to hand out at expo
- Reviewed/merged pull request #16 from @scrubskip

### Problems encountered
- None