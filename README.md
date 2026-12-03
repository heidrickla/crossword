# crossword

Photo of a "find the COW" word-search puzzle in, verified answers out.

![The phone page after solving the golden test photo: 31 COWs counted by direction, hits drawn over the photo](cow-finder/docs/screenshot.png)

The repository holds one project, [cow-finder](cow-finder/), which segments and classifies every glyph, reconstructs the grid, searches all eight directions and re-verifies every hit from raw pixels.

## Install and run

```
cd cow-finder
pip install -e ".[web]"
cowfinder tests/golden_photo.jpg --out annotated.png --strips strips.png
cowfinder-web                                   # phone page on http://127.0.0.1:8420
```

The example prints the rotation, the reconstructed grid and `COW: 31 found` with the count per direction, then writes the annotated image and the per-hit crop strips.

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
| Contributing | run `python -m pytest tests/` from `cow-finder` before and after a change; the golden test must stay green |
| License | [MIT](LICENSE) |
