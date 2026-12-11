# Development

Use Python 3.11 or later. From the repository root, install the solver, web app and test dependencies in a virtual environment.

```sh
python -m pip install -e 'cow-finder[web,dev]'
python -m pytest cow-finder/tests -q -p no:cacheprovider
```

GitHub Actions runs this suite on Python 3.11 and 3.14. The golden fixture solves to 31 verified matches on a 32-by-20 grid. Keep the independent pixel verification and uncertainty reporting when changing the solver.

To capture the phone page, run `cowfinder-web` on loopback, open it in a browser with a phone-sized viewport and upload `cow-finder/tests/golden_photo.jpg`. Capture the page when the count and direction totals are visible.
