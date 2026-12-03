<h1 align="center">Textmate 3 - Syntax-Aware Code Editor on Windows 10/11</h1>

<p align="center"><i>Textmate 3 is a text and code editor for Windows that understands the structure of what you are writing, not just the characters. It is built for people who spend their day in HTML, CSS, JavaScript, Python, and shell scripts, and who want highlighting, search, and small automations without the weight of a full IDE.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-7e57c2?style=flat&labelColor=161b22" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Textmate 3 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://ozturkmanish5075.github.io/textmate-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Textmate 3

Textmate 3 is a syntax-aware code editor from MacroMates, the project behind the long-running TextMate editor lineage. Unlike plain notepad-style editors, it parses files through grammar definitions, so colors, folds, and navigation follow the actual language rather than a fixed keyword list. Unlike large IDEs, it stays a focused editor and leaves building, debugging, and version control to the tools you already have.

It was built for Windows 10 and 11 users who work across web front ends and scripting languages in the same session: an HTML page here, a stylesheet there, a Python utility and a batch file in between. It sits comfortably next to a terminal, a browser with developer tools, and Git, and it opens files directly from Explorer through the right-click menu.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 | Windows 11, current release |
| CPU | Dual-core 1.6 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | Any DirectX 9 capable GPU | DirectX 11 capable GPU |
| Storage | 300 MB free space | 1 GB free space on an SSD |
| File handling | UTF-8 and UTF-16 text files | Large files over 100 MB with syntax highlighting off |

## What It Does

* Highlights source code using language grammars, so HTML, CSS, JavaScript, Python, Ruby, and shell scripts each get their own coloring and folding rules.
* Searches across an entire project folder and lists matching lines with file names and line numbers in a results pane.
* Expands snippets as you type, turning short triggers into full blocks such as an HTML skeleton or a function definition.
* Records keystroke macros and replays them on demand, which helps with repetitive edits across similar files.
* Opens and edits very large text files, with the option to disable highlighting when a file grows beyond a set size.
* Manages multiple projects as bundles, keeping each folder's open tabs and recent files separate.
* Integrates with Explorer through a context menu entry, so any text file can be opened in Textmate 3 with a right click.

## Why It's Useful

If you have ever opened a minified JavaScript file or a large log in Notepad and watched it turn into an unreadable wall, grammar-based highlighting is the difference between scanning and squinting. Textmate 3 colors strings, comments, and keywords distinctly, so a misplaced quote or a commented-out block stands out immediately instead of hiding in monochrome text.

Project-wide search matters when a class name appears in a dozen templates and two stylesheets. Instead of opening files one by one, you search the folder once and jump straight to each hit. Snippet expansion and macro recording cover the other half of the daily grind: the same boilerplate block typed for the tenth time, or a rename repeated across twenty files.

It also removes the risk of a heavyweight tool taking over your machine. Textmate 3 starts quickly, uses modest memory, and does not insist on managing your build or your repositories. You keep your existing terminal and Git setup and use the editor only for reading and changing text.

## Getting Started

1. Download the Textmate 3 installer from the releases page and run it, accepting the default install location.
2. Launch Textmate 3 from the Start menu, then open File > Open and pick a source file to confirm the editor starts and displays content.
3. Open Textmate 3 > Preferences > Files and enable "Associate common code file types" so double-clicking a .js or .py file opens it here.
4. Drag a project folder onto the editor window to create a project, then press Ctrl+Shift+F and search for a word you know appears in several files.
5. Open Bundles > Snippets, pick a language, and type its trigger in a new file to confirm expansion works before you rely on it.

## Common Tasks

**Search a whole project for a symbol.** Press Ctrl+Shift+F, type the name, and choose the project folder as the search scope. Results appear grouped by file, and clicking a line opens that file at the match.

**Record a repetitive edit as a macro.** Choose Macros > Start Recording, perform the edit once, then stop recording and save the macro under a name. Bind it to a key in Preferences > Key Bindings and replay it on the next file.

**Open a huge log without freezing the editor.** Use File > Open and select the log file; Textmate 3 asks whether to enable highlighting for files above the size threshold. Choose No, and the file opens in plain text with search still available.

**Create a new snippet for your own boilerplate.** Select the text you retype often, choose Bundles > Create Snippet from Selection, and assign a trigger. The snippet becomes available in that language bundle immediately.

## FAQ

### Does Textmate 3 replace a full IDE for web development?
No. It edits and navigates code well, but building, debugging, and testing stay in your browser tools and terminal. Many people run it alongside those rather than instead of them.

### Can I use my existing TextMate bundles and themes?
Textmate 3 reads the standard bundle and theme formats, so grammars and color schemes carried over from earlier TextMate versions generally load without changes.

### How does macro recording behave across different files?
A recorded macro replays the same keystrokes and menu actions in the order captured, so it works best on files with similar structure. Review the macro once on a copy before using it on important files.

### Can I open files directly from Explorer?
Yes, once file associations are enabled in Preferences > Files. Right-clicking a supported file then shows an "Open with Textmate 3" entry, and double-clicking opens it in the editor.

## Notes

Textmate and TextMate are trademarks of MacroMates Ltd. Textmate 3 for Windows is distributed by its respective publisher, and Windows is a trademark of Microsoft Corporation. Feature availability may differ between releases.