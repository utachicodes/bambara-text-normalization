# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- `remove_punctuation` now replaces separator punctuation with a space instead
  of deleting it, preventing word gluing (e.g. `ne ye,i ye` no longer becomes
  `ne yei ye`). Digit-internal decimal separators (`.` and `,` between digits)
  are preserved, and hyphen-minus deletion is kept for existing compound
  behavior.
- Corrected inconsistent project URLs across `pyproject.toml`, `README.md`, and
  `CONTRIBUTING.md`: GitHub URLs now point to
  `MALIBA-AI/bambara-text-normalization` (previously a shortened repo name in
  `pyproject.toml` and a personal-namespace clone/install URL in `README.md` /
  `CONTRIBUTING.md`), and the README PyPI badge now links to
  `pypi.org/project/bambara-text-normalizer/` (previously an unrelated PyPI
  project), matching the package name in `pyproject.toml` and the badge image.

### Added

- This `CHANGELOG.md`, referenced by `CONTRIBUTING.md` ("if available").

## [2.0.0]

- Current version declared in `pyproject.toml` and
  `src/bambara_normalizer/__init__.py`. Release history prior to this file was
  not reconstructed.
