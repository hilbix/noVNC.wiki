noVNC is designed to be easily integrated into existing web sites with
the existing structure and styling. For details about the modules that
make up noVNC and their Javascript interface see the [API specification](https://github.com/novnc/noVNC/blob/master/docs/API.md).

### noVNC integration notes

* All files necessary for integrating noVNC are in the `core/` subdirectory
  of the project. Each module imports the other modules it depends on.

* The `app/` subdirectory contains the files which run `vnc.html`.

* The file `app/styles` directory contains basic styling for `vnc.html` and
  vnc_lite.html.

* See `vnc.html` for a fleshed out working example with a UI.

* See `vnc_lite.html` for a working example that does not use `app/ui.js`.
  It statically defines the simple UI and provides callback functions all on
  one page. `vnc_lite.html` takes host, port and password settings from the
  URL query string and automatically connects as soon as the page loads.

### Compile code for production

By default the noVNC codebase will fetch and compile the required JavaScript in the user's browser using Web Workers. You can precompile the codebase and if you choose, integrate it with several different module loaders.

These are the steps to do so:

* Install Node and download the NoVNC source

* Then run `utils/use_require.js --as <format>` using one of the possible formats: `amd`, `commonjs`, `systemjs`, or `umd`. If you do not have a module loader you can use umd. 

* Your generated files will appear in lib/.