# PyPNM

Pure Python module for PPM and PGM image files reading, displaying, and writing.

## Version

[PyPNM Main version](https://github.com/Dnyarri/PyPNM/), compatible with Python 3.11 and above.

## History

Current versioning for this branch is MAINVERSION.MMsinceJan2024.DD.312 (*i.e.*, \*.13 is Jan 2025, \*.25 is Jan 2026, 2.30.12.312 is "Version 2 update 12 June 2026, for Python 3.11 and above", *etc.*)

### Version 3

| Version | Date | Major changes |
| :---- | :---- | :---- |
| 3.37.1.314 | 1 Jan 2027 | More systematic free-threading environment detection and reporting to host. |
| 3.34.24.314 | 24 Oct 2026 | Multithreading added to `list2bin` function. Speed became proportional to CPU cores number when run under free-threaded Python. |

### Version 2

| Version | Major changes |
| :--- | :--- |
| 2.33.3.312 | Shortening main format selection tree, some tuple export optimization for P1 and P4. |
| 2.30.12.312 | Beside representing image as `list(list(list(int)))`, two more structures added: `list(list(tuple(int)))` and `tuple(tuple(tuple(int)))`, controlled by `tuplevel` parameter. |
| 2.26.27.312 | Minor changes to chessboard rendering. |
| 2.26.23.23 | More suitable import scheme like `from pypnm import list2bin, list2pnm, pnm2list` |
| 2.23.23.23 | Even more developer-friendly docstrings. |
| 2.23.13.13 | ReST-compliant docstrings. |
| 2.21.3.12 | **3 Sep 2025** "**Victory II**" update mostly consist of more friendly help. |
| 2.21.2.2 | **2 Sep 2025** "**Victory II**" release: substantial changes aimed to save resources:<br>- for reading, `mmap` introduced to remove intermediates of `re`.<br>- for writing, generators are widely used.<br>Module input/output structure remains the same as for 1.17.9.34 "Victory". |

### Version 1

| Version | Major changes |
| :--- | :--- |
| 1.17.9.1 | **9 May 2025 "Victory"** release: Optimizations. |
| 1.17.1.1 | 1 May 2025 "Mayday": Added `list2pnm` function, previous `list2pnm` renamed to `list2pnmbin`. New `list2pnm` is a switch between `list2pnmbin` and `list2pnmascii`, controlled with `bin` bool; default is True that provides backward compatibility. |
| 1.16.1.9 | General cleanup, minor speedup. |
| 1.15.19.19 | General branch shortening and more cleanup. Minor bogus stuff removed. Yet another final version 😉 |
| 1.15.1.1 | Rendering preview for LA and RGBA against chessboard added to `list2bin`, controlled by optional `show_chessboard` bool added to arguments. Default is `False` (i.e. simply ignoring alpha) for backward compatibility. Improved robustness. |
| 1.14.08.12 | File output rewritten to reduce memory usage; `list2pnm` per row, `list2pnmascii` per sample. |
| 1.13.10.5 | Header pattern seem to comprise all problematic cases; PBM support rewritten. |
| 1.13.09.0 | Complete rewriting of `pnm2list` using `re` and `array`; PPM and PGM support rewritten. |
| 1.12.14.1 | [Public release at PyPI](https://pypi.org/project/PyPNM/). |

### Prehistory

0.11.26.0   Initial working version 26 Nov 2024.
