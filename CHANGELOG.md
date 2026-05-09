# Changelog

All notable changes to this project will be documented in this file.

## [2.0.0] - 2026-05-02

### Added

- GUI application using Tkinter / ttkbootstrap
- CLI mode with `-o`, `-t`, and `-q` options
- Per-session log files in `keylogs/` with start/end timestamps
- Live statistics panel (keys captured, duration, lines recorded)

### Changed

- Refactored keylogging logic into `KeyloggerEngine`
- Added centralized configuration file handling

### Security / Legal

- Clarified ethical and legal use warnings in README and code docstrings