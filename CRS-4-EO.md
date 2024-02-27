
**Conceptual**

We need an invertible transformation between the projection and the lat-lon coordinates.
- Lat-Lon -> Forward Transformation -> Projection
- Projection -> Inverse Transformation -> Lat-Lon

Fortunately for us, these invertible transformations are typically very simple, i.e., Affine Transformations.

To go from one projection A to another projection B need 2 transformations:
* Invertible Transform I
* Invertible Transform II

This is basically akin to having a common space which are the lat-lon coords to act as a bridge/liason between different projections.

Direction A to B:
- A -> T1 Inverse -> Lat-Lon
- Lat-Lon -> T2 Forward -> B


***

**Examples**

* Transform CRS1 to CRS2 using `pyproj` - [Blog](https://jingwen-z.github.io/how-to-convert-projected-coordinates-to-latitude-longitude-by-python/)
* Transform Coordinates from CRS1 to CRS2 using `cartopy` - [Cartopy Docs](https://scitools.org.uk/cartopy/docs/latest/reference/generated/cartopy.crs.CRS.html#cartopy.crs.CRS)
* Regular 2D Lat-Lon Coordinates to Affine Transform - [Georeader](https://github.com/spaceml-org/georeader/blob/main/georeader/geodataarray.py#L10)
* Calculate 2D Lat-Lon to bbox + transform - [Georeader](https://github.com/spaceml-org/georeader/blob/main/georeader/griddata.py#L77)
* Reproject Data - [GeoReader](https://github.com/spaceml-org/georeader/blob/main/georeader/griddata.py#L127)
* Georeference Image - [georeader](https://github.com/spaceml-org/georeader/blob/main/georeader/griddata.py#L184)
* pyresample quickie tutorial - [Pyresample](https://github.com/mitkin/pytroll-demo/blob/94d91c1e2e1581bf2cecd1b8316ec15a62e1ad48/notebooks/Pyresample.ipynb)
* SatPy, Resample and Zarr bulk save tutorial - [Example](https://github.com/ghiggi/LatentMODIS/blob/14322e80f75822a0ab115244aba54cfe5b3c99a9/1b_remap_MYD021km_L1B.py)
* BBox Utils (coords, shapely, arrays, initialization, resolution) - [Examples](https://github.com/ghiggi/LatentMODIS/blob/main/latentpy/utils_crs.py#L11)

**Utilities**

* Create a Reference Grid - [xarray.Coordinates](https://docs.xarray.dev/en/latest/generated/xarray.Coordinates.html)


**Tasks**

> This is inspired from [this issue](https://github.com/corteva/rioxarray/issues/209).

* Swath Image to Curvilinear Grid
* Curvilinear Grid to Rectilinear Grid
* Rectilinear Grid to Curvilinear Grid
* Grid to SWATH Image

**Examples**

* MODIS
* GOES 16
* Sentinel
* LANDSAT