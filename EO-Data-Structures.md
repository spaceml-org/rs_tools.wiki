A small list of resources when thinking about data structures for EO data

**General Tutorials**

* [Data Carpentry ](https://datacarpentry.org/organization-geospatial/instructor/index.html)- [Rasters](https://datacarpentry.org/organization-geospatial/instructor/01-intro-raster-data.html) | [Vectors](https://datacarpentry.org/organization-geospatial/instructor/02-intro-vector-data.html) | [Coordinate Reference Systems](https://datacarpentry.org/organization-geospatial/instructor/03-crs.html)

---
## Specific Data Structures


### [COG](https://guide.cloudnativegeo.org/)



> Below are a list of python packages that are specifically designed to handle said data structures.

### Point Data

* pandas
* xarray

### Vector Data

* geopandas

### Rasters

* rasterio
* xarray

***
## ML-Compatible Data Structures

There are a number of data structures we can use. We can partition them into two types of datasets: 1) *GeoDataset* and 2) *Non-GeoDataset*. We will outline them below.

### GeoDatasets

These are datasets which have values but also have important meta-data related to the coordinates and geospatial positioning. Something like xarray, rasterio or geopandas.

**GeoTiff**

```python
# save dataset
xds["name_of_variable"].rio.to_raster('path/to/file/file.tif')
```

**NetCDF**

```python
# save dataset
xds[“variable”].to_netcdf(“path/to/file/file.nc”)
```

### NonGeoDataset

These are datasets which have the values but do not keep the meta-data contained within the same dataset.

**Numpy Array**

```python
# convert to array
np_data: Array = xds[“variable”].values.astype(np.float32)

# save dataset to numpy array
np.save(“path/to/file/file.npy”, data)
```

**Generic Image**

```python
from imageio import imsave

# convert to image
image: Array = xds[“variable”].values.astype(np.uint8)

# save as image
imsave(save_path, image)
```

***

## Xarray Ecosystem.

> Below are some packages highlighting some key packages within the xarray ecosystem. More information can be found [here](https://docs.xarray.dev/en/stable/ecosystem.html).


---
### Coordinate Reference System (CRS)

> Many times we need to do affine transformations

**[rioxarray](https://corteva.github.io/rioxarray/stable/index.html)** a nice package which interfaces easily with polygons.

---

### Regridding

> We define regridding as

**[xarray-regrid](https://github.com/EXCITED-CO2/xarray-regrid)**. A simple package to regrid some data given some target grid for rectilinear grids.

**[xesmf](https://xesmf.readthedocs.io/en/stable/)**. A package to regrid some rectilinear AND curvilinear data given some target grid.

**[pyinterp](https://pangeo-pyinterp.readthedocs.io/en/latest/)**. A package to regrid rectilinear data and unstructured data to some target grid or coordinates.

---

### Masks

> Many times we need to define masks

**[regionmask](https://regionmask.readthedocs.io/en/stable/)**. A simple package to create masks given some polygon.

---
### Scale

> We often need to deal with a large amount of data which is more

**[Dask Ecosystem]()**.

**[xarray-beam](https://xarray-beam.readthedocs.io/en/latest/index.html)**.


---
### Misc.

**[pint-xarray](https://pint-xarray.readthedocs.io/en/stable/index.html)**. Dealing with units.



