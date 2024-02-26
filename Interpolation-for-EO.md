In general, we often need to interpolate data because of various reasons. For example, we may have some messy *unstructured* data structure which are basically point clouds with arbitrary and we want to move them to a *structured* data structure.

---
### **Resources**:


**Guides**

* [Introduction to Interpolation](https://www.neonscience.org/resources/learning-hub/tutorials/spatial-interpolation-basics)
* [NCAR Regridding Guide](https://climatedataguide.ucar.edu/climate-tools/regridding-overview)

**Packages**

* [PyInterp](https://pangeo-pyinterp.readthedocs.io/en/latest/)
* [xESMF](https://xesmf.readthedocs.io/en/stable/)
* [pyresample](https://pyresample.readthedocs.io/en/latest/)
* [geotiepoints](https://python-geotiepoints.readthedocs.io/en/latest/)

**Tutorials**

* Comparison of Interpolation Methods - xarray, pyinterp, xegrid, scipy - [Notebook](https://github.com/GeospatialGeeks/Py4Geo/blob/master/Regridding%20and%20Spatial%20Interpolation%20in%20Python.ipynb)

---
### **Typical Workflow**

1. Get Point Clouds
2. Coordinate + Data Transformation
3. Convert to a structured dataset
4. Convert to a regular dataset
5. Profit...

---
### **Related Terminology**

**Resampling**. Moving data to a higher or lower resolution.

**Regridding**. Moving data from one grid resolution/composition to different one.
