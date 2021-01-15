# Unofficial Coding Style Guide (work in progress)

## API code
- API code should live in `ivadomed/ivadomed`.
- Application code (code using the API) should preferably live in `ivadomed/`. For example, sample scripts should be in `ivadomed/scripts/`.
- API code should be modularized properly. For example, a small module `simple_module` could be self-contained in `ivadomed/ivadomed/simple_module.py` whereas a larger, more complex module could be split in multiple files such ass `ivadomed/ivadomed/compled_module/part_1.py` and `ivadomed/ivadomed/compled_module/part_2.py`, etc.
- Application code imports API code via `from ivadomed.example_module import stuff`
- API code should not import application code! API code can import other local modules using `from ivadomed.example_module import stuff`. Relative imports should be avoided (https://www.python.org/dev/peps/pep-0008/#imports).
- API code should not print to the terminal. Use logging instead.
- API code should avoid modifying the user's environment. For example don't use `chdir()`.
- API code responsible for processing/computation logic should avoid creating/deleting files or perform other unrelated IO stuff.

  Example: an API function responsible for converting an image from `format_a` to `format_b`. The function signature should be `convert_image_from_a_to_b(img: AImage) -> BImage`. The function accepts and image of type `AImage` and returns an image of type `BImage`. Since its responsibility lies in the conversion logic, it should not take `paths` or `filenames` as arguments nor create the converted image on disk. The class implementing `AImage` and `BImage` should have a function `save(path: str)` to save the image to disk
- API code should stay generic and accept/return low-level objects. For example, API functions should take Images instead of paths to images (see point above).

## Usage
Please use Python's argparse. If you need to reformat the usage text in order to display a list of items within certain flags, use `formatter_class=argparse.RawDescriptionHelpFormatter`. When you do so, please make sure to add return carriage before reaching 100 characters. This is the establish minimum Terminal width when using SCT.

## Flags
N.B. Rule: use "-" instead of "_" for separating words. E.g.: -init-mask

## Variables 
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

### Bash Variables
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
  ~~~
class Param:
    def __init__(self):
        self.debug = 0
        self.remove_tmp_files = 1
        self.verbose = 1
  ~~~

## If-Statements
On bash there are different ways to write if statements, with single square brackets or with double square brackets.

The preferred way to do it is with double square brackets. See the example below.
  ~~~
 foo="yes"
 if [[ $foo ]]; then
 
 fi
  ~~~