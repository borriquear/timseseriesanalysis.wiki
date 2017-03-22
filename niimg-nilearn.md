To extract all the time series of the volume
# Get the nparray.nd from a nii file None for no FWHM smoothing
# if a scalar mm in all dimension, [2 0 1] is the smoothing per each direction xyz
result_img = smooth_img('nii file', None) 
ts_all = result_img[0].get_data()
ts_pervoxel = pd.DataFrame(ts_all[30,30,20])
# Check if stationary adfulle for unit root test

import statsmodels.tsa.stattools as tsa
adf_results = {}
for col in df.columns.values:  #or edit this for a subThe null hypothesis of the Augmented Dickey-Fuller is that there is a unit root, with the alternative that there is no unit root. If the pvalue is above a critical size, then we cannot reject that there is a unit root.
Dickey-Fuller test: H0 is a unit root, HA is stationarity (p large we cant reject unt root (is non stationary))
set of columns first
    adf_results[col] = tsa.adfuller(ts_pervoxel[col])
#tsa.adfuller(tx_pervoxel[0])
``
import pandas as pd
from nilearn.input_data import NiftiLabelsMasker
# To use a maskfrom nilearn import datasets
dataset = datasets.fetch_atlas_harvard_oxford('cort-maxprob-thr25-2mm')
atlas_filename = dataset.maps
labels = dataset.labels
# Plor the mask
from nilearn import plotting
plotting.plot_roi(atlas_filename)
# Build the mask
masker = NiftiLabelsMasker(labels_img=atlas_filename, standardize=True)
# Get the time series the belong ot the mask
# frmi_files is a nifti files list ['',...]
time_series = masker.fit_transform(frmi_files, confounds=csv_file)``

