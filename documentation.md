

## Check rendered documentation from a PR

You can always check how the documentation changed in a PR renders on RTD. Go to the "check" section and click here:

![](https://user-images.githubusercontent.com/2482071/104243082-0855c680-542e-11eb-9169-0c2c7d5dec9f.png)

## Locally

We use ReadTheDocs with RST format. Below is the procedure for building the documentation locally:

Go into ivadomed's folder, activate ivadomed's virtual environment and install with the "docs" libraries:
```bash
pip install -e ".[docs]"
cd docs
make html
# Open page
open build/html/index.html 
```

