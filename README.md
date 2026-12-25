# VS Code Clone

The file explorer and tabs of VS Code, rebuilt with React, TypeScript and Redux Toolkit. The file tree is one component that renders itself for every folder.

**[Open the live demo](https://vscode-clone-mahmoud.vercel.app/)**

![File explorer with an open file](docs/screenshot.webp)

## What it does

- Browse a tree of files and folders of any depth.
- Add files and folders. Names are checked, and duplicates in the same folder are refused.
- Delete a file or a folder after a confirmation. Its open tabs close too.
- Open files in tabs, then close one or all from the right-click menu.
- Resize the explorer and the editor area.

## How it is built

| Part | Where |
|---|---|
| Recursive tree, add and delete | `src/components/RecursiveFile.tsx` |
| Open files, active tab and tree state | `src/app/features/fileTreeSliec.ts` |
| Icons for each file type | `src/mapping/index.ts` |

Also used: Vite, Tailwind CSS, react-resizable-panels and react-syntax-highlighter.

## Run it

```bash
npm install
npm run dev
```

Vite prints the local address, usually `http://localhost:5173`. `npm run typecheck` checks the types.

## Limits

- Files are read-only: there is no editing, and new files are empty.
- The tree is sample data and resets when you refresh.
- Every file is highlighted as JavaScript.
- The welcome screen is a visual copy: its buttons and recent files do nothing.
