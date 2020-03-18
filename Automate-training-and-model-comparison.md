Instead of specifying a single GPU in the config file, multiple GPUs can be used and declared as an array :

`gpu = [1,2,3,4]`

`python dev/automate_training.py -c path/to/config.json -n number_of_iterations --all-combin`