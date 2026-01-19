# Kilo Text Editor

A small, lightweight text editor written in C. This project is based on the famous "Build Your Own Text Editor" tutorial but has been extended with significant new features, most notably a robust Undo/Redo system.

## Features

- **Lightweight**: Zero external dependencies; uses standard C and VT100 escape sequences.
- **Syntax Highlighting**: Currently supports C/C++ (keywords, strings, numbers, single & multi-line comments).
- **Search**: Incremental search functionality with highlighting.
- **Undo/Redo**: Custom implementation supporting up to 1000 history steps.
- **File Operations**: Standard open and save capabilities.

## Building

To compile the project, you need a C compiler (like `gcc`). A `Makefile` is provided for convenience.

```bash
make kilo
```

## Usage

To start the editor, run the executable with an optional filename:

```bash
./kilo [filename]
```

### Key Bindings

| Key Combination | Action |
|-----------------|--------|
| `Ctrl-Q` | Quit (Press multiple times to force quit if changes are unsaved) |
| `Ctrl-S` | Save to disk |
| `Ctrl-F` | Find / Search text |
| `Ctrl-Z` | Undo last action |
| `Ctrl-Y` | Redo last undone action |
| `Arrows` | Move cursor |
| `Page Up/Dn` | Scroll by page |
| `Home / End` | Jump to start/end of line |

## Implementation Details

The core logic is contained within `kilo.c`. It handles:
- Raw mode terminal configuration
- Low-level input processing
- Screen rendering and scrolling
- Syntax highlighting logic
- A linked-list based Undo/Redo stack
