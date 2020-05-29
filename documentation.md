We use ReadTheDocs with MarkDown format. Below is the procedure for building the documentation locally:

```bash
pip install sphinx
# install dependency for markdown
pip install recommonmark
# install theme
pip install sphinx_rtd_theme
# build documentation
cd docs
make html
```

- Documentation for using MarkDown with Sphinx: https://github.com/readthedocs/recommonmark