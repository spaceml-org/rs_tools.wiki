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


---

```python
def regrid_to_regular_grid(data_array, new_lon, new_lat):
    """
    Regrid xarray data to a new regular grid defined by longitude and latitude arrays.
    
    Parameters:
        data_array (xarray.DataArray): The input data array with longitude and latitude dimensions.
        new_lon (numpy.ndarray): 1-D array of new longitudes for the regular grid.
        new_lat (numpy.ndarray): 1-D array of new latitudes for the regular grid.
    
    Returns:
        xarray.DataArray: Regridded data array on the new regular grid.
    """
    regridded_data = data_array.interp(lon=new_lon, lat=new_lat, method='linear')
    return regridded_data

def interpolate_to_regular_grid(data_array, new_lon, new_lat, method='linear'):
    """
    Interpolate xarray data to a new regular grid defined by longitude and latitude arrays.
    
    Parameters:
        data_array (xarray.DataArray): The input data array with longitude and latitude dimensions.
        new_lon (numpy.ndarray): 1-D array of new longitudes for the regular grid.
        new_lat (numpy.ndarray): 1-D array of new latitudes for the regular grid.
        method (str, optional): Interpolation method. Can be 'linear', 'nearest', or 'cubic'.
                                Defaults to 'linear'.
    
    Returns:
        xarray.DataArray: Interpolated data array on the new regular grid.
    """
    # Create a meshgrid of new_lon and new_lat
    new_lon_grid, new_lat_grid = np.meshgrid(new_lon, new_lat)
    
    # Reshape the new lon and lat grids to 1-D arrays
    new_lon_flat = new_lon_grid.flatten()
    new_lat_flat = new_lat_grid.flatten()
    
    # Flatten the input data array's lon and lat values
    lon_flat = data_array.coords[data_array.dims[-1]].values.flatten()
    lat_flat = data_array.coords[data_array.dims[-2]].values.flatten()
    
    # Flatten the data values
    data_flat = data_array.values.flatten()
    
    # Perform the interpolation
    interpolated_data_flat = griddata((lon_flat, lat_flat), data_flat, (new_lon_flat, new_lat_flat), method=method)
    
    # Reshape the interpolated data back to a grid
    interpolated_data = interpolated_data_flat.reshape(new_lon_grid.shape)
    
    # Create a new DataArray with the interpolated data and coordinates
    interpolated_data_array = xr.DataArray(interpolated_data, coords={'lon': new_lon, 'lat': new_lat}, dims=('lat', 'lon'))
    
    return interpolated_data_array
```
