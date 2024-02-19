

```python
# create extra dimensions
da = da.assign(band=ds.band_id, time=ds.time)
```


## Libraries

## [`rioxarray`]()

* Simple example with `xarray` - [blog](https://www.theurbanist.com.au/2022/02/updated-how-to-create-an-xarray-dataset-from-scratch-reproject-and-save/)
* Example with GOES - [stackoverflow](https://gis.stackexchange.com/questions/349886/using-rioxarray-qgis-projection)


## [`Pyresample`]()

* Tutorial - [ipynb](https://github.com/pytroll/tutorial-satpy-half-day/blob/main/notebooks/04_resampling.ipynb)
* Example with `GOES,pyproj,pyresample,cartopy` - [ipynb](https://github.com/joaohenry23/GOES/blob/master/examples/v3.2/G16_IR__SRCYL_plot.ipynb)

