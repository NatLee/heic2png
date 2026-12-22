[Back to the README](../README.md)

# Python API

```python
from heic2png import HEIC2PNG

converter = HEIC2PNG("photo.heic", quality=100)
converter.save()                                 # photo.png next to the input
converter.save("copy.png")                       # a path of your choice
converter.save("photo.jpg")                      # JPEG: the name decides
```

`HEIC2PNG(image_file_path="", quality=None, overwrite=False)` opens the image.

- `image_file_path`: a path (`str` or `Path`) to a `.heic`, `.jpg`, `.jpeg` or `.png` file,
  a binary file object such as `io.BytesIO`, or `""` to read stdin.
- `quality`: `None` (the default) keeps every color. 1–99 reduces PNG output to a palette of
  quality × 2.56 colors; 100 keeps every color. For JPEG output it is the JPEG quality
  (`None` means 95).
- `overwrite`: whether `save()` may replace an existing file.
- Raises `FileNotFoundError` for a missing file, `ValueError` for a bad quality or file type,
  and `OSError` if the data is not an image it can read.

`save(output_image_file_path=None, extension=None)` converts and writes the image, and
returns the path it wrote.

- `output_image_file_path`: where to write. If left out, the result goes next to the input
  file with the new extension, or to stdout when the input was stdin or a file object.
- `extension`: `".png"`, `".jpg"` or `".jpeg"` (the dot is optional). Left out, the format
  follows the file name, and PNG when it has no extension: the same rule as the command,
  see [Which format you get](usage.md#which-format-you-get).
- Raises `FileExistsError` if the file exists and `overwrite` is off, `ValueError` for an
  unsupported format or a file name of another format (such as `photo.heic`), and `OSError`
  if writing fails.

The opened Pillow image is available as `converter.image` if you need it.

Converting bytes you already have in memory, such as an upload:

```python
import io
from pathlib import Path
from heic2png import HEIC2PNG

data = Path("photo.heic").read_bytes()
HEIC2PNG(io.BytesIO(data), quality=100).save("upload.png")
```
