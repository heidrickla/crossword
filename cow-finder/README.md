# cow-finder

Photo of a "find the COW" word-search puzzle in, verified answers out.

![The phone page after solving the golden test photo](docs/screenshot.png)

It segments and geometrically classifies every glyph (C, O, W plus decoys Ɔ/M), auto-detects page rotation, reconstructs the grid under perspective tilt, searches all 8 directions, independently re-verifies every hit from raw pixels, and emits an annotated image plus per-hit crop strips.

## Install and run

```
pip install -e ".[web]"      # from this directory; leave out [web] for the CLI alone
cowfinder photo.jpg --out annotated.png --strips strips.png
```

`python -m cowfinder.cli` runs the same command. Python 3.11 or newer.

| Option | Values |
|---|---|
| `--word` | letters the classifier can emit: C, D, O, W, M (D is the backwards-C decoy, M the upside-down W); default `COW` |
| `--directions` | `all` (default), `horizontal` (both ways along a row), `forward` (rightward only) |
| `--rotate` | `auto` (default), `0`, `90`, `180`, `270`: overrides orientation detection |
| `--out` | annotated image path |
| `--strips` | per-hit crop strip image path |

## From a phone

```
cowfinder-web                           # http://127.0.0.1:8420
cowfinder-web --host 0.0.0.0 --port 80  # what the service unit runs
```

| Part | Behavior |
|---|---|
| Page | A single page with Take photo (`capture="environment"`, so Android opens the camera) and Choose photo, plus word, directions and rotation selectors |
| Preview | Your photo appears immediately, before a byte is uploaded |
| `POST /solve/stream` | Newline-delimited JSON as the work happens: a stage per step (reading, orienting, segmenting, classifying, gridding, searching, verifying), then the upright image, then one event per hit, then a summary |
| Overlay | Drawn client-side on a canvas over the photo, colored by direction, with the counter climbing as hits land |
| Unreadable glyphs | Hits resting on one are reported separately and never counted |
| `POST /solve` | One JSON blob with the counts, the grid and a flattened annotated image, for non-interactive use; a test asserts both endpoints agree |
| Binding | Loopback unless `--host` says otherwise; unexpected errors reach the client as a fixed sentence and the detail stays in the log |

The solver core stays `opencv` plus `numpy`, so the CLI and the golden test never depend on a web stack. Use port 80 when a phone reaches the service over a VPN. To run as a service, see `deploy/cowfinder-web.service`.

## Design constraints

- [docs/SPEC.md](docs/SPEC.md) is the design document. It records the failure modes that were hit and fixed (OCR unusability, the 180° orientation trap, row merge under tilt, global x-clustering collapse, coordinate-transform off-by-ones); a simplification it warns against stays out.
- The golden test: `tests/golden_photo.jpg` yields 31 COWs (9→ 1← 6↓ 10↘ 5↙) on a 32×20 grid with rotation 180 auto-detected. A change that alters this is a regression unless the golden answer itself is shown wrong.
- The independent re-verification pass (`verify.reverify`) and the `?` uncertainty channel stay: ambiguity is reported, never guessed away.
- No OCR dependency: classification is geometric (the spec says why).
- One canonical coordinate space (the upright image), reached as early as possible.
- New capabilities (other words, other decoy alphabets, batch mode) are additive options; the default behavior stays golden-test-stable.

## Tests

```
pip install -e ".[web,dev]"
python -m pytest tests/
```

## License

[MIT](../LICENSE)
