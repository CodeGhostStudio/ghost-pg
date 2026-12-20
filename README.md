# Ghost PG

Ghost PG is a mobile-first code playground for experimenting with HTML, CSS, JavaScript, and Python directly in your browser. It combines a live web preview and JavaScript console with a Python WebAssembly runtime, all in a single static page.

## Live preview

**URL:** <https://codeghoststudio.github.io/ghost-pg/>

To publish this repository's preview, enable GitHub Pages once: open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save. GitHub will publish the URL above after the first deployment completes.

## Features

- **HTML, CSS, and JavaScript editors** with syntax highlighting, line numbers, and automatic local saving.
- **Live preview** in an isolated iframe, with optional debounced auto-run.
- **JavaScript console** for `console.log`, `info`, `warn`, `error`, and runtime errors.
- **Python terminal** powered by [Pyodide](https://pyodide.org/), including package installation through `micropip`.
- **Import and export** editor files and standalone HTML projects.
- **Shareable project links** that encode the current workspace in the URL hash.
- **Dark and light themes**, responsive mobile navigation, and keyboard shortcut (`Ctrl`/`⌘` + `Enter`) to run.
- No build step, server-side code, or project dependencies to install.

## Quick start

### Run locally

Clone the repository and open `index.html` in a modern browser:

```bash
git clone https://github.com/CodeGhostStudio/ghost-pg.git
cd ghost-pg
```

For best compatibility with browser storage and Python package loading, serve the folder over HTTP instead of opening the file directly. For example, with Python installed:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

### Use GitHub Pages

1. Open **Settings → Pages** in your repository (or fork).
2. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)`, then save.
5. Open the published Pages URL when deployment finishes. For this repository, the URL is <https://codeghoststudio.github.io/ghost-pg/>.

The page is static and can also be hosted by any static web host. No build command is needed.

## Using the playground

1. Choose **HTML**, **CSS**, or **JS** in the bottom navigation and enter code.
2. Press **Run** to refresh the web preview. Turn on **Auto** to refresh after edits.
3. Select **Output** to view the preview or switch between the JavaScript and Python consoles.
4. Open **Python** to run a script. The Python runtime loads in the browser; the status indicator shows when it is ready.
5. To install a Python package, enter its package name in the Python editor's package bar and select **Install**.
6. Use the top-bar actions to import a source file, export the active project, copy a share link, reset the workspace, or change the theme.

Editors are saved in the current browser's local storage. Shared links include the editor contents in the URL, so treat them like any other link containing code you intend to share.

## How it works

- [CodeMirror 5](https://codemirror.net/5/) provides the source editors.
- [Pyodide](https://pyodide.org/) runs CPython compiled to WebAssembly in the browser.
- [Tailwind CSS Play CDN](https://tailwindcss.com/docs/installation/play-cdn) is available inside the live preview.
- HTML/CSS/JavaScript previews execute inside a sandboxed iframe. The preview has scripts, forms, and modal dialogs enabled, but does not share the parent page's origin or storage.
- External libraries and fonts load from their respective CDNs, so an internet connection is required for the editor enhancements, Python runtime, optional Tailwind classes, and package installation.

## Privacy and security

Your editor contents are saved in local storage in your browser. They are not uploaded by Ghost PG. A share link places your project source in its URL hash; anyone with that link can read the encoded source. Code you run in the preview or Python runtime is code you chose to execute. Avoid entering secrets into shared projects, and review code before running it.

## Contributing

Issues and pull requests are welcome. Keep the app deployable as a static site and test changes in a current desktop and mobile browser when possible.

## License

Ghost PG is released under the [MIT License](LICENSE).
