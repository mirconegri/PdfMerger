# Contributing to PdfMerger

Contributions are welcome — particularly generic (non-PDF) file merge support, or a drag-and-drop GUI wrapper.

## How to contribute

1. Fork the repository.
2. Create a branch for your change (`git checkout -b feature/your-feature`).
3. Commit your changes with a clear message in English.
4. Open a Pull Request describing what you changed.

## Guidelines

- Keep the build a single-file compile with no extra linker flags or external C++ libraries.
- Test on at least one platform (Linux, macOS, or Windows) with Ghostscript installed: build with `g++ -std=c++17 PdfMerger.cpp -o PdfMerger` (`.exe` on Windows), run the executable with a folder of sample PDFs as the current working directory, and check that `merged_output.pdf` opens correctly, that re-running the tool skips the previous output, and that both sort orders work in both directions.
- Open an Issue to discuss larger changes (such as non-PDF support or a GUI) before implementing them.
