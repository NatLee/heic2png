[Back to the README](../README.md)

# Command line

```text
usage: heic2png [-h] [-i INPUT_PATH] [-o OUTPUT_PATH] [-q QUALITY]
                [-f {png,jpg,jpeg}] [-w] [--quiet] [-v] [--version]
```

| Option | What it does | Default |
|---|---|---|
| `-i`<br>`--input-path` | Image to convert: `.heic`, `.jpg`, `.jpeg` or `.png` | read stdin |
| `-o`<br>`--output-path` | Where to write the result (stdout when reading stdin) | next to the input |
| `-q`<br>`--quality` | Quality from 1 to 100, see [About quality](../README.md#about-quality) | `80` |
| `-f`<br>`--format` | Output format: `png`, `jpg` or `jpeg` | from `-o`, else `png` |
| `-w`<br>`--overwrite` | Replace the output file if it exists | off |
| `--quiet` | Print errors only | off |
| `-v`<br>`--verbose` | Also print the settings used | off |
| `-h`<br>`--version` | Print the help or the version | |

### Which format you get

One rule decides the output format: `-f` if you give it, otherwise the extension of the
`-o` file name, otherwise PNG. The output is never HEIC, and a file name never claims another
format than what is inside.

| `-f` | `-o` | Output |
|---|---|---|
| | | PNG next to the input (`photo.png`), or on stdout |
| | `out.png`, `out.jpg`, `out.jpeg` | the format the name says |
| | `out` (no extension) | PNG |
| `jpg` | | JPEG next to the input (`photo.jpg`), or on stdout |
| `jpg` | `out.jpeg` or `out` | JPEG |
| `png` | `out.jpg` | error: the name says JPEG |
| any | `out.heic`, `out.webp`, `out.txt`, … | error: heic2png writes PNG or JPEG |

Errors here are usage errors (exit status 2), and nothing is written. Version 1.2.2 and
earlier wrote PNG data into `-o photo.jpg`; now that gives a real JPEG.

```bash
heic2png -i photo.heic -o out.png                   # pick the output path
heic2png -i photo.heic -f jpg                       # writes photo.jpg
for f in *.heic; do heic2png -i "$f" -q 100; done   # every .heic in the folder
heic2png -i photo.heic -w                           # photo.png exists now: -w replaces it
```

Progress messages and errors go to stderr. With `-v` you see what will happen:

```console
$ heic2png -i photo.heic -v
Converting image...
Conversion settings:
Input: photo.heic
Output: photo.png
Quality: 80
Format: png
Overwrite: False
Successfully saved converted image to: photo.png
```

The command exits with 0 on success, 1 when the conversion fails (for example
`heic2png: error: Input file not found: photo.heic`), 2 for invalid options and 130 on Ctrl+C.

## Pipes: stdin and stdout

Without `-i`, `heic2png` reads the image from stdin; without `-o`, it then writes to stdout.
In this mode it prints nothing except errors, so stdout carries only image data.

```bash
cat photo.heic | heic2png > photo.png      # pipe in, pipe out
heic2png < photo.heic > photo.png          # the same with redirects
cat photo.heic | heic2png -o copy.png      # pipe in, write a file
cat photo.heic | heic2png -f jpg -q 90 > photo.jpg

# straight from the web
curl -sL https://github.com/NatLee/heic2png/raw/main/tests/calder-flamingo.heic \
  | heic2png -q 100 > flamingo.png
```
