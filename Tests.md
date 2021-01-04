# Introduction

`Ivadomed` has two main types of tests:

1. **Unit Tests**
    - Unit tests typically test a small portion of code, such as a single function.
    - They test individual modules/functions in the `ivadomed` Python API, or isolated functions
      in CLI scripts (but not the full script).

2. **Functional Tests**
    - Functional tests aim to test a specific feature/outcome from the code.
    - Often multiple functions/scripts are involved.
    - We don't care about the implementation of each function, as long as the desired outcome is
      achieved.
    - The nomenclature is unfortunately confusing, since the use of the word `function` in
      `functional` testing refers to a purpose or outcome, as opposed to the word `function`
      used in unit testing, which refers to a single programmatic method.
    - We test `ivadomed`'s CLI scripts in full (as if called by a user).


# Writing Tests

Tests are run in parallel using the `pytest` command. The default configuration uses the `xdist` plugin to perform distributed testing (`num_workers == num_vcpu`). Tests are grouped by module for test functions and by class for test methods.

## General Recommendations

* Ensure your tests clean up after themselves, so that no new files are left behind. Ideally, the test data directory (`testing_data/`) should be left in the same state it was in prior to the test.
    * The built-in pytest fixture [`tmp_path`](https://docs.pytest.org/en/stable/reference.html#std-fixture-tmp_path) provides an place to output files that will take care of cleanup automatically.
* Use logging in tests (don't print).
* It is a good idea to test the `pass` case and the `fail` case as well.


### Unit Tests

- Should be located in `testing/unit_tests/`
- `testing/unit_tests/test_${module}.py`
- Unit tests should aim to be simple and specific.
- Unit tests should aim to avoid coupling/interdependence.
- Unit tests should not cause unexpected side effects (modify an input file, create unwanted artefacts on the filesystem, etc).
- It is preferable to generate input data instead of relying on external input data where possible. This avoids regressions caused by the external data changing without the test being updated.
- It is a good idea to [parameterize tests](https://docs.pytest.org/en/stable/parametrize.html).

### Functional Tests

* Should be located in `testing/functional_tests/`
* `testing/functional_tests/test_${script_to_test}.py`
* Should call the script using `script_to_test.main(args)` instead of using `subprocess`/`run`. This allows things like `pytest.raises` to be used if [checking for an expected exception.](https://docs.pytest.org/en/stable/assert.html#assertions-about-expected-exceptions)
* Shared initialization/setup logic should be implemented [in a fixture](https://docs.pytest.org/en/stable/fixture.html).
* Sets of `(input_data/expected_results)` can be passed to the functional test via [parameterization](https://docs.pytest.org/en/stable/parametrize.html).
* Should make a best effort at testing the main functionalities provided by the script.
* Should not call logic from another function/module. That would be a higher-level functional test (TBD where to put?)
