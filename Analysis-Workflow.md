# Overview

Raw data comes in the form of .xtc files. For each X-ray shot, each detector available in the hutch or along the beamline writes data to the frame of that .xtc file. This data is formatted compactly, so the best way to read it in is using the psana framework.

In order to transform the raw data into something usable, we have to read it in, format it, and write it to a different type of file that we can more easily read in to do analysis. For time-resolved X-ray scattering, this usually happens in three steps:
1. Throw away bad events.
2. Time-bin the data.
3. Legendre project the time-binned data.

This wiki will walk through the Jupyter notebooks that accomplish these three steps. The end product is an hdf5 (.h5) file that consists of time-binned, Legendre-projected X-ray scattering data.

# PointDataGrabber.ipynb

Point data is for any detector that writes out a single numerical value for each X-ray shot. Examples include e-beam charge, total fluorescence in a gas detector (characterizes X-ray fluence), delay stage position, etc. This notebook grabs all point data for a data run quickly by submitting a batch job to retrieve all the values in parallel. It then drops any shots that are empty of data and writes all of the point data into a single file, which is called "pointData-run-\<runNumber\>.pkl". This .pkl file is a python pickle file which stores a python object on disk in a serialized format. These types of files can easily be read into python using the pickle module.

# CSPADGrabber.ipynb

This notebook reads in the x-ray pixel detector files. First, it loads in the point data that was saved to disk in "pointData-run-\<runNumber\>.pkl" and then filters out detector shots that have bad point data values. This is accomplished in the "Specify good idxs" section using the runFilter() function. The names of the point data values to filter on are passed to that method as an array called filterOn. The maddevs parameter specifies the number of median absolute deviations that are tolerable. This function will filter out any data point where one of the filter names deviates from the median by more than the specified number of median absolute deviations. This returns a boolean array which is True for good data points and False for bad ones.

Next, the time delays are generated and stored in TTTime. A histogram of the time delays from this run in picoseconds is shown.

Next, the X-ray pixel detector images are read in. This is done via a batch job for speed. A set of timebins is generated, and for each timebin, a logical index array is generated specifying which good data points fall in that timebin. Once the logical index arrays are generated in the for loop, that list is passed to the batchCSPADMVGrabber() function, which submits a batch job to grab the timebinned frames in parallel. These arrays are saved to disk as both .pkl files and as .npy files (numpy array objects, similar to .pkl).

# LegendreAnalysis.ipynb

This notebook takes the timebinned detector data that was written to disk by CSPADGrabber.ipynb and projects it azimuthally onto Legendre polynomials. This requires knowledge of the detector geometry, so the CSPADgeometry() function must be used to specify the x and y coordinates of the pixels in physical space. At this point, the detector values in physical space may be converted into momentum transfer Q. The Thomson correction is then applied to the data to correct for the way the scattering cross-section varies as a function of angle with the X-ray polarization vector.

The x and y coordinates are converted into Qx and Qy values, and then these values are rebinned radially. This gives a set of pixel values in (Q, theta) space. From there, the data can be projected onto Legendre polynomials in cos(theta). Once this is done, the time-binned and Legendre-projected data is written to .h5 files. 