## 0.3.0

* [BREAKING] upgrade `qs-codec` requirement from `>=1.5.0, <2.0.0` to `>=2.0.0, <3.0.0` (aligns query decoding and encoding with Node `qs` `6.17.2`, including literal `,` separators under `ListFormat.COMMA` while keeping commas inside scalar values percent-encoded as `%2C`)
* [CHORE] add Python `3.15` / `3.15t` and PyPy `3.12` test matrix coverage and pin Python `3.8` / `3.9` CI jobs to `ubuntu-24.04`

## 0.2.2

* [CHORE] add free-threaded CPython 3.14t tox and GitHub Actions coverage
* [CHORE] add non-blocking free-threaded CPython 3.13t GitHub Actions coverage
* [CHORE] advertise free-threaded Python support in package metadata

## 0.2.1

* [CHORE] pin mypy<1.19 on PyPy to avoid new `librt` build failures while keeping newer mypy on CPython

## 0.2.0

* [CHORE] re-instate Python 3.8 support
* [CHORE] add Python 3.14 support
* [CHORE] add PyPy 3.8 to 3.11 support
* [CHORE] update dependencies

## 0.1.2

* [DOCS] add Sphinx documentation

## 0.1.1

* [CHORE] limit httpx to `>=0.28.1, <1.0.0`

## 0.1.0

* [CHORE] initial release
