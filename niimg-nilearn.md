To work with the time series of a nifti image we use nilearn to operate with NiftiImage objects which can be denoted as either a file name or a NiftiImage object. 
Three forms of loading a nifti image in python
1. **Nibabel** : Nibabel is the library of the nipy toolset to deal with image objects.   

```
import numpy as np
import os
import nibabel as nib
data_path = '/Users/jaime/vallecas/mario_fa/mario_fa_dicoms/FA10_SIN_rf' 
image_file = '20170126_172022rsfMRIFA4s005a1001.nii.gz'
image_object = os.path.join(data_path, image_file)
image = nib.load(image_object)
header = image.header
print(header) 
header.get_base_affine()
# Size of voxels and TR
header.get_zooms()
# Number of pixels and time points
header.get_data_shape()
# Test if the image is a proxy (the image data is not yet an array, but the array proxy points to (proxies) the array data on disk)
# The dataobj property is a proxy not the nparray itself
print (image.dataobj)
nib.is_proxy(img.dataobj)

# It is also possible create an image directly as an nparray
array_data = np.arange(24, dtype=np.int16).reshape((2, 3, 4))
affine = np.diag([1, 2, 3, 1])
array_img = nib.Nifti1Image(array_data, affine)
# The array_img.dataobj is the object itself
```
For either type of image (array or proxy) you can always get the data with the get_data() method
```
image_data = image.get_data()
image_data.shape
# Save to file
image_data.tofile('test.nii')
```
2. **nilearn.load_img** method

```
from nilearn.image import load_img
load_img(image_file)
```
3. **nilearn.image.smooth_img** method: Load an image from a file and at the same time perform a spatial smoothing

```
# None for no FWHM smoothing
# A scalar (mm) smoothing in all dimension, [2 0 1] is the smoothing per each direction xyz
result_img = smooth_img('nii file', None) 
# smooth_img work also recursively, more than one image
result_img = smooth_img("dataset/subject_*.nii") 
result_img = smooth_img("dataset/subject_*.nii") 
```

The NifTi data structure has three main components:
```
# <nibabel.nifti1.Nifti1Image at 0x11721fed0>
# raw scans in form of a numpy array
data = image.get_data()
# returns the transformation matrix that maps from voxel indices of the numpy array to actual real-world locations of the brain
# (pixel location ) x = [29,21,22,110] brainloc = affine.dot(x)) 
affine = img.affine
# Low level information about data image (slice duration etc )
```

Now that we have load the image 
``` 
image = nib.load(image_object)
type(image) 
# nibabel.nifti1.Nifti1Image
image_data = image.get_data()
type(image_data)
# numpy.ndarray
```
we can work with the time series using the pandas library. To access the time series we can use a Mask (Atlas) or access directly the time series with the voxel number.

**Pandas**

```
# Get the time series at voxel 
tsx = pd.DataFrame(image_data[20,30,20])

# Get the time series from a mask
from nilearn.input_data import NiftiLabelsMasker
from nilearn import plotting
dataset = datasets.fetch_atlas_harvard_oxford('cort-maxprob-thr25-2mm')
atlas_filename = dataset.maps
labels = dataset.labels
# Plot the mask
plotting.plot_roi(atlas_filename)
# Build the mask
masker = NiftiLabelsMasker(labels_img=atlas_filename, standardize=True)
# Get the time series that belong to the mask
# frmi_files is a list of nifti files list ['','',...]
time_series = masker.fit_transform(frmi_files, confounds=csv_file)``

```
# Check if stationary adfulle for unit root test

import statsmodels.tsa.stattools as tsa
adf_results = {}
for col in df.columns.values:  #or edit this for a subThe null hypothesis of the Augmented Dickey-Fuller is that there is a unit root, with the alternative that there is no unit root. If the pvalue is above a critical size, then we cannot reject that there is a unit root.
Dickey-Fuller test: H0 is a unit root, HA is stationarity (p large we cant reject unt root (is non stationary))
set of columns first
    adf_results[col] = tsa.adfuller(ts_pervoxel[col])
#tsa.adfuller(tx_pervoxel[0])



```
