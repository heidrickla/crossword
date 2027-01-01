# crossword

Photo of a "find the COW" word-search puzzle in, verified answers out.

![The phone page after solving the golden test photo: 31 COWs counted by direction, hits drawn over the photo](cow-finder/docs/screenshot.png)

The repository holds one project, [cow-finder](cow-finder/), which segments and classifies every glyph, reconstructs the grid, searches all eight directions and re-verifies every hit from raw pixels.

## Install and run

```sh
python -m pip install './cow-finder[web]'
cowfinder cow-finder/tests/golden_photo.jpg --out annotated.png --strips strips.png
cowfinder-web
```

Run these commands from the repository root in a Python virtual environment. The example prints the rotation, reconstructed grid and a count of 31, then writes the annotated image and the per-hit crop strips. Open `http://127.0.0.1:8420` and choose the same photo to see the hits appear over the image.

The phone page accepts a photo from the camera or photo library. You can select the search word, directions and rotation before solving. The page reports uncertain hits separately, so the main count includes only verified matches.

## Examples

The example image is a regression fixture. With all eight directions enabled, the expected result is **31 verified COWs**, across a reconstructed 32 × 20 grid. The directional count is nine rightward, one leftward, six downward, ten down-and-right and five down-and-left; the solver detects rotation automatically.

To look only along rows, or to override the detected orientation, use:

```sh
cowfinder cow-finder/tests/golden_photo.jpg --directions horizontal --out horizontal.png
cowfinder cow-finder/tests/golden_photo.jpg --rotate 180 --out upright.png
```

The annotated image marks locations on the source photo. Crop strips let you examine each hit individually. The printed grid is reconstructed from glyph positions, not an OCR text guess. The CLI does not require the web extra.

## Features

- Classifies supported glyphs geometrically, including backward-C and upside-down-W decoys, without an OCR dependency.
- Detects rotation, reconstructs the grid under perspective tilt and independently verifies each candidate from the pixels.
- Supports different words composed of the available glyphs (C, O, W, D and M), and all directions, horizontal in both directions, or rightward only.
- Offers an on-device browser interface for selecting a local image or taking a photo. The photo appears as a preview before the upload begins; streaming progress and canvas overlays update as verified hits arrive.
- Keeps uncertain glyphs and hits separate rather than guessing. A photo that cannot be processed returns an error on the page.

The web server binds to loopback by default. Use only a trusted network if you configure it to serve another device, and avoid uploading photographs containing private information. The detailed [phone and service guide](cow-finder/README.md#from-a-phone) explains its server options.

## Requirements

| Need | Version |
|---|---|
| Python | 3.11 or newer |
| Solver core | `opencv-python-headless`, `numpy` |
| Phone page (`web` extra) | `flask`, `waitress` |
| Tests (`dev` extra) | `pytest` |

## Documentation

| Topic | Where |
|---|---|
| Usage, options, phone page, service unit | [cow-finder/README.md](cow-finder/README.md) |
| Design, failure modes, coordinate cheat sheet | [cow-finder/docs/SPEC.md](cow-finder/docs/SPEC.md) |
| Contributing | [Development](docs/development.md) |
| License | [MIT](LICENSE) |

If the shell cannot find `cowfinder`, activate the virtual environment where you ran pip and try again.
