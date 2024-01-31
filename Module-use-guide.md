The data is stored in .trc binary files. The are poduced by LeCroy oscilloscopes. Currently we do not support other data formats. 

At present, the module can only be installed locally. To do this:

# Installation

* Create the conda environment from `environment.yml` by `conda env create -f environment.yml`
* Activate it by `conda activate tes`
* Change directory (cd) into TES-analysis/module.
* Execute `python -m pip install -e .`

# Data unpacking

```terminal
cd module
unzip data.zip
```

# Usage

A Jupyter notebook is required for the interactive capabilities necessary for the workflow.

## Imports

```python
from tes import PCA
%matplotlib widget
```

## Loading

```python
path = "path_to_TES_data_files"
pca = PCA(path)
```

The output will resemble:

```
Trigger for channel C1 is set to: -33.0 mV
Traces for channel C1 loaded: 1215
Acquisition start time: 2023-10-19 17:52:50.978630
End time: 2023-10-20 09:13:31.089999
Total time of the run (hh:mm:ss): 15:20:40.111369
Reference pulses loaded successfully.
Number of signals triggered: 1064 
Not triggered: 151
```

## Primary PCA + KMeans Clustering

```python
pca.KMeans_clustering(9)
```
![pca1](https://github.com/nyuad-astroparticle/TES-analysis/blob/main/wiki_files/pca.PNG)

## How to Click

Once the KMeans plot is loaded, you can click on either the cluster centers to view a collection of waveforms from that cluster, or on a single point to see an individual waveform. Upon clicking, the selected data is saved for further work. If you wish to exclude some points or clusters from your selection after reviewing them, you have two options:

* Rerun the KMeans clustering.
* Use the `pca.reset_pyper()` function to clear the selection.

## Secondary PCA

Secondary PCA is not automatically run with secondary KMeans because it provides information on which dimensions to use for secondary KMeans clustering. This is determined by visual examination.

![pca2](https://github.com/nyuad-astroparticle/TES-analysis/blob/main/wiki_files/secondary_pca.PNG)

It also requires you to provide `order` and `mysize` arguments. These are butterworth filtering algorithm. More one them [here](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.butter.html)

## Secondary KMeans

```python
pca.secondary_KMeans_clustering(3,1,3)
```

Here, you provide the number of clusters you want to identify within the selected data and two dimensions obtained from secondary PCA inspection.

# Notes on Applicability

Our primary KMeans functions (values_of_interest) are tuned to distinguish three categories:

* Noise events
* High energy events
* Photon-like events

And our secondary KMeans for two categories:

* Noise
* Photon-like

In case you have a different goal in mind, you will have to modify the value of interest function by inheriting the PCA class and altering the functions based on your needs.