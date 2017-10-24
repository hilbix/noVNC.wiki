noVNC is designed to be easily integrated into existing web sites with
the existing structure and styling. For details about the modules that
make up noVNC and their Javascript interface see the [API specification](https://github.com/novnc/noVNC/blob/master/docs/API.md).

### noVNC integration notes

* All files necessary for integrating noVNC are in the `core/`
  subdirectory of the project.  Each file should indicate in a
  comment (using ES6 module syntax) which other files it depends on.

* The `app/` subdirectory contains the files which run `vnc.html`.

* The file `app/styles` directory contains basic styling for `vnc.html`.
  The files `black.css` and `blue.css` provide an alternate styling.

* See `vnc.html` for a fleshed out working example with a UI.

* See `vnc_lite.html` for a working example that does not use
  `app/ui.js`. It statically defines the UI and provides callback
  functions all on one page. `vnc_lite.html` takes host, port and
  password settings from the URL query string and automatically
  connects as soon as the page loads.
