At the moment, the module can be installed only locally. To do so:

# Installation

* Activate a working conda environment
* cd into TES-analysis/module
* `python -m pip install -e .`

# Usage

You will need a jupyter notebook for interactive capabilities required for the work process

## Imports

```
from tes import PCA
%matplotlib widget
```

## Loading
```
path = "path_to_TES_data_files"
pca = PCA(path)
```

You will see an output that looks something like:

```
Trigger for channel C1 is set to: -33.0 mV
Traces for channel C1 loaded: 1215
Aquisition start time: 2023-10-19 17:52:50.978630
End time: 2023-10-20 09:13:31.089999
Total time of the run (hh:mm:ss): 15:20:40.111369
Reference pulses loaded successfully.
Number of signals triggered: 1064 
Not triggered: 151
```

## Primary PCA + KMeans clustering
```
pca.KMeans_clustering(9)
```
Insert an image of pca + kmeans

## How to click

Once you have your KMeans plot loaded you can click on either cluster centers to see a collection of waveforms from that cluster or on a single point to see a singular waveform. In either case when clicked on the selected data is saved to be worked with further. If you don't want some point or clusters in your selection after having reviewed them, you can do 2 things:

* Rerun the KMeans clustering
* Call `pca.reset_pyper()` function that clears the selection

## Secondary PCA

Secondary PCA is not automatically run with secondary KMeans because it provides with information on which dimensions to use for secondary KMeans clustering. It is inquired by visual examination (Insert an image of secondary PCA here)

It also requires you to provide order and mysize arguments for (Artem please explain)

## Secondary KMeans

```
pca.secondary_KMeans_clustering(3,1,3)
```

Here you provide number of clusters you want to identify within the selected data and two dimensions obtain from secondary PCA inspection.

# Notes on applicability

Our primary KMeans functions (values_of_interest) are tuned to distinguish 3 categories:

* Noise events
* High energy events
* Photon-like events

And our secondary KMeans for 2 categories:

* Noise
* Photon-like

In case you have a different goal in mind you will have to modify the value of interest function by inheriting the PCA class and mutating the functions based on your needs.

