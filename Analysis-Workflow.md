# Overview

Raw data comes in the form of .xtc files. For each X-ray shot, each detector available in the hutch or along the beamline writes data to the frame of that .xtc file. This data is formatted compactly, so the best way to read it in is using the psana framework.

In order to transform the raw data into something usable, we have to read it in, format it, and write it to a different type of file that we can more easily read in to do analysis. For time-resolved X-ray scattering, this usually happens in three steps:
1. Throw away bad events.
2. Time-bin the data.
3. Legendre project the time-binned data.

This wiki will walk through the Jupyter notebooks that accomplish these three steps. The end product is an hdf5 (.h5) file that consists of time-binned, Legendre-projected X-ray scattering data.

# PointDataGrabber.ipynb

Point data is for any detector that writes out a single numerical value for each X-ray shot. Examples include e-beam charge, total fluorescence in a gas detector (characterizes X-ray fluence), delay stage position, etc. This notebook grabs all point data for a data run quickly by submitting a batch job to retrieve all the values in parallel. It then drops any shots that are empty of data and writes all of the point data into a single file, which is called "pointData-run-\<runNumber\>.pkl". This .pkl file is a python pickle file which stores a python object on disk in a serialized format. These types of files can easily be read into python using the pickle module.

All of the detectors that will be read in as point data are specified in detDict. You need to specify the name of the point data and the get-function that goes and grabs the data using psana. The library for these get-functions is found in Libraries/LCLS/dataAnalysis.py. 

You can see the progress of your batch jobs using the "Check job status" box of code. Once the jobs finish, it should display "<filepath>/nodePointDataGrabber<#>-run-<#> remembered!". If it does not display this after the jobs finished, you likely have an error. You can check the output for your batch jobs at /cds/data/psdm/<hutchname>/<exptname>/scratch/<username>/Batch/Output/<jobname>.out. If there are any errors, they will be displayed here. 

Once your jobs have finished successfully, you need to drop empty point values. This can be done using dropEmpty() and dropNaN(). IMPORTANT! Be careful using dropNaN(); it will drop all shots for which any one point value was NaN. If you specified a detector in detDict that does not exist for that run, all of those values will be NaN and it will drop everything! You can check the number of remaining shots in the pointData by looking at the size of any one of the pointData_masked arrays (i.e. len(pointData_masked['seconds'])).

Now you can histogram any of the point data to check it for sanity. You need to save out the good point data using the save_obj() call.

# CSPADGrabber.ipynb

This notebook reads in the x-ray pixel detector files. First, it loads in the point data that was saved to disk in "pointData-run-\<runNumber\>.pkl" and then filters out detector shots that have bad point data values. This is accomplished in the "Specify good idxs" section using the runFilter() function. The names of the point data values to filter on are passed to that method as an array called filterOn. The maddevs parameter specifies the number of median absolute deviations that are tolerable. This function will filter out any data point where one of the filter names deviates from the median by more than the specified number of median absolute deviations. This returns a boolean array which is True for good data points and False for bad ones. Adjust the maddevs parameter to adjust the strictness of your mask.

Next, the time delays are generated and stored in TTTime. A histogram of the time delays from this run in picoseconds is shown. If time tool data is not available, the time values in TTTime must all be set to zero. 

Next the detector images are read in via batch jobs based on the time bins. There are two separate cells in this section: one for a dummy binning specified manually by the user, and one for genuine time binning. The dummy binning is available in the first box of code if time tool point data is not available, such as during commissioning runs that employ four-point scans. The user specifies the shot masks for each batch job, and each batch job returns a pixel-wise summed detector image for each mask. If time tool data is available, the time bins should be generated using the second box of code. Then each batch job reads in all detector images that fall into the corresponding time bin and returns a pixel-wise summed image for that time bin. In both instances, you can use either batchCSPADGrabber() or batchCSPADMVGrabber(), but batchCSPADMVGrabber() is preferred - this will submit just one batch job for each time bin, whereas batchCSPADGrabber() submits two jobs (one each for mean and variance of each pixel).

After this, the time binned and summed images can be saved to disk and plotted below. Currently we are having issues with the masking functions, so it is best to display the images with no mask using cspadMask = np.ones_like(x).astype(bool).

# LegendreAnalysis.ipynb

This notebook takes the timebinned detector data that was written to disk by CSPADGrabber.ipynb and projects it azimuthally onto Legendre polynomials. This requires knowledge of the detector geometry, which needs to be solved using calibrant gases such as Ar or SF<sub>6</sub>. This calibration should yield an effective distance between the scattering cell and the detector, from which the pixel-to-Q space can be calculated.

The x and y coordinates are converted into Qx and Qy values, and then these values are rebinned radially. This gives a set of pixel values in (Q, theta) space. From there, the data can be projected onto Legendre polynomials in cos(theta). Once this is done, the time-binned and Legendre-projected data is written to .h5 files. 

# ROI-Analysis.ipynb

This is used in four-point and time delay scans to investigate the change in signal over to regions of interest (ROIs) on the detector. In this notebook, two square ROIs are defined at different locations on the detector, and the ratio of the summed signals from these two ROIs are plotted as a function of time delay. This is used to find t=0 when there is sample in the cell. There is now functionality to display the ROI locations on the detector by defining a list of [x0, y0, dx, dy] lists that specify the ROI dimensions.