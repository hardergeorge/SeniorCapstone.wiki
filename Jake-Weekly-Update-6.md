### Plans for the upcoming week

- Meet with our TA, Vedanth, on Monday
- Meet with our client on Tuesday 
- Continue work on the Eclipse Simulator. Look utilizing the Python "Ephem" library 
 for computing the time of a solar eclipse for a given location.

### Progress Since Last Week

- Began work on Eclipse Simulator 
   - Looked at computing altitude and azimuth using the SunCalc and Ephemeris libraries
   - Wrote code to detect the time of a solar eclipse given a solar eclipse (Uses Python Ephem library)
- Finished tech. review
- Began to work on the design document


### Problems Encountered

We initially found some problems when utilizing the Ephemeris JavaScript library. When comparing the SunCalc and Ephemeris library, it seemed that the Ephemeris library's computations were taking much longer than SunCalc's. Due to poor documentation, our client helped us realize that the functions in Ephemeris were expecting GMT times while we were just utilizing the local time. This made a huge different when computing the altitude and azimuth of the sun/moon at a given location/time.