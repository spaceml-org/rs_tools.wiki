Recall the *general* pipeline process for EO data: patching. Patching is when we take a subset of a fixed size from a larger scene or AOI.  In general, there are two ways to do the patching process. 1) you can pre-patch your data and then save it to a file or 2) you can patch on the fly using a custom dataset.


##  **Option I**: *Pre-Patching*

> In this case, we will pre-chip the images to have consistent chipped datasets. Some advantages to this method is that we are free to choose the data structure of choice to save. This will allow flexibility for when people create their custom datasets provided they are simple data structures like `.tif`, `.png` or `numpy` arrays. In addition, the user will not have to worry about making patches.


**Operations**
- Load Analysis-Ready Data
- Initialize Normalizer
- Pre-Patching
- Save ML-Ready Data
- Save Normalizer


**PsuedoCode**
```python
# select analysis-ready files and load data
analysis_ready_files: List[str] = …
ds: Dataset = load_dataset(analysis_ready_files)

# calculate transformation parameters
transform_params: Dict = calculate_transform_params(ds, **params)
save_normalizer(…, transform_params)

# define patcher and patch parameters
patch_size: Dict = dict(lon=256, lat=256)
stride: Dict = dict(lon=64, lat=64)
patcher: Patcher = Patcher(patch_size, stride)

# save patches to ML Ready Bucket
file_path: Path = Path(…)
save_name_id: str = …
num_workers: int = …
save_patches(patcher, num_workers, file_path, save_name_id)
```

