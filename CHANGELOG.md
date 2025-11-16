# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2025-04-10

### Added
- Initial release of autospiski-list project
- `autolist_from_numbers.py`: Script for collecting numeric inputs (integers and floats) with 3-second timeout per entry
- `autolist_from_data.py`: Script for collecting any data type inputs (numbers, strings, symbols) with 3-second timeout per entry
- Timed input functionality using `inputimeout` library
- Automatic type detection and conversion for numeric inputs
- Error handling for invalid inputs and timeout scenarios
- User-friendly output display in list format `l = [...]`
- MIT License
- Comprehensive README with installation instructions, usage examples, and feature documentation
- `.gitignore` file for Python projects

### Features
- 3-second time limit for each data entry
- Intelligent type conversion for numeric values (integers and floats)
- Flexible data handling supporting both typed and string-only modes
- Graceful error handling without program crashes
- Clear user feedback for each input action

[Unreleased]: https://github.com/maxdavinci2022/autospiski-list-/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/maxdavinci2022/autospiski-list-/releases/tag/v1.0.0
