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
