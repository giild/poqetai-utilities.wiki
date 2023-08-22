# Example commands for Tensorflow Utilities

## Convert_keras_h5_to_json.py

#### Command arguments:
1. input model filename
2. output model filename

python convert_keras_h5_to_json.py weights.01.h5 json_weights.01.json

## Convert_keras_models.py

#### Command arguments:
1. input directory
2. output directory

python convert_keras_models.py my_checkpoint_files json_checkpoint_files

## Convert_keras_to_coreml.py

#### Command arguments:
1. input model file
2. output filename
3. author
4. license
5. version of the model
6. short description

python convert_keras_to_coreml.py final_model.h5 final_model myname mit 1.0 "short description"

## Convert_keras_to_coreml_wquant.py
