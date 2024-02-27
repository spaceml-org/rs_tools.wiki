
**Concepts**

* Datasets (GeoData and Non-Geo)
* Transforms
* DataLoaders
* DataModules

## Datasets

### GeoDatasets

These are datasets which are geoscience oriented. In many cases, this means datasets which keep track of data and meta-data.

- TorchGeo - [Quickie Tutorial](https://github.com/AMergy/intro2torchgeo/blob/main/notebooks/1_data_exploration.ipynb)
- Raster-Vision

### Non-GeoDatasets

These include all data types that we typically use in many standard ML scenarios. These include images for discrete data and numpy arrays for continuous data.

- Framework Agnostic - [mlx-data](https://github.com/ml-explore/mlx-data)
- PyTorch - [Torch.utils.data](https://pytorch.org/docs/stable/data.html)
- TensorFlow - [TensorFlow-Datasets](https://www.tensorflow.org/datasets)

***
## Transforms

These are transformations that happen on-the-fly as we load each item of our datasets. There is a lot

- Framework Agnostic (Numpy) - [Albumentations](https://albumentations.ai/)
- PyTorch - [TorchVision](https://pytorch.org/vision/stable/io.html#images) is probably the most well known library for transformations.
- Keras - [Keras Preprocessing Layers](https://keras.io/api/layers/preprocessing_layers/) | [KerasCV](https://keras.io/api/keras_cv/)
- TensorFlow 
- Jax - [PIX](https://dm-pix.readthedocs.io/en/latest/)


