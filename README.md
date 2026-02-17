# Code Visualizer

A Sourcetrail-inspired code visualization tool for JavaScript and TypeScript codebases. Explore symbols, their relationships, and navigate your code visually.

<img width="1919" height="931" alt="code-mapper" src="https://github.com/user-attachments/assets/c34f4965-d1a1-4624-bb9b-e824c9df0435" />
<img width="1917" height="929" alt="SCR-20260218-bflo" src="https://github.com/user-attachments/assets/5fae590c-242a-4d95-9863-21cf36ad1ea5" />


## Getting Started

### Install

```bash
npm install
```

### Run

```bash
# Analyze a codebase on startup
node src/server.js /path/to/your/project

# Or start without a target and analyze from the UI
node src/server.js
```

Then open **http://localhost:42069** in your browser.

The port can be changed with the `PORT` environment variable.

## Views

### Explorer (default)

A 2D graph showing symbols and how they connect. Click any symbol to focus on it and see its callers and callees.

- **File view** — Click a file segment in the breadcrumbs to see all exported symbols in that file. If no exports are detected (ES modules or CommonJS), all symbols are shown.
- **Symbol view** — Click a symbol to focus on its call graph. Other exported functions from the same file are hidden so you only see the focused symbol's connections.
- **Code panel** — The right panel shows the source code for the selected symbol with syntax highlighting.

### Galaxy Map

A 3D force-directed graph showing files and their import relationships. Click any file node to switch to the Explorer and see its symbols.

Toggle between views using the **Explorer** / **Galaxy Map** buttons in the top bar.

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Cmd+K` / `Ctrl+K` | Focus the search bar |
| `Backspace` | Navigate back to the previous symbol |

## Search

The search bar supports fuzzy matching for both **symbols** (functions, classes, variables, types) and **files**. Use the arrow keys to navigate results and Enter to select.

## Analyzing a Different Codebase

If you started the server without a path argument, switch to the **Galaxy Map** view and use the path input form to enter a directory path and analyze it.

## Supported Languages

- JavaScript (`.js`, `.jsx`)
- TypeScript (`.ts`, `.tsx`)
