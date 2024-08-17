# Example commands for Tensorflow Utilities

## cifar10_rename_checkpoints.py

#### Command arguments:
1. input directory

python cifar10_rename_checkpoints.py ./checkpoints/hdf5

#### Usage

Iterates over checkpoint files in a folder to rename them with accuracy and loss. If your checkpoint files don't have the accuracy or loss in the filename, look at the script to write your own custom script.

## cifar10_rename_h5cpt.py

#### Command arguments:
1. input filename

python cifar10_rename_h5cpt.py ./checkpoints/hdf5/weights.01.h5

#### Usage

Runs validation on the training and test dataset first and then renames the file with accuracy and loss.

## Convert_keras_h5_to_json.py

#### Command arguments:
1. input model filename
2. output model filename

python convert_keras_h5_to_json.py weights.01.h5 json_weights.01.json

#### Usage

Loads Tensorflow HDF5 model and converts it to JSON format. This makes it so you can read it from any programming language or platform without having to worry if Google supports it or not.

## Convert_keras_models.py

#### Command arguments:
1. input directory
2. output directory

python convert_keras_models.py my_checkpoint_files json_checkpoint_files

#### Usage

Scans the files in a folder for .h5 and converts them all to JSON format.

## Convert_keras_to_coreml.py

#### Command arguments:
1. input model file
2. output filename
3. author
4. license
5. version of the model
6. short description

python convert_keras_to_coreml.py final_model.h5 final_model "john doe" mit 1.0 "short description"

The script uses shape (1,300,300,3) for the input. If your model takes a different shape for input, you'll need to change line 28 to match.

#### Usage

When you want to use the model from Swift language with Apple's CoreML, you need to convert the model. The script will open the h5 file and convert it to coreml format without quantization.

## Convert_keras_to_coreml_wquant.py

#### Command arguments:
1. input model file
2. output filename
3. author
4. license
5. version of the model
6. short description

python convert_keras_to_coreml_wquant.py final_model.h5 final_model "john doe" mit 1.0 "short description"

The script uses shape 1,300,300,3 for the input. If your model takes a different shape for input, you will need to change line 28 so it matches.

#### Usage

When you want to use the model from Swift language with Apple's CoreML, you need to convert the model. The script will open the h5 file and convert it to coreml format with quantization.

## Convert_kerash5_to_pb.py

#### Command arguments:
1. input filename

python convert_kerash5_to_pb.py my_checkpointmodel.h5

#### Usage

Converts a HDF5 model file to protocol buffer format. Quick and easy utility to avoid writing boilerplate code.

## Extract_tfdataset.py

#### Command arguments:
1. tensorflow dataset name
2. ourput directory

python extract_tfdataset.py cifar10 ~/tensorflow_datasets/cifar10_unpacked

Script assumes the dataset is in Tensorflow Dataset format.

#### Usage

If you want to browse the test data from pocket ai, it needs to be on your local drive. If the data is already in folder format, you don't need to run the script. If the dataset is in tensorflow dataset binary format, you'll need to extract the images.

## Modify_checkpoint_model.py

#### Command arguments:
1. keras model
2. weight changes
3. name to save modified model

python modify_checkpoint_model.py my_checkpoint_model.h5 weight_changes.json my_modified_model.h5

#### Usage

Update a h5 model with the changes calculated by pocket ai. This produces a new version with modified weights that you can use to validate or continue training.

## Profile_inference_cifar10.py

#### Command arguments:
1. model file
2. record name
3. output result filename
4. epoch

python profile_inference_cifar10.py weights.10.h5 test04747 cifar10_e10_test04747_inf.json 10

#### Usage

Example shows how to profile models trained with Cifar10 dataset. It loads a model, cifar10 dataset, finds the image, runs predict and saves the layer output to a JSON file. The profile makes it easier to visualize how different images activate the layers.

## Profile_inference_rps.py

#### Command arguments:
1. model file
2. record name
3. output result filename
4. epoch

python profile_inference_rps.py weights.15.h5 rps_e15_01_inf.json 15

#### Usage

Example shows how to profile models trained with rockpaperscissor dataset. It loads a model, rockpaperscissor dataset, finds the image, runs predict and saves the layer output to a JSON file. The profile makes it easier to visualize how different images activate the layers.

## Prune_checkpoint_model.py

#### Command arguments:
1. keras model
2. weight changes

python prune_checkpoint_model.py final_model.h5 weight_changes.json

#### Usage

Loads tensorflow H5 model, updates the weights and saves a new version with the corrections. This makes it easier to debug regressions and identify which layer weights are more important.