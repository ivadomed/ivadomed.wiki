The `automate_training.py` script enables training and evaluation of models in parallel on multiple GPUs, which is useful for hyperparameter optimization or comparing different network architectures. It uses the same config file as training / evaluating a regular ivadomed model. Instead of specifying a single GPU in the config file, multiple GPUs can be used and declared as an array :

`gpu = [1,2,3,4]`

Then, the script is called, with the config file as an input :

`python dev/automate_training.py -c path/to/config.json -n number_of_iterations --run-test`

It saves the results in `detailled_results.csv`, which can then be used to compute statistics (average, standard deviation for each model and p-values for each pair of models) using `compare_models.py` : 

`python dev/compare_models.py -df path/to/results.csv -n number_of_iterations --test-set`