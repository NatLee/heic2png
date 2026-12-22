<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NatLee/heic2png/main/docs/images/hero-dark.webp">
    <img src="https://raw.githubusercontent.com/NatLee/heic2png/main/docs/images/hero-light.webp" alt="heic2png: an iPhone HEIC photo goes in; heic2png -i photo.heic, HEIC2PNG('photo.heic').save() in Python, or a shell pipe converts it; out comes photo.png with every color kept (-q 100) or a smaller photo.jpg (-f jpg)">
  </picture>
</p>

[![Test](https://github.com/NatLee/heic2png/actions/workflows/test.yml/badge.svg)](https://github.com/NatLee/heic2png/actions/workflows/test.yml)
[![PyPI](https://img.shields.io/pypi/v/HEIC2PNG)](https://pypi.org/project/HEIC2PNG/)
[![Python](https://img.shields.io/pypi/pyversions/HEIC2PNG)](https://pypi.org/project/HEIC2PNG/)
[![License: MIT](https://img.shields.io/github/license/NatLee/heic2png)](https://github.com/NatLee/heic2png/blob/main/LICENSE)

Turn iPhone HEIC photos into PNG (or JPEG) from the command line or from Python.
`heic2png` converts a file and puts the result next to it, or works as a filter in a
shell pipe. Transparency is kept, and nothing needs compiling: it is a small wrapper around
[Pillow](https://python-pillow.org/) and [pillow-heif](https://github.com/bigcat88/pillow_heif)
that runs anywhere Python 3.8 or newer does.

## Install

```bash
pip install heic2png
```

## Quick start

```bash
heic2png -i photo.heic                       # writes photo.png next to photo.heic
heic2png -i photo.heic -q 100 -o full.png    # keeps every color (see below)
```

```python
from heic2png import HEIC2PNG

HEIC2PNG("photo.heic", quality=100).save()   # writes photo.png
```

It also works in a pipe: `cat photo.heic | heic2png -o photo.png`.

## About quality

The command uses **quality 80 by default**. For PNG output, any quality below 100 turns
the picture into a palette image of at most 256 colors (quality × 2.56). That roughly halves
the file size, but a photo loses color detail. Here is the same 2× crop of the sample photo
in `tests/`, converted both ways:

![Side-by-side crop: with -q 100 the ceiling lights stay yellow and the red sculpture is smooth; with the default -q 80 the lights turn grey and the red becomes grainy.](https://raw.githubusercontent.com/NatLee/heic2png/main/docs/images/quality-comparison.png)

| Command | Output | Colors | Size |
|---|---|---|---|
| (the original HEIC) | | | 2.4 MB |
| `heic2png -i photo.heic -q 100` | PNG | all 155,763 | 12.4 MB |
| `heic2png -i photo.heic` | PNG | 204 | 6.5 MB |
| `heic2png -i photo.heic -q 30` | PNG | 76 | 4.8 MB |
| `heic2png -i photo.heic -f jpg` | JPEG | all | 2.1 MB |

- **To keep every color, use `-q 100`.**
- **For a small file, use `-f jpg`.** JPEG keeps all colors and is smaller than any palette PNG
  for photos; for JPEG, `-q` is the usual JPEG quality.
- In Python, `HEIC2PNG(path)` keeps every color by default; pass `quality=` to reduce them.

## Documentation

| Page | What's in it |
|---|---|
| [Command line](https://github.com/NatLee/heic2png/blob/main/docs/usage.md) | Every option, which format you get, stdin and stdout |
| [Python API](https://github.com/NatLee/heic2png/blob/main/docs/python-api.md) | `HEIC2PNG` and its arguments, working with bytes |
| [Development](https://github.com/NatLee/heic2png/blob/main/docs/development.md) | Running the tests |

## Thanks

Built on [Pillow](https://python-pillow.org/) and
[pillow-heif](https://github.com/bigcat88/pillow_heif); colors are reduced with
[`Image.quantize()`](https://pillow.readthedocs.io/en/stable/reference/Image.html#PIL.Image.Image.quantize).
The package layout started from [example_pypi_package](https://github.com/tomchen/example_pypi_package).
The sample photo in `tests/` is Alexander Calder's *Flamingo* in Chicago.

MIT licensed.
