# PdfMerger

[![C++](https://img.shields.io/badge/Language-C%2B%2B17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

A command-line C++ tool that merges all PDF files in the current working directory into a single output file, with interactive sort order (by name or modification date) and direction (ascending or descending), powered by Ghostscript.

Project page: [pdfmerger.mirconegri.com](https://pdfmerger.mirconegri.com)

Built to solve a recurring personal pain point: merging scanned lecture notes and university handouts distributed as separate per-topic PDFs, while preserving correct PDF structure — not just concatenating raw bytes.

## Table of Contents

- [Preview](#preview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Design Decisions](#design-decisions)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Configuration and Environment](#configuration-and-environment)
- [Contributing](#contributing)
- [License](#license)

## Preview

| Terminal session | Merged output |
|---|---|
| ![PdfMerger terminal session](images/terminal.png) | ![Pages of the merged PDF](images/merged-pages.png) |

Three one-page PDFs merged into a single three-page `merged_output.pdf`.

## Features

- Automatically detects every regular file with a `.pdf` extension (case-insensitive) in the current working directory — the folder you launch the tool from, which does not have to be the folder containing the executable. Subfolders are not scanned
- Two sort criteria selected interactively at runtime:
  - Alphabetical order by filename stem — when both names are purely numeric (e.g. `1.pdf`, `2.pdf`, `10.pdf`), they are compared as integers, so `2.pdf` correctly precedes `10.pdf`; other names are compared as plain strings
  - Last modification date
- Ascending or descending direction for either criterion
- Automatically skips an existing `merged_output.pdf` in the same folder, preventing the output from being merged into itself on a second run
- Cross-platform: Windows, Linux, macOS

## Tech Stack

- **Language:** C++17
- **Standard library:** `<iostream>`, `<filesystem>`, `<vector>`, `<algorithm>`, `<string>`, `<cstdlib>`, `<cctype>`
- **External dependency:** [Ghostscript](https://ghostscript.com/releases/gsdnld.html) — invoked at runtime via `std::system()` using the `pdfwrite` device (`gs` on Linux/macOS, `gswin64c` on Windows)

No external C++ libraries are required beyond the standard library.

## Design Decisions

**Why C++ instead of Python?** The core logic — directory scanning, sorting, and shelling out to Ghostscript — is trivial in either language. C++ was chosen to produce a single executable file that non-technical users (e.g. other students sharing the same handout folders) can run without installing a Python interpreter or any packages. Ghostscript is still required at runtime on every platform.

**Why Ghostscript instead of a PDF library?** Ghostscript's `pdfwrite` device rewrites each page into a new, structurally valid output PDF. Pure concatenation approaches (reading raw bytes and joining them) produce files that open in most viewers but can corrupt internal cross-reference tables. For merging scanned lecture notes that may need to be submitted or printed, output correctness matters.

**Why `std::system()` instead of linking Ghostscript as a library?** Ghostscript ships with a C API (`libgs`), but linking it statically complicates the build significantly and linking it dynamically ties the binary to a specific installed version. Invoking the `gs` executable via `std::system()` keeps the build a single-file compile with no linker flags, at the cost of a slightly slower startup (acceptable for a batch tool).

## Project Structure

```
PdfMerger/
├── PdfMerger.cpp    # Main source — file discovery, sort, Ghostscript invocation
├── README.md
├── CONTRIBUTING.md
├── images/
│   ├── terminal.png       # README screenshot: terminal session
│   └── merged-pages.png   # README screenshot: pages of the merged output
└── LICENSE
```

## Getting Started

### Prerequisites

- A C++17-compatible compiler: `g++`, `clang++`, or MSVC
- [Ghostscript](https://ghostscript.com/releases/gsdnld.html) installed and available on `PATH`

Verify Ghostscript is accessible before building:

```bash
gs --version          # Linux / macOS
gswin64c --version    # Windows
```

### Installation

```bash
git clone https://github.com/mirconegri/PdfMerger.git
cd PdfMerger
```

Build:

```bash
# Linux / macOS
g++ -std=c++17 PdfMerger.cpp -o PdfMerger

# Windows (MinGW)
g++ -std=c++17 PdfMerger.cpp -o PdfMerger.exe

# Windows (MSVC)
cl /std:c++17 PdfMerger.cpp
```

## Usage

1. Open a terminal in the folder containing the PDFs to merge (or `cd` into it). The tool scans the current working directory, so the executable itself can live elsewhere:

```bash
cd path/to/your/pdfs
```

2. Run the executable:

```bash
# Linux / macOS
/path/to/PdfMerger
# or, if the executable is in the current folder:
./PdfMerger
```

```powershell
# Windows (PowerShell or Command Prompt)
C:\path\to\PdfMerger.exe
# or, if the executable is in the current folder:
.\PdfMerger.exe
```

3. Follow the interactive prompts:

```
Choose merge order:
1 - Alphabetical order (numeric names are sorted correctly too)
2 - Last modification date
Selection: 1

Choose sort direction:
1 - Ascending
2 - Descending
Selection: 1

Merging 3 PDF file(s)...
Files successfully merged into merged_output.pdf
```

The merged file is written as `merged_output.pdf` in the current working directory. Running the tool again will skip the previous output automatically.

Notes:

- The prompts come first: if the folder contains no PDF files, the tool still asks both questions and then prints `No PDF files found in this folder.`
- An out-of-range selection prints `Invalid order selection.` or `Invalid direction selection.` and exits with code 1.
- Only the current folder is scanned; PDFs in subfolders are ignored.

## Configuration and Environment

No environment variables or configuration files are required. The only external dependency is Ghostscript on `PATH`. If the merge command fails — for example because `gs` or `gswin64c` is not found — the tool prints `Merge failed. Make sure Ghostscript is installed and on your PATH.` and exits with code 1.

## Contributing

Contributions are welcome — particularly generic (non-PDF) file merge support, or a drag-and-drop GUI wrapper. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to contribute, and open an [Issue](https://github.com/mirconegri/PdfMerger/issues) to discuss before implementing.

Maintained by **Mirco Negri** — Computer Science @ UniTrento.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
