The `automate_training.py` script enables training and evaluation of models in parallel on multiple GPUs, which is useful for hyperparameter optimization or comparing different network architectures. It uses the same config file as training / evaluating a regular ivadomed model. Instead of specifying a single GPU in the config file, multiple GPUs can be used and declared as an array :

`gpu = [1,2,3,4]`

Then, the script is called, with the config file path as an input :

`python dev/automate_training.py -c config.json -n number_of_iterations`

This runs `n` iterations of training and validation. To also evaluate the model on the test set, add the flag `--run-test`. It saves the results in `detailled_results.csv`, which can then be used to compute statistics (average, standard deviation for each model and p-values for each pair of models) using `compare_models.py` : 

`python dev/compare_models.py -df results.csv -n number_of_iterations --test-set`

The p-value is the result of a two-sided student T-test computed for each pair of models.