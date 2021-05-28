# Bash

## Bash Variables
In general, add prefix to variable names to help denote its type. For example:
  ~~~
path_input
path_seg
path_output
im_input
im_seg
im_label
  ~~~

## Usage
Please use Python's argparse. If you need to reformat the usage text in order to display a list of items within certain flags, use `formatter_class=argparse.RawDescriptionHelpFormatter`. When you do so, please make sure to add return carriage before reaching 100 characters. This is the establish minimum Terminal width when using Ivadomed.

## Flags
N.B. Rule: use "-" instead of "_" for separating words. E.g.: -init-mask

## If-Statements
On bash there are different ways to write if statements, with single square brackets or with double square brackets.

The preferred way to do it is with double square brackets. See the example below.
  ~~~
 foo="yes"
 if [[ $foo ]]; then
 
 fi
  ~~~
# Python

## Python Variables 
For iteration, use `i` followed by meaningful character. Example, if you loop across z, then call your iterative variable `iz`.

In general, add prefix to standard variable name to help clarify the content of the variable. For example:
  ~~~
path_*           string     "path_" prefix always refer to a DIRECTORY, e.g.: /users/john/data/. Example variable names: path_seg, path_output, path_data
file_*           string     "file_" prefix denotes file name only (NO EXTENSION, NO PATH). In a way similar to Python PurePath.stem
ext_*            string     "ext_" prefix stores the extension of the file/data, e.g.: nii.gz, similar to PurePath.suffix/suffixes
fname_*          string     This is equivalent of all three parts above: path+file+ext. E.g.: /users/john/data/my_file.nii.gz. AKA absolute path. 
ftmp_*           string     temporary file name with extension that is updated within the code. 
                                (E.g.: data.nii --> data_crop.nii --> data_crop_sub.nii)
im_*             object     "im_" prefix usually represent an 2D/3D image/data object: eg. im_input, im_seg, im_label
nii_*            object     "nii_" prefix represents nibabel image object, containing data. Eg: nii_phase, nii_segmentation
data_*           array      numpy array containing data of same object as its nii_* counterpart.  Eg: data_phase, data_segmentation
remove_tmp_file  int        defined by flag -r
  ~~~

## Classes
```python
class Param:
    def __init__(self):
        self.debug = 0
        self.remove_tmp_files = 1
        self.verbose = 1
```