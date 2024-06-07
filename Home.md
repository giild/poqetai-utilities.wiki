![pocketai Icon](https://github.com/giild/poqetaiApp/blob/main/images/pocketai_256.png)
![pocketai lite Icon](https://github.com/giild/poqetaiApp/blob/main/images/pocketai-lite_256.png)

# Welcome to the poqetai-utilities

Python is most popular language for building machine learning models. We provide utilities for Tensorflow to make it easier for developers. A lot of boilerplate code is repetative and doesn't need to be written from scratch every time. Over time, we will generalize the scripts and keep improving them. Some of the scripts are hard coded to specific Tensorflow Datasets. ML frameworks move fast and breaking changes happen.

## Requirements

### Tensorflow / Keras

1. Tensorflow 2.9 or newer
2. Tensorflow Dataset 4.8 or newer
3. Keras 0.3.5 or newer
4. Numpy
5. Python 3.10 or newer
6. Tensorflow-deps for MacOS

#### Installation with Miniconda

1. Install Brew if you don't have it or have never heard of it. Go to https://brew.sh or follow the video below

[![Install homebrew](http://img.youtube.com/vi/p7hpi084Y_s/0.jpg)](https://www.youtube.com/watch?v=p7hpi084Y_s)

2. Watch this video to install miniconda

[![Install homebrew](http://img.youtube.com/vi/2Acht_5_HTo/0.jpg)](https://www.youtube.com/watch?v=2Acht_5_HTo)

3. run conda env create -f environment-mac-211.yml

### pyTorch

Future release

## Conda configuration

We recommend using Conda and virtual environments. There are example Conda configuration files for MacOS and Windows in the config folder. pocketai is a MacOS app, but we provide Windows configuration for convenience. If you need help installing Tensorflow on Apple Silicon Macbook, follow the youtube video in the link by Jeff Heaton

[![Apple Silicon Install](http://img.youtube.com/vi/o4-bI_iZKPA/0.jpg)](https://www.youtube.com/watch?v=o4-bI_iZKPA)

## Scripts

These scripts have been tested with python 3.10 and Tensorflow 2.10. If you're using a newer version, there might be bugs or compatibility issues. If you find a bug, please submit an issue ticket with the details. For detailed examples are in the samples page https://github.com/giild/poqetai-utilities/wiki/Tensorflow-Examples

### Tensorflow

* ActivationDetails.py - class encapsulates profile data for 1 record against 1 model. It's used by profiling scripts.

* JsonWriter.py - converts data to JSON format

* LayerActivation.py - class encapsulates the layer output with the layer metadata

* cifar10_rename_h5cpt.py - load HDF5 model, validate against training and test dataset and rename the file

* cifar10_rename_checkpoints.py - validates checkpoint files in a folder and renames them with accuracy and loss

* convert_keras_h5_to_json.py - reads a binary HDF5 model file and saves it in JSON format

* convert_keras_models.py - iterates over the files in a folder and converts HDF5 models to JSON format

* convert_keras_to_coreml.py - converts keras model to Apple's coreml format. To use this, you have to install Apple's coreml-tools

* convert_keras_to_coreml_wquant.py - converts keras model to coreml with quantization. To use this, you have to install coreml-tools

* convert_kerash5_to_pb.py - converts keras h5 model to pb format. Protocol buffer format is the other format tensorflow supports. It is a folder with the files for the model.

* extract_tfdataset.py - extracts binary tensorflow dataset to a folder with subfolders

* merge_checkpoint_model.py - load weight corrections created by Scarab and update HDF5 model with the changes

* profile_inference_cifar10.py - profile a model with Cifar10 dataset and save the layer output activations

* profile_inference_rps.py - profile a model with rockpaperscissors dataset and save the layer output activations

* prune_checkpoint_model.py - load weight corrections and prune layer weights by setting them to zero

**Note:  Tensorflow uses Keras. The keras team is planning to deprecate Keras and replace it with keras_core. When keras_core has matured and stabilized, the utilities will be updated to support the new API and model format.**

### pyTorch

Future release

## References

If you want to learn why quantizing models is desirable.

[![Quantizing Models](http://img.youtube.com/vi/TPcXVJ1VSRI/0.jpg)](https://www.youtube.com/watch?v=TPcXVJ1VSRI)

