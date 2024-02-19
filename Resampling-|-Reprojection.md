

```python
# create extra dimensions
da = da.assign(band=ds.band_id, time=ds.time)
# select within time range
ds = ds.sel(time=ds.time.dt.hour.isin(range(0, 24, time_resolution_hours)))
# convert to numpy array
ds: np.ndarray = (
        ds.to_array(dim="variable").transpose("variable", "time", "latitude", "longitude").data
    )
# get nearest lat-lon index
def get_nearest_latlon_index(ds: xr.Dataset, lat: float, lon: float) -> tuple[float, float]:
    """Get the nearest index into lat/lon to the given lat/lon"""
    lat_index = np.abs(ds.latitude.data - lat).argmin()
    lon_index = np.abs(ds.longitude.data - lon).argmin()
    return lat_index, lon_index

lat_index, lon_index = get_nearest_latlon_index(ds, lat, lon)
    ds = ds.isel(
        latitude=slice(lat_index - image_size // 2, lat_index + image_size // 2),
        longitude=slice(lon_index - image_size // 2, lon_index + image_size // 2),
    )
```


## Libraries

## [`rioxarray`]()

* Simple example with `xarray` - [blog](https://www.theurbanist.com.au/2022/02/updated-how-to-create-an-xarray-dataset-from-scratch-reproject-and-save/)
* Example with GOES - [stackoverflow](https://gis.stackexchange.com/questions/349886/using-rioxarray-qgis-projection)


## [`Pyresample`]()

* Tutorial - [ipynb](https://github.com/pytroll/tutorial-satpy-half-day/blob/main/notebooks/04_resampling.ipynb)
* Example with `GOES,pyproj,pyresample,cartopy` - [ipynb](https://github.com/joaohenry23/GOES/blob/master/examples/v3.2/G16_IR__SRCYL_plot.ipynb)

