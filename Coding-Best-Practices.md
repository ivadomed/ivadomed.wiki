# Unofficial Coding Style Guide (work in progress)

## API code
- API code should live in `ivadomed/ivadomed`.
- Application code (code using the API) should preferably live in `ivadomed/`. For example, sample scripts should be in `ivadomed/scripts/`.
- API code should be modularized properly. For example, a small module `simple_module` could be self-contained in `ivadomed/ivadomed/simple_module.py` whereas a larger, more complex module could be split in multiple files such as `ivadomed/ivadomed/compled_module/part_1.py` and `ivadomed/ivadomed/compled_module/part_2.py`, etc.
- Application code imports API code via `from ivadomed.example_module import stuff`
- API code should not import application code! API code can import other local modules using `from ivadomed.example_module import stuff`. Relative imports should be avoided (https://www.python.org/dev/peps/pep-0008/#imports).
- API code should not print to the terminal. Use [logging](https://docs.python.org/3/library/logging.html) instead.
- API code should avoid modifying the user's environment. For example don't use `chdir()`.
- API code responsible for processing/computation logic should avoid creating/deleting files or perform other unrelated IO stuff.

  Example: an API function responsible for converting an image from `format_a` to `format_b`. The function signature should be `convert_image_from_a_to_b(img: AImage) -> BImage`. The function accepts and image of type `AImage` and returns an image of type `BImage`. Since its responsibility lies in the conversion logic, it should not take `paths` or `filenames` as arguments nor create the converted image on disk. The class implementing `AImage` and `BImage` should have a function `save(path: str)` to save the image to disk
- API code should stay generic and accept/return low-level objects. For example, API functions should take Images instead of paths to images (see point above).

## Tips
* If using labmda expression, make sure the logic is VERY clear to novice. 
* Aim to write dumb, easy to follow, intention clear simple code that work together to do wonderful things. 
* Try to keep functions/methods/class short, not in terms of complicated one liner, elegant lambda expression, but in using more higher level functions that human with limited cognitive capacity (such as outside [Ballmer's peak](https://xkcd.com/323/)) can follow easily and call each other to work together.
* Do not try to outsmart yourself because we are getter dumber daily, not smarter (calculated as: known knowledge / knowledge you aware of) and whatever cool tricks YOU try to pull NOW will stump future YOU into masochistic submissions of week long struggle trying to understand what you did before.    

