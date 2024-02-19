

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

***
Plot a map where you highlight a country or region

```Python

        # Create the figure and axes with PlateCarree projection
        ax_low = plt.axes(projection=ccrs.PlateCarree())

        # Plot coastlines
        ax_low.coastlines()

        # Plot country boundaries for Brazil with thicker lines
        brazil = cfeature.NaturalEarthFeature(
            category='cultural',
            name='admin_1_states_provinces_lines',
            scale='50m',
            facecolor='none',
            edgecolor='white',  # Change the edge color to white
            linewidth=0.5       # Increase the linewidth to make it thicker
        )
        ax_low.add_feature(brazil)

        # Plot country boundaries for other countries with thinner lines
        other_countries = cfeature.NaturalEarthFeature(
            category='cultural',
            name='admin_0_countries',
            scale='50m',
            facecolor='none',
            edgecolor='white',    # Use grey color for other countries
            linewidth=0.7        # Use thinner lines for other countries
        )
        ax_low.add_feature(other_countries)

        # Plot your data on the map
        data.isel(time=time).plot(ax=ax_low, transform=ccrs.PlateCarree(), vmin=vmin, vmax=vmax, cmap=cmap)

        # Add gridlines and labels with grey color
        gl = ax_low.gridlines(draw_labels=True, color='grey', linewidth=0.3)

        # Show the plot
        plt.show()

```

## Libraries

## [`rioxarray`]()

* Simple example with `xarray` - [blog](https://www.theurbanist.com.au/2022/02/updated-how-to-create-an-xarray-dataset-from-scratch-reproject-and-save/)
* Example with GOES - [stackoverflow](https://gis.stackexchange.com/questions/349886/using-rioxarray-qgis-projection)


## [`Pyresample`]()

* Tutorial - [ipynb](https://github.com/pytroll/tutorial-satpy-half-day/blob/main/notebooks/04_resampling.ipynb)
* Example with `GOES,pyproj,pyresample,cartopy` - [ipynb](https://github.com/joaohenry23/GOES/blob/master/examples/v3.2/G16_IR__SRCYL_plot.ipynb)

