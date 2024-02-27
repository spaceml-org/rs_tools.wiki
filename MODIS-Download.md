
**EarthAccess**

We can directly use the API developed by NASA.

[Example script](https://github.com/nsidc/earthaccess) showing how we can search the database for the appropriate files.

**Note**: `xarray` doesn’t play nicely with HDF files. So use `rioxarray` instead. [Here](https://www.earthdatascience.org/courses/use-data-open-source-python/hierarchical-data-formats-hdf/open-MODIS-hdf4-files-python/) is a tutorial.

***

**PyMODIS**

This is a simple package but it requires the user to have a lot of meta information about which files they want to download.

[Example script](https://github.com/IMT-Project-LTS-SR/MRUNet-for-MODIS-super-resolution/blob/5d14fad36f00212c591bb6c4718c5f31f085a3b1/modis_downloader.py#L10) where we can download the data in parallel.

***

**SatPy**

* SatPy Reader - [SatPy](https://github.com/pytroll/satpy/blob/ef357a5423c960cf02602e83ac65b8bf32c1cc39/satpy/readers/modis_l1b.py#L4)
* Example Reader with SatPy and manual file matching - [Example Script](https://github.com/pytroll/satpy/blob/ef357a5423c960cf02602e83ac65b8bf32c1cc39/satpy/readers/modis_l1b.py#L4)
* Example Read and Resample Script - [Example](https://github.com/ghiggi/LatentMODIS/blob/14322e80f75822a0ab115244aba54cfe5b3c99a9/1b_remap_MYD021km_L1B.py)
* File Path Search with intersection - [Example](https://github.com/ghiggi/LatentMODIS/blob/main/latentpy/laads_utils.py#L12)


**Normalization**

* Example with notes on bad bands - [Example](https://github.com/ghiggi/LatentMODIS/blob/main/latentpy/preprocessing.py#L31)
