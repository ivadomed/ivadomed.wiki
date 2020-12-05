⚠️
> ⚠️ This wiki page is copied from https://github.com/neuropoly/spinalcordtoolbox/wiki/Programming%3A-Tests#functional-tests-pytest, and needs to be updated to fit with ivadomed project.


# Introduction

Ivadomed has two main types of tests: 

1. **Unit tests** (`testing/test_${module}.py`)
    - They test individual modules/functions in the `spinalcordtoolbox` Python API, or isolated functions in CLI scripts (but not the full script).
    - Tests are written and run using `pytest`. 

> TO BE UPDATED: WE NEED TO ADD CLI TESTING
2. **Functional tests** (`unit_testing/cli/test_cli_${sct_function}.py`)
    - They test SCT's CLI scripts in full (as if called by a user). 
    - Tests are written and run using `pytest`, and use `sct_script.main()` to call the CLI script.
    - **Note:** Some tests in this folder are written with the `pytest_console_scripts` library. These provide backwards compatibility with the old/deprecated tests (`testing/` directory) that were written using the `sct_testing` method. New functional tests should **not** use this method.

Tests are run in parallel using the `pytest` command. The default configuration uses the `xdist` plugin to perform distributed testing (`num_workers == num_vcpu`). Tests are grouped by module for test functions and by class for test methods.

# Writing tests

## General recommendations

* Ensure your tests clean up after themselves, so that no new files are left behind. Ideally, the test data directory (`sct_testing_data/`) should be left in the same state it was in prior to the test. 
    * The built-in pytest fixture [`tmp_path`](https://docs.pytest.org/en/stable/reference.html#std-fixture-tmp_path) provides an place to output files that will take care of cleanup automatically.
* Use logging in tests (don't print).
* It is a good idea to test the `pass` case and the `fail` case as well.

### Unit tests

- Unit tests should aim to be simple and specific.
- Unit tests should aim to avoid coupling/interdependence.
- Unit tests should not cause unexpected side effects (modify an input file, create unwanted artefacts on the filesystem, etc).
- It is preferable to generate input data instead of relying on external input data where possible. This avoids regressions caused by the external data changing without the test being updated.
- It is a good idea to [parameterize tests](https://docs.pytest.org/en/stable/parametrize.html).

### Functional tests (pytest)

* Should be written in `unit_testing/cli/sct_cli_${sct_function}.py`
* Should call the script using `sct_function.main(args)` instead of using `subprocess`/`sct.run`. This allows things like `pytest.raises` to be used if [checking for an expected exception.](https://docs.pytest.org/en/stable/assert.html#assertions-about-expected-exceptions)
* Shared initialization/setup logic should be implemented [in a fixture](https://docs.pytest.org/en/stable/fixture.html).
* Sets of `(input_data/expected_results)` can be passed to the functional test via [parameterization](https://docs.pytest.org/en/stable/parametrize.html).
* Should make a best effort at testing the main functionalities provided by the `sct_function`.
* Should not call logic from another `sct_function`. That would be a higher-level functional test (TBD where to put? perhaps `unit_testing/meta/${meta_test_name}.py`?)
