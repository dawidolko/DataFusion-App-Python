# Changelog

What changed for the people who use the project. Versions follow [SemVer](https://semver.org).

## 1.2 (2026-12-26)

New pictures for shared links and a working link to the Docker notes.

- The README shows the logo of the project at the top.
- The link to the Docker notes on the site opens the file on GitHub; it led to a page that is not there.
- Shared links have a new picture: the page itself above a band with the logo, the name and the address.

## 1.1 (2026-12-07)

DataFusion moves to FreeSimpleGUI, runs in Docker, and its project page gets faster fonts and SEO and accessibility fixes.

### Highlights
- GUI moved from proprietary PySimpleGUI 5 to FreeSimpleGUI.
- Docker setup with build and run instructions.
- Project page: swap-enabled WOFF2 font subsets, lighter screenshots, SEO and accessibility fixes.
- robots.txt and a sitemap.

### Added
- Docker setup with build and run instructions.
- robots.txt, a sitemap and the Search Console verification file.
- Demo video in the README.

### Changed
- Theme fonts replaced with swap-enabled WOFF2 subsets; lighter screenshots.
- README rewritten in the shared format; code comments in English.

### Fixed
- PySimpleGUI 5 replaced with FreeSimpleGUI.
- Wide tables on the project page scroll by keyboard.

**Live demo:** https://datafusion.dawidolko.pl/

**Full changelog:** https://github.com/dawidolko/DataFusion-App-Python/compare/ver1.0...ver1.1

## 1.0 (2026-02-15)

First release of DataFusion, a desktop app for loading, previewing and charting data, built for the Data Warehousing course.

### Highlights
- Load your own CSV files with header detection.
- Change column types between numeric and text.
- Charts with value labels and column selectors.
- Data preview in modal windows and scrollable tables.

### Added
- CSV loading with header detection and type conversion.
- Dropdown column selectors and value labels on every chart type.
- Documentation and screenshots of the app.

### Changed
- Window sizes, tables and scrolling reworked; fixed application size.
- Modal data previews and chart appearance improved.

### Fixed
- Value swapping, table display and button visibility.

**Live demo:** https://datafusion.dawidolko.pl/

**Full changelog:** https://github.com/dawidolko/DataFusion-App-Python/commits/ver1.0
