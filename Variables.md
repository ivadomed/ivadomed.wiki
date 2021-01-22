# Bash

## Bash Variables
In general, add suffix (not prefix) to standard variable names. For example:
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

In general, add suffix (not prefix) to standard variable names. For example:
  ~~~
path_input
path_seg
path_output
im_input
im_seg
im_label
  ~~~

## Classes
```python
class Param:
    def __init__(self):
        self.debug = 0
        self.remove_tmp_files = 1
        self.verbose = 1
```