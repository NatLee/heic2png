[Back to the README](../README.md)

# Development

```bash
git clone https://github.com/NatLee/heic2png.git
cd heic2png
pip install -e ".[test]"   # the package plus pytest
pytest tests               # the tests only write to temporary folders
tox -e py                  # what CI runs: check-manifest + the tests
```

CI runs the tests on Python 3.8 to 3.14.
